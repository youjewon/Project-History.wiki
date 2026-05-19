# Jetpack Compose 기본 구조와 기능 정리

## 1. 개념 설명
### Compose가 무엇인지
Jatpack Compose는 Android 앱의 화면 UI를 만들기 위한 최신 UI 프레임워크이다.

기존 Android UI는 보통 XML 파일에 화면을 만들고, Kotlin 또는 Java 코드에서 그 화면을 제어하는 방식이었다.
반면 Compose는 Kotlin 코드만으로 UI를 구성한다.````

Compose의 핵심은 현재 상태값을 기준으로 화면을 그린다는 점이다.
Android 공식문서에서도 문서에서도 Compose는 상태를 UI요소로 변환하는 방식으로 설명한다.
예를 들어 연결상태가 false이면 버튼에 Connect 라고 표시하고, 연결상태가 true 이면 Connected 라고 표시하는 식이다.

``` kotlin
var connected by remember { mutableStateOf(false) }

Button(
    onClick = {
        connected = !connected
    }
    ) {
        Text( 
            text = if (connected) "CONNECTED" else "CONNECT" 
        )
    } 
```
즉, Compose에서는 버튼의 글자를 직접 찾아서 바꾸기보다는, 상태값을 바꾸면 UI가 그 상태를 따라가도록 작성한다.

### XML 방식과 무엇이 다른지
기존 XML 방식은 화면 구조와 동작 코드가 분리되어 있다.

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/baaeb350-368f-4ee3-8903-40b5b0aa2642" />


### 선언형 UI란?
Compose는 선언형 UI 방식이다.
쉽게말해 **"이view를 찾아서 이렇게 바꿔라"** 가 아니라 **"현재 상태가 이러면 화면은 이렇게 보여야 한다."** 라고 작성하는 방식이다.

즉, Compose에서는 UI를 직접 수정하는 코드보다 상태를 기준으로 UI를 설명하는 코드가 중심이 된다.

### Composable 함수란?

Compose에서 화면을 구성하는 함수는 @Composable 어노테이션(소스 코드에 추가하는 메타데이터(부가 정보))을 붙인다.
``` Kotlin
@Composable
fun Greeting() {
    Text("Hello Compose")
}
```

@Composeable 함수는 일반 함수처럼 보이지만, UI를 그리기 위한 함수이다.
Android 공식 튜토리얼에서도 Compose는 composeable function을 중심으로 구성되며, 이 함수들이 앱 UI를 프로그래밍 방식으로 정의한다고 설명한다.

``` kotlin
@Composable
fun ConnectButton() {
    Button(
        onClick = {
            // 버튼 클릭 시 실행
        }
    ) {
        Text("CONNECT")
    }
}
```
나쁜 예 
``` kotlin
@Composable
fun MainScreen() {
    // Header 코드
    // Setting 패널 코드
    // LIN Connect 패널 코드
    // Switch 패널 코드
    // LED 패널 코드
    // Footer 코드
}
```
좋은 예
``` kotlin
@Composable
fun MainScreen() {
    Column {
        Header()
        MainContent()
        Footer()
    }
}
```
그리고 다시 내부를 나눈다.
``` kotlin
@Composable
fun MainContent() {
    Row {
        LeftControlPanel()
        SwitchPanel()
        LedPanel()
        DimmingPanel()
        DidInfoPanel()
    }
}
```

### Composition 이란?
Composition은 Compose가 @Composable 함수들을 실행해서 UI 구조를 만드는 과정이다.
``` kotlin
@Composable
fun MainScreen() {
    Column {
        Header()
        ConnectButton()
        Footer()
    }
}
```
코드가 있을때 Compose는 이 함수를 읽고 다음과 같은 UI 구조를 만든다.
```
MainScreen
 └─ Column
     ├─ Header
     ├─ ConnectButton
     └─ Footer
```
즉, Composition은 Composable 함수들이 모여 화면 트리를 구성하는 과정이라고 이해하면 된다.
Compose 공식 레이아웃 문서에서는 Compose가 상태를 UI로 변경하는 과정을 Composition, layout, Drawing 단계로 설명한다.
```
상태값
 ↓
Composition: 어떤 UI 요소가 필요한지 구성
 ↓
Layout: 각 UI 요소의 위치와 크기 결정
 ↓
Drawing: 실제 화면에 그림
```

### Recomposition 이란?
Recomposition은 상태값이 변경되었을 때 Compose가 관련 UI를 다시 그리는 과정.
```
var count by remember { mutableStateOf(0) }

Button(
    onClick = {
        count++
    }
) {
    Text("Count: $count")
}
```
버튼을 누르면 count값이 바뀐다.
그러면 Compose는 count를 사용하는 UI부분을 다시 실행해서 화면을 갱신한다.
```
count = 0 → Count: 0
버튼 클릭
count = 1 → Count: 1
```
이 과정을 Recomposition이라고 한다.

공식 문서에 따르면 Reposition은 입력값이 변경되었을 때 Composable 함수를 다시 호출하는 과정이며, Compose는 변경 가능성이 있는 함수나 람다만 다시 호출하고 나머지는 건너뛰어 효율적인 처리를 한다.

중요한 점은 전체 화면을 무조건 다 다시 그리는 것이 아니라, 상태 변경과 관련된 부분을 중심으로 다시 구성된다는 것이다.

장비 UI에서는 이 개념이 중요하다.

### State 란?
State는 UI에 영향을 주는 값이다.
Compose에서는 상태값이 바뀌면 그 상태값을 읽고 있는 UI가 다시 갱신된다.
공식 문서에서도 Compose는 State 값을 읽는 Composable을 추척하고, 해당 값이 변경되면 Reposition을 트리거한다고 설명한다.

가장 기본적인 상태 선언은 
``` kotlin
var connected by remember { mutableStateOf(false) }
```
의미는 
```
connected라는 상태값을 만든다.
초기값은 false이다.
이 값이 바뀌면 이 값을 사용하는 UI가 다시 그려진다.
```
``` kotlin
@Composable
fun ConnectStatusButton() {
    var connected by remember { mutableStateOf(false) }

    Button(
        onClick = {
            connected = !connected
        }
    ) {
        Text(
            text = if (connected) "CONNECTED" else "CONNECT"
        )
    }
}
```
이 코드는 버튼을 누를 때마다 connected 상태가 바뀌고, 버튼 텍스트가 자동으로 바뀐다.

### remember란?
remember는 Composable이 다시 실행되어도 값을 유지하게 해주는 함수이다.
Compose에서는 Recomposition이 발생하면 Composable 함수가 다시 실행될 수 있다. 그런데 함수 안에 일반 변수로 값을 만들면, 함수가 다시 실행될 때 값이 초기화 될수 있다.
``` Kotlin
// 잘못된 사용
@Composable
fun CounterButton() {
    var count = 0

    Button(
        onClick = {
            count++
        }
    ) {
        Text("Count: $count")
    }
}
```
``` Kotlin
// 제대로 사용
@Composable
fun CounterButton() {
    var count by remember { mutableStateOf(0) }

    Button(
        onClick = {
            count++
        }
    ) {
        Text("Count: $count")
    }
}
```
정리하면 
```
mutableStateOf → 변경을 감지할 수 있는 상태값 생성
remember → Recomposition이 일어나도 상태값 유지
```
### Modifier란?
Modifier는 Composable의 크기, 여백, 배경, 테두리, 정렬, 클릭 영역 등을 설정하는 도구이다.
``` kotlin
Text(
    text = "CONNECT",
    modifier = Modifier
        .padding(16.dp)
        .background(Color.LightGray)
)
```
여기서 Modifier는 다음 역할을 한다.
```
padding(16.dp) → 바깥 또는 안쪽 여백 설정
background(...) → 배경색 설정
```
Compose를 배울 때 Modifier는 매우 중요하다.
대부분의 화면 조정은 Modifier로 한다.

```
크기 조정 → width, height, size
전체 채우기 → fillMaxWidth, fillMaxHeight, fillMaxSize
여백 → padding
배경 → background
테두리 → border
위치 이동 → offset
정렬 → align
클릭 → clickable
```

### Row, Column, Box의 개념
Compose에서 가장 기본이 되는 레이아웃은 Row, Column, Box이다.
```
Row → 가로 배치
Column → 세로 배치
Box → 겹치기 또는 특정 위치 배치
```

Row는 내부 요소를 왼쪽에서 오른쪽으로 배치한다.
``` Kotlin
Row {
    Button(onClick = {}) {
        Text("CONNECT")
    }

    Button(onClick = {}) {
        Text("DISCONNECT")
    }
}
```
결과
```
[ CONNECT ] [ DISCONNECT ]
```
Column은 배부 요소를 위에서 아래로 배치한다.
``` kotlin
Column {
    Text("LIN Connect")

    Button(onClick = {}) {
        Text("CONNECT")
    }

    Button(onClick = {}) {
        Text("DISCONNECT")
    }
}
```
```
[ CONNECT ]
[ DISCONNECT ]
```

Box는 하나의 영역안에 UI를 겹치거나 특정 위에 배치할 때 사용한다.
```
Box(
    modifier = Modifier.size(120.dp),
    contentAlignment = Alignment.Center
) {
    Text("TEST")
}
```
패널 위치를 직접 잡을 때도 Box를 사용할 수 있다.
```
Box(
    modifier = Modifier.fillMaxSize()
) {
    SettingPanel(
        modifier = Modifier.align(Alignment.TopStart)
    )

    LedOptionPanel(
        modifier = Modifier
            .align(Alignment.TopStart)
            .offset(x = 220.dp, y = 0.dp)
    )
}

```


## 2. 기본 구조
- MainActivity
- setContent

## 3. 주요 기능
- Text
- Button
- Image
- Card
- State
- remember
- mutableStateOf

## 4. 실무 적용 관점
- 화면을 함수로 나누는 방법
- 패널/버튼 재사용 구조
- ViewModel과 연결하는 방식
- 장비 제어 UI에 적용할 때 주의점

## 5. 예제 코드
- 아주 기본 예제
- 패널 + 버튼 예제
- 상태 변경 예제