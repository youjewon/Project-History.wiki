1. 전신기(Teletype) 직렬 신호 (19세기 말 ~ 20세기 초)
 - 전신기/타자기(Teletype, Teletypewriter)는 사람의 입력을 전기 신호로 바꿔 한글자씩 원격으로 전송
 - 통신선은 보통 한 가닥, 문자를 비트단위(직렬)로 보냄
 - 동기화된 클럭 없이도 송수신이 가능하도록 비동기(asynchronous) 방식이 필요했음

기술의 핵심
 - start bit / Data bits / Parity / Stop bit 구조의 시초
 - 송신 측은 일정한 속도(Baud rate)로 데이터를 내보내고, 수신 측은 스타스 비트로 도익를 맞춘 후 데이터를 해석
 - 오늘날 UART 프레임의 포멧의 원형

***
2. RS-232 (1960년대, EIA 제정)
 - 1960년대, 컴퓨터와 주변장치(특히 모뎀)를 연결하기 위해 EIA(Electronic Industries Association)가 RS-232표준을 제정
 - 전신기의 신호 구조를 계승해 전기적 규격(전압, 핀 배열, 커넥터)까지 정의
 - 1980 ~ 90년대까지 PC뒷면의 COM1, COM2 포트의 표준 인터페읏

기술의 핵심
 - 전기 신호 레벨 : +- 3V ~ 15V (로직 0은 +, 1은 -)
 - DB-25, DB-9 커넥터 사용
 - 비동기 직렬 통신 (start/stop bit 기반)
 - 주 용도: PC <-> 모뎀, 프린터, 터미널

***
3. PC용 UART칩 (1978년 ~ 1990년대)
 - 초기 컴퓨터는 CPU가 직접 비트를 읽고 씀 -> 너무 느리고 비효율적
 - UART칩(Universal Asynchronous Receiver/Transmitter)이 등장
 - 대표적으로 Intel 8250(1978) -> IBM PC/XT에 채택 -> RS-232직렬 포트의 필수 칩
 - 이후 16450, 16550 시리즈로 발전 -> FIIO 버퍼 탑재 -> 고속 통신 가능

핵심 기술
 - 전용 하드웨어 블록이 start/stop/parity 처리, baud rate 맞춤, 버퍼링 자동화
 - CPU는 바이트 단위로만 입출력 -> 부하 감소
 - RS-232 같은 외부 인터페이스와 직접 연결
 - 사실상 "UART = PC 직렬 포트" 로 대중화

***
4. MCU 내장 UART 모듈 (2000년대 ~ 현재)
 - PC에서 RS-232가 사라지고 USB가 대세가 되면서, UART는 임베디드 시스템 전용으로 남음
 - 하지만 센서,모듈,보드 간의 간단한 통신에는 여전히 UART가 최적
 - STM32, AVR(Arduino), PIC, ESP32등 거의 모든 MCU가 UART 하드웨어 내장
 - USB <-> UART 브리지 칩(FT232,CH340)을 통해서 여전히 PC와도 연결 가능


핵심기술
 - MCU 내부 하드웨어 블록 (레지스터 설정만으로 송수신 가능
 - 레벨 TTL (0V / 3.3V / 5V)
 - 속도 수백 bps ~ 수 Mbps 가능
 - 여전히 Start / Stop / Parity 비트 구조 유지
 - 단순하면서도 저비용 -> 디버깅 콘솔, 센서 연결 모듈 통신에 필수

***
에시 (Arduino 에서 UART)
 - 0 핀 RX
 - 1 핀 TX
 - 이 두 핀은 ATmega328P MCU 내부의 하드웨어 UART 모듈에 직접 연결됨. 즉, Serial.begin(9600); 같은 코드로 열어 쓰는 것이 바로 MCU 내부 UART