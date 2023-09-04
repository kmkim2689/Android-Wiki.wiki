## 1. Context란 무엇인가?

> Interface to global information about an application environment. This is an abstract class whose implementation is provided by the Android system. It allows access to application-specific resources and classes, as well as up-calls for application-level operations such as launching activities, broadcasting and receiving intents, etc.

* **Context(android.content)라는 Class의 Instance**

* 왜 Context라고 불리는가?
  * 애플리케이션이 전체 안드로이드 운영체제라는 광범위한 범위에서 동작할 수 있도록 문맥을 부여하기 때문

* Context는 Activity, Service, Application의 super class
  ![image](https://github.com/kmkim2689/Android-Wiki/assets/101035437/304ac559-4680-4b43-b05b-8efe0ec3fa12)

  * 예를 들어, Activity 클래스 내부에서 다음과 같이 context 변수를 선언 가능하다. Application 클래스와 Service 클래스도 마찬가지
  ![image](https://github.com/kmkim2689/Android-Wiki/assets/101035437/2b1e902a-d5ac-40bc-9488-df1d0af4002a)
  * 해당 코드에서, 위의 context는 Activity에서 선언되었으므로 Activity Context라고 하며, 아래의 Context는 Application 클래스에서 선언되었으므로 Application Class라고 일컫는다.


## 2. Context는 어디에 쓰이는가?

> **애플리케이션 내부의 시스템 컴포넌트 혹은 다른 애플리케이션와 통신**하는 **모든 곳**에서 사용된다.

* Middleman... A bridge between Android Application and the rest of the Android OS

* 즉, 다른 컴포넌트와 통신하는 일이 없는 객체는 Context를 사용한다고 볼 수 없다.
> class MyClass { } // 이 클래스에서는 안드로이드 생태계와의 어떠한 connection도 없음. 단순한 kotlin class일 뿐

* 파일을 통해 어떤 데이터를 쓰려고 한다면, 다른 애플리케이션이랑 통신하는 작업이 포함되기 때문에 Context 클래스를 사용
> class MyClass(private val context: Context) { // 쓰기 작업 }

* 예시
  * resource(res 폴더)에 접근하여 정적인 이미지를 가져오려고 할 때, string에 저장된 문자열을 가져올 때와 같이 resource를 사용할 때 Context 필요
  * database 혹은 preferences에서 어떤 데이터 저장 시, 안드로이드 디바이스의 물리적인 파일 시스템에 무언가를 저장해야 할 것이다. 파일 시스템은 Android Component 내지 Android System의 일종이므로, Context가 필요
  * 한 Activity에서 다른 Activity를 실행(같은 앱이든 다른 앱이든) 시, 역시 Context가 필요
    * 예를 들어, 파일 관리 애플리케이션에서 txt 파일을 열 때, txt 파일을 지원하는 다른 애플리케이션으로 넘어가야 할 것인데, 이 때 다른 애플리케이션의 Activity를 실행시키기 위해서는 Context가 필요

## 3. Application Context vs Activity Context

* Lifetime에서 차이를 보인다.

### Application Context
* 애플리케이션에서 전역적으로 가지고 있는 정보들이 담긴 Context
* Application이 Destroy되는 시점에 Context 역시 Destroy된다.

### Activity Context
* Activity Context는 해당 Activity에 대한 컴포넌트/자원 등에 대한 사용 정보들을 담고 있다.
* Activity가 살아있는 동안 해당 Context가 유지된다. active as long as the Activity is active
  -> Activity가 Destroy된다면, Activity가 사용하는 모든 컴포넌트 및 자원들이 메모리로부터 제거된다. 즉 Context에 있던 모든 정보들 역시 사라지게 되며, destroy된다.

### 이것들을 구별해서 사용하는 이유?
* Activity 클래스의 생명주기를 고려하지 않고 다른 클래스에서 Activity Context를 사용하는 경우, Memory Leak 발생 가능
* Activity 외부의 다른 클래스에서는, Activity Context를 선언하지 않는 것이 좋은 선택
  * 특히 ViewModel 상에서 Activity Context를 선언하는 것은 매우 위험하다. ViewModel의 경우 Activity의 생명주기를 따르지 않음. Configuration Change가 발생시 ViewModel은 Destroy되지 않기 때문에 Memory Leak 발생
* 반면, Application Class 외부의 다른 클래스에서 Application Context를 선언하여 사용하는 것은 괜찮다. Application보다 더 긴 생명주기를 가지는 것은 없기 때문이다.
  * 예를 들어, Activity에서 application context에 접근하기 위해 다음과 같은 코드 사용 가능
  > this.applicatonContext
* 그럼에도 불구하고, 어떤 Activity만이 가지고 있는 정보에 접근해야만 하는 상황에서는 Activity Context를 Memory Leak에 유의하며 사용할 것
  * 예를 들어, 특정 화면에서 유저에게 특정 권한을 요구하는 경우
  `ActivityCompat.requestPermissions(activity: ActivityContext, ...)`
  * Normal Context를 사용하지 않음. Activity Context를 첫 번째 인자로 넘겨주어야 함
  * 현재 있는 Activity에 대한 정보가 필요한데, 그 이유는 'Activity'의 위에 Dialog를 보여주어야 하기 때문

## cf) Memory Leaks
안드로이드 앱에서 Memory Leak는 앱이 더 이상 사용하지 않는 메모리를 제대로 해제하지 않아 발생하는 현상입니다. 이로 인해 앱이 메모리를 지속적으로 소비하고, 결국 앱이 느려지거나 충돌할 수 있습니다. Memory Leak를 방지하는 데 중요한 역할을 하는 요소 중 하나가 Context입니다.

Context는 안드로이드 앱에서 사용 가능한 시스템 리소스에 대한 액세스를 제공하는 추상 클래스입니다. 액티비티(Activity)와 서비스(Service) 등의 구성요소들은 Context를 통해 안드로이드 시스템과 상호작용합니다. 그러나 Context는 메모리 누수를 발생시킬 수 있는 주요한 원인 중 하나이기도 합니다. 이를 이해하려면 Context의 생명주기를 알아야 합니다.

안드로이드 앱에서는 다양한 유형의 Context가 존재합니다. 대표적으로 액티비티 컨텍스트(Activity Context), 어플리케이션 컨텍스트(Application Context), 브로드캐스트 리시버 컨텍스트(Broadcast Receiver Context) 등이 있습니다.

Memory Leak가 발생하는 경우의 일반적인 패턴은 다음과 같습니다:

Static Context: 정적(static) 변수에 Context를 할당한 경우. 이 경우 Context가 앱의 생명주기 동안 계속 유지되므로 GC(Garbage Collector)가 해당 Context를 해제할 수 없게 됩니다.

비활성화된 액티비티 참조: 액티비티 내에서 비동작 상태의 객체나 쓰레기 객체를 참조하는 경우. 이로 인해 해당 액티비티가 종료되어도 GC가 해당 객체를 해제하지 않습니다.

장기 실행 작업 내의 Context: 액티비티와 같은 Context를 사용하여 장기 실행 작업을 시작한 경우. 예를 들어, 백그라운드 쓰레드에서 Context를 사용하여 네트워크 호출을 수행하는 경우입니다. 이렇게 하면 작업이 완료되어도 해당 Context가 계속 유지되고 메모리 누수가 발생할 수 있습니다.

Memory Leak를 방지하기 위해 다음과 같은 접근 방법을 사용할 수 있습니다:

ApplicationContext 사용: 액티비티보다 더 긴 생명주기를 가지고 있는 어플리케이션 컨텍스트를 사용하면, 액티비티의 생명주기와 관계없이 메모리 누수를 줄일 수 있습니다.

WeakReference 사용: 액티비티와 같은 생명주기를 가진 객체를 참조할 때는 WeakReference를 사용하여 약한 참조를 유지합니다. 이렇게 하면 GC가 해당 객체를 수거할 수 있습니다.

메모리 관리에 주의: 정적(static) 변수에 Context를 할당하지 않도록 주의합니다. 필요한 경우, Application 클래스를 사용하여 공유하거나 액티비티가 필요한 곳에만 전달합니다.

비동기 작업 관리: 비동기 작업을 수행할 때, Activity의 상태를 체크하여 작업이 불필요한 경우 중단하고 메모리 해제를 수행합니다.

Memory Leak를 찾아내고 예방하는 것은 안드로이드 앱 개발에서 중요한 부분입니다. Android Studio와 같은 개발 도구를 사용하여 메모리 누수를 감지하는 것이 도움이 될 수 있으며, LeakCanary와 같은 라이브러리도 메모리 누수 문제를 진단하는 데 도움이 될 수 있습니다.

## References

* https://medium.com/swlh/context-and-memory-leaks-in-android-82a39ed33002
* https://www.youtube.com/watch?v=YdnM2ZvrIFM&list=PLQkwcJG4YTCSVDhww92llY3CAnc_vUhsm&index=4