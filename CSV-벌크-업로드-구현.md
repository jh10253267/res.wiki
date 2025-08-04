가능한 방법은 크게 두 가지가 있다.
1. 프론트에서 파싱 후 단건 업로드 api를 반복 호출한다.
2. CSV 업로드 의존성을 사용하여 파싱 후 saveAll 호출

1번 방법은 구현이 단순하다는 장점이 있지만 api 호출 비용이 클 것으로 예상하고 네트워크 병목 현상을 나타낼 가능성이 크다고 판단했다.
만약 별도의 CSV 의존성이 나와있지 않은 상태라면 1번 방법을 사용하거나 직접 구현해야겠지만 Open CSV, Apache Commons CSV, univocity-parsers등 여러가지 CSV 라이브러가 있기 때문에 이걸 사용하기로 결정

서버에서 CSV 업로드를 할 때 가능한 방법으로는 save 메소드를 사용하여 한 줄씩 저장하는 방법이 있고 saveAll메소드를 사용하여 한번에 업로드하는 방법, 배치를 이용하는 방법 등이 있다.  save 메소드를 호출할 때 하나의 엔티티당 하나의 insert 쿼리를 호출한다.  이걸 만 번 반복하면 만 건의 쿼리가 순차적으로 나간다. 이 과정에 관여하는 변수로는 네트워크, jdbc, DB server 모두 부하가 축적된다.  또한 트랜잭션이 끝날 때까지 1차 캐시가 사용되는데 많은 데이터가 업로드된다면 1차 캐시가 포화상태가 될 수도 있다고 생각했다. 그리고 아래와 같은 코드가 있다고 했을 때
```java
for (Entity entity : entities) {
    repository.save(entity);
}
```
대상이 되는 엔티티는 모두 메모리 상에 살아있게된다. 이로 인해 OOM 또는 Full GC가 일어날 가능성이 있다.

saveAll 메소드 역시 이러한 문제들에서 자유롭지 못했다. 역시나 여러 건의 쿼리가 나갈 것이고 엔티티들은 메모리 상에 트랜잭션이 끝날 때까지 존재한다.

## 트레이드 오프

현재 서버는 실제 프로덕션 환경에서 운영될 예정인 스튜디오 서버로 하루에 받을 수 있는 예약이 한정되어 있기에 예약이 무한히 많을 수 없다.
상반기, 하반기 나눠 업로드가 이루어진다고 가정하면 영업시간은 오전 8시 ~ 오후 6시, 오후 6시부터 다음날 오전 8시까지. 최소 예약시간인 2시간으로 잡는다면 각 방당 A룸 5팀, B룸 5팀, 파티룸(오전)4팀,(오후)3팀으로 하루에 최대 받을 수 있는 예약 수는 17팀이다. 
상반기는 181일이다. 그렇다면 예약을 모두 채워 받는다면 최대 약 3100개의 예약이 발생한다.
이정도라면 saveAll 메소드를 사용하여 batch_size와 트랜잭션의 단위를 잘게 쪼개서 쿼리를 내보낸다면 충분히 감당 가능한 연산이라고 판단.

## 코드를 작성하며 생긴 문제

처음 생각: 라인별로 파싱하여 이를 예약 빌더를 통해 엔티티를 생성하고 저장하는 방식
그리고 연관관계가 존재하기 때문에 매번 select 쿼리를 내보내는 코드를 작성했다.

```java
while ((line = csvReader.readNext()) != null) {
                Long roomCd = Long.parseLong(line[14]);
                Long platformCd = Long.parseLong(line[15]);

                Room room = roomRepository.findSingleEntity(roomCd);
                Platform platform = platformRepository.findSingleEntity(platformCd);

                ReservationHistory reservationHistory = ReservationHistory.builder()
                        .userNm(line[0])
                        .phone(line[1])
                        .payTyp(PayTyp.fromStr(line[2]))
                        .state(ReservationState.fromStr(line[3]))
                        .strtDt(TimestampFromString.parse(line[4]))
                        .endDt(TimestampFromString.parse(line[5]))
                        .useParking(Boolean.parseBoolean(line[6]))
                        .needTaxInvoce(Boolean.parseBoolean(line[7]))
                        .senderNm(line[8])
                        .proposal(line[9])
                        .requestCont(line[10])
                        .policyConfirmed(Boolean.parseBoolean(line[11]))
                        .memo(line[12])
                        .resvCd(line[13])
                        .room(room)
                        .platform(platform)
                        .commission(Integer.parseInt(line[16]))
                        .income(Integer.parseInt(line[17]))
                        .build();
                reservationHistories.add(reservationHistory);
            }
            reservationRepository.saveAll(reservationHistories);
        } catch (CsvValidationException e) {
            throw new RuntimeException(e);
        }
```
이 부분이 불편한 느낌이 드는 코드였다.
특히 find로 하나씩 불러오는 부분이 불편했다.
roomCd는 4개로 정해져있다. platformCd역시 4개로 정해져있다.  
그렇다면 이걸 매번 select 쿼리로 불러오기보다 미리 저장해두고 이를 재사용하는 캐싱 방법을 생각해볼 수 있다.
```의사코드
map(roomCd, room)
map(platformCd, platform)

ReservationHistory res = Res.Builder(). ... .room(map(line[i])
```
만약 3,000건의 데이터가 있다고 가정해보면 원래 코드는 3,000개의 select 쿼리를 내보낸다. 그러나 미리 조회하면 `select * from reservations; select * from platform;` 쿼리만 호출하면 된다.
