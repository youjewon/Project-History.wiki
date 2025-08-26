# LIN 통신과 CAN 통신의 차이

## LIN(Local Interconnect Network (저속, 저가형 네트워크)

특징
 - 1개의 마스터와 여러개의 슬레이브로 구성됨 (마스터 - 슬레이브) 구조
 - 최대 속도 약 20kbps
 - 주로 윈도우, 미러, 시트, 램프 등 편의 장치 제어에 사용됨

신호 구조
 - 마스터가 신호를 내보내면 슬레이브가 반응 = "네가 지금 데이터 내놔!" 라고 마스터가 요청해야만 슬레이브가 데이터를 송신
 - [Sync Break] [Sync Field] [Identifier] | [Data Field] | [Checksum]
 - Sync Break : "지금부터 신호 시작" 신호
 - Sync Field : 동기화용 (baud rate 맞추기)
 - Identifier(ID) : 어떤 슬레이브가 응답할지 지정
 - Data Field : 실제 데이터(1 ~ 8바이트)
 - Checksum : 에러 검출

흐름
 - Master가 [Sync Break + Sync Field + ID] 를 보내면 → 해당 ID를 가진 Slave가 [Data + Checksum] 응답

***

## CAN(Controller Area Network (고속 차량용 네트워크)

특징
 - 모든 노드(ECU)가 동등한 권한을 가짐(멀티 마스터 구조)
 - 속도는 1Mbps 이상
 - 엔진, 브레이크, 에어백 등 안전 / 주행의 핵심 신호 전달에 사용

신호 구조 
 - 모든 ECU가 같은 버스(CAN bus)에 붙어 있고, 식별자(ID) 기반으로 메시지를 구분함. 즉, 누구나 보낼수 있고 메시지를 보고 필요한 것만 수신
 - [Start] [Identifier] [Control] [Data Field] [CRC] [ACK] [End]
 - Start : 프레임 시작
 - Identifier(ID) : 메시지의 우선순위 및 종류(작을수록 높은 우선순위)
 - Control : 데이터의 길이(DLC, 0 ~ 8바이트)
 - Data Field : 실제 데이터 (0 ~ 8바이트, CAN-FD는 최대 64바이트)
 - CRC : 에러 검출
 - ACK : 다른 노드들이 "받았다" 신호 / 응받확인
 - END : 프레임 끝

흐름
 - 여러 노드가 동시에 송신해도 -> ID arbitration(우선순위 경합)으로 충돌 없이 가장 우선순위가 높은 메시지만 전달


