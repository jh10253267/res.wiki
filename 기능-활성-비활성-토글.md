## 요구사항

* 셀프 사진 룸을 구현
* 아직 오픈 준비중인 기능으로 백오피스에서 활성/비활성 설정이 가능해야함

## 해결 과정

처음으로 고안한 방식은 AOP를 사용한 방식이었다.  
`FeatureToggle`애노테이션을 생성해 AOP로 해당 애노테이션이 붙은 경우 `FeatureToggleService`를 호출하여 해당 기능이 활성화되어있는지 아닌지를 확인한다.  

### Self Invocation 이슈  

`FeatureToggle` 애노테이션을 셀프 사진 룸에 붙여 체크했다.
```java
@Transactional
public ReservationResponseDTO reserve(Long roomCd, ReservationRequestDTO reservationRequestDTO) {
	Room room = roomRepository.findById(roomCd).orElseThrow();
	if(room.getRoomType() == RoomType.SELF) {
		return reserveSelfPhoto(roomCd, reservationRequestDTO);
	}
	return getReservationResponseDTO(roomCd, reservationRequestDTO);
}

@FeatureToggle("selfPhoto")
public ReservationResponseDTO reserveSelfPhoto(Long roomCd, ReservationRequestDTO reservationRequestDTO) {
	return getReservationResponseDTO(roomCd, reservationRequestDTO);
}
...
private ReservationResponseDTO getReservationResponseDTO(Long roomCd, ReservationRequestDTO reservationRequestDTO) {
	ReservationHistory reservationHistory = mapper.toEntity(reservationRequestDTO);
	Room room = roomRepository.findSingleEntity(roomCd);
	reservationHistory.setRoom(room);
	repository.save(reservationHistory);

	String resvCd = generateUniqueReservationCode(reservationHistory.getCreatedAt());
	reservationHistory.calculateTotalAmount(room);
	reservationHistory.setResvCd(resvCd);

	return mapper.toDTO(reservationHistory);
}
```
여기서 아래의 코드는 동작하지 않았다.
```java
@FeatureToggle("selfPhoto")
public ReservationResponseDTO reserveSelfPhoto(Long roomCd, ReservationRequestDTO reservationRequestDTO) {
	return getReservationResponseDTO(roomCd, reservationRequestDTO);
}
```
스프링 AOP는 프록시 기반으로 동작한다. 프록시란 디자인 패턴중 하나로 프록시 외부에서 메서드가 호출될 때만 AOP가 적용된다.  
이와 같은 문제를 Self-Invocation이라고 한다.

가능한 해결책으로는 아래와 같은 방법이 있다.
1. 별도의 서비스로 분리
내부 호출로 인한 문제이기 때문에 외부 호출을 할 수 있도록 서비스를 분리하는 방법이 있다.  
그러나 이 경우 코드의 많은 부분이 중복된다. 또한 불필요한 호출 계층이 생긴다는 단점이 있다.
2. 스프링 AOP 포기
스프링 AOP를 사용하지 않고 레포지토리로 구현한다면 다음과 같을 것이다.
기능의 활성/비활성을 별도의 테이블에서 관리한다. 각 튜플은 기능의 이름, 활성화 여부가 기록될 것이다.
이렇게 하면 코드 중복을 줄일 수 있고 프록시를 사용하지 않으니 내부 호출에도 제약이 없어진다.

## 최종 코드
```java
public ReservationResponseDTO reserve(Long roomCd, ReservationRequestDTO reservationRequestDTO) {
	Room room = roomRepository.findById(roomCd).orElseThrow();
	if(room.getRoomType() == RoomType.SELF) {
		checkFeatureEnabled(); // 예외 반환
	}
	return getReservationResponseDTO(roomCd, reservationRequestDTO);
}
...
private void checkFeatureEnabled() {
	if(!featureToggleService.isFeatureEnabled("selfPhoto")) {
		throw new StudioException(ErrorCode.FEATURE_DISABLED);
	}
}
```