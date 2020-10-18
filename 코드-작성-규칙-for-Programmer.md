# WeCandyFenceIt!2 프로그래밍 코드 작성 규칙

### 목차 

1.  개요
2.  들여쓰기 및 중괄호
    1.  들여쓰기 규칙
        -   공백 규칙
        -   스페이스바 / 탭
        -   주석
        -   다른 로직으로 이동
    2.  중괄호 규칙
        -   기본 스타일
        -   배치
3.  변수/함수/클래스
    1.  명명법
        
        -   접근 제한자(Access Modifier)
        
        -   특정 오브젝트에만 사용되는 변수
        -   논리형 변수(bool)
        -   컴포넌트 참조 변수
        -   메서드(함수), 이벤트, 람다식 등
        -   인터페이스
        -   추상 클래스
        
    2.  작성 스타일
        -   변수
        -   그 외
    
    3.  인스턴스 초기화

---

## 1. 개요

본 문서는 클라이언트 프로그래머 간 코딩 스타일 통일을 위한 코드 작성 규칙 문서입니다.

모든 코드는 해당 규칙을 원칙으로 작성하며, 위반 사항을 발견한 경우 최대한 빨리 Code Review를 통해 지적합니다.

본 문서에 명시된 규칙은 프로그래밍 파트 간 협의에 따라 추가/삭제/수정될 수 있습니다.

---

## 2. 들여쓰기 및 중괄호

### 2.1. 들여쓰기 규칙

*   **들여쓰기(indent)** 는 공백 4칸을 사용합니다.

*   **스페이스바 4회 사용**을 권장하며, **탭(Tab)** 의 경우 입력 시 **에디터 상에서 공백 4회가 입력되도록 설정했음을 확실히 확인한 경우에만 사용**합니다.

```c#
class ExampleClass
{
  int twoSpace;				// Wrong
    int fourSpace;			// OK
    
    int oneTab;				// Limitedly OK
}
```

*   또한 짧은 문장이라 할 지라도 새로운 코드의 경우 다른 줄에 작성합니다.

```c#
class ExampleClass
{
    if(shortStatementOnSingleLine) break;	// Wrong
    
    else
        break;					// OK
}
```

*   **주석** 의 경우 한 행의 주석은 해당 행의 끝에 작성하며, 블록 단위 주석은 블록의 위 행에 새로 작성합니다.

    또한 // 이후 한 칸의 띄어쓰기를 작성하며, 주석의 첫 글자는 대문자로 표기합니다.

    주석의 마지막에는 마침표를 찍습니다.

    주석은 가능한 한 같은 열에 정렬되도록 합니다.

```c#
//주석 작성의 올바른 예.
class CorrectExampleClass
{
    public static ExampleClass instance = null;		// Line comment 1.
    private int? exampleField = null;			// Line comment 2.
    
    //Block comment 1.
    void foo()
    {
        //Code
    }
}

/////////////////////////////////////////////////////////////////////////////////////

//주석 작성의 부적절한 예
class WrongExampleClass
{
    public static ExampleClass instance = null; //line comment 1 ...주석의 첫 글자는 대문자로, 마지막에는 마침표를 명시합니다.
    //line comment 2 ...행 주석은 위에 달지 않습니다. 또한 행 주석 간에는 열을 맞춰줍니다.
    private int? eaxmpleField = null;
    
    void foo()	//block comment 1 ...블록 주석은 옆에 달지 않습니다.
    {
		//Code
    }
}
```

*   **다른 로직으로 이동하는 경우**, 1행을 띄워 작성합니다.

```c#
class CorrectExampleClass
{
    playerRigidbody = GetComponent<Rigidbody>();
    playerAnimator = GetComponent<Animator>();
    							// 새로운 로직이 시작될 때 한 행을 띄어 씀.
    foreach(int a in arr)
    {
        //another logic
    }
}
```

### 2.2. 중괄호 규칙

*   **중괄호**는 기본적으로 **BSD Style**로 작성합니다.

```c#
class CorrectExampeClass
{
    // This is BSD Style.
    for(int i=0;i<5;i++)
    {
        // OK
    }
}

class WrongExampleClass {
    // This is K&R Style.
    for(int i=0;i<5;i++) {
        // Wrong
    }
}
```

*   **여는 중괄호 ' { '** 는 일반적으로 새 줄에 배치하며, **닫는 중괄호 ' } '** 는 여는 중괄호와 다른 줄에 배치합니다.

```c#
//....

int GetField() {return this.field};			// Wrong

void SetField(int field) 
{ 
    this.field = field;					// OK
}
```

*   단, **열거체**와 **자동 프로퍼티** , **배열** 등 **단순히 이니셜라이저를 나열하는 경우** 한 줄에 중괄호를 배치할 수 있습니다.

```c#
//...

int myField {get; private set;}
enum myEnumeratror {zero, one, two, three};
```

-----

## 3. 변수/함수

### 3.1. 명명법

*   필드, 메서드의 **접근 제한자**는 **private의 경우만 생략**하며, 클래스의 접근 제한자는 반드시 명시합니다.

```c#
// OK
public class ModifierClass
{
    int a;				// OK
    private int b;			// Wrong
    public int c;			// OK
    public static int d;		// OK
    protected e;			// OK
}
```

*   **특정 오브젝트에게만 사용되는 변수**는 오브젝트명을 변수명 앞에 명시합니다.

```c#
class PlayerController
{
	private Rigidbody rigidbody;		// Wrong
	private Rigidbody playerRigidbody;	// OK
}
```

*   **논리형 변수(bool)** 는 의문문 형태로 명명합니다.

```c#
bool finish = true;		// Wrong
bool isFinish = true;		// OK
```

*   **컴포넌트(또는 스크립터블 컴포넌트) 참조 변수**의 경우 변수명에 해당 컴포넌트 타입을 확실히 명시합니다.

```c#
int health;				// 컴포넌트가 아니므로 타입 명시 필요 X
Transform playerTransform;		// OK. Transform 컴포넌트 참조 인스턴스이므로 타입 명시
Rigidbody playerRig			// Wrong
```

*   **메서드(함수), 이벤트, 람다식 등**은 **동사+목적어** 또는 **동사+전치사+목적어** 형태로 명명합니다.

```c#
// Wrong
void MyField()
{
    return myField;
}

// OK
void GetMyField()
{
    return myField;
}

// OK
void GoForBattle()
{
    //Code
}
```

*   **인터페이스**는 이름 앞에 **'대문자 i'** 를 명시합니다.

```c#
// Wrong
public interface Status
{
    //...
}
// OK
public interface IStatus
{
    //...
}
```

*   **추상 클래스**는 이름 앞에 **'Ab'** 를 명시합니다.

```c#
// Wrong
public abstract class Controller
{
    //...
}
// OK
public abstract class AbController
{
    //...
}
```

*   **코루틴(Corountine)** 은 이름 뒤에 **'Coroutine'** 을 명시합니다.
```c#
// Wrong
IEnumerator ObjectMove()
{
    //...
}

// OK
IEnumerator ObjectMoveCoroutine()
{
    //...
}
```

### 3.2. 작성 스타일

*   **변수**의 경우 **Camel style**로 표기합니다.

```c#
int myFirstField;	// Camel style. 첫 글자만 소문자, 이후 새로운 단어가 등장하면 대문자로 구분합니다. 모든 변수(필드)는 이렇게 작성합니다.

int MyFirstField;	// Pascal style.

int my_first_field;	// Snake style.
```

*   **그 외 모든 것들(타입, 메서드, 함수, 프로퍼티 등)** 은 **Pascal style**로 표기합니다.

```c#
//Wrong
class myClass
{
	int MyField;
    public myField
    {
        get;
        set;
    }
    
    void myMethod()
    {
        //Code
    }
}

// OK
class MyClass
{
    int myfield;
    public MyField
    {
        get;
        set;
    }
    
    void MyMethod()
    {
        //Code
    }
}
```

### 3.3. 인스턴스 초기화

*   **전역 인스턴스**의 경우 예외적인 경우가 아닌 한 **Awake**와 같은 생성자 역할 메서드에서 참조 관계를 설정합니다.

```c#
class PlayerController
{
    private Rigidbody playerRigidbody = GetComponent<Rigidbody>();		// X
    
    private AudioSource playerAudio;
    
    void Awake()
    {
		playerAudio = GetComponent<AudioSource>();			// OK
    }
}
```


