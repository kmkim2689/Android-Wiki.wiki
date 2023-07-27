# Android Activities

> **목차**<br>
> 1. Activity의 첫 인상
> 2. Activity란 무엇인가?
> 3. Activity의 구현 방식
> 4. Activity의 가장 큰 특징 - Lifecycle


<br>

## 1. `Activity`의 첫 인상
> 새로운 안드로이드 프로젝트 생성 시, 가장 먼저 `MainActivity`라는 클래스를 마주치게 된다. 이 클래스는 Jetpack Compose로 생성된 프로젝트인 경우 `ComponentActivity` 클래스를 상속받고, 그렇지 않은 프로젝트의 경우 `AppCompatActivity`를 상속받는다. 해당 클래스 안에는 기본적으로 onCreate라는 함수가 재정의되어있음을 알 수 있다.

<br>

## 2. `Activity`란 무엇인가?
* `Container for Screens` - 앱에서, 하나 혹은 그 이상의 스크린에 대한 Container

  > 해당 액티비티가 현재 스크린에서 활성화 되어있는지(띄워져있는지)/백그라운드에 있는지에 대한 정보를 담는다.

* `Unit of the Application` - 유저와 애플리케이션이 **상호작용**할 수 있는 단위로, Activity라는 이름에 걸맞는 의미

  > Entry Point로서 Activity. 유저가 A앱으로부터 B앱으로 이동하는 경우(크롬 앱에서 광고 링크를 눌러 쿠팡 앱의 특정 액티비티로 이동)를 예시로 들 수 있다. 결국 액티비티는 '사용자'의 어떤 `'활동'`에 의하여 진입하게 되는 컴포넌트의 일종인 것이다.

<br>

## 3. Activity 구현 방식
* 과거에는 주로 `하나의 Screen`을 `하나의 Activity`로 구현
* `Fragment`의 등장으로, 연관된 다양한 스크린들을 묶어 하나의 Activity에 구현 가능. Activity가 여러 Fragment들을 Host하는 셈 - Multiple Screens Bundled into One Activity(ex : Bottom Navigation)
* 현재는 `Jetpack Compose`를 활용하여, 앱 전체에서 단 하나의 액티비티만으로 여러 스크린들을 구현 가능

  > Jetpack Compose의 `MainActivity`가 `Entry Point`로서 역할(다른 애플리케이션으로부터의 진입점 역할)

<br>

## 4. Activity의 가장 큰 특징 - **`Lifecycle`**

> Activity는 특정 시점에 필요에 따라 생겨나고, 이용되며, 어느 순간 더 이상 필요하지 않게 된다.

* 안드로이드 Activity가 생겨나는 시점, 사라지게 되는 시점 등 Activity의 특정 시점 Lifecycle State(생명주기 상태)에 따라 반드시 처리해 주어야 할 일들이 존재

  > ex) Activity가 사라지게 되는 시점(Destroy)에서는, 해당 Activity와 관련된 모든 메모리 자원들을 해제시켜야 할 것

* Android Activity Lifecycle States

![activity_lifecycle](https://github.com/kmkim2689/Android-Wiki/assets/101035437/26be4ce1-2422-4d82-ab91-5e039c131795)

### ① onCreate() : Created Lifecycle State

* 호출 시기
  * Activity가 생성되었을 때 호출

* 활용 시기
  * 필요한 변수들을 초기화
  * 실제로 사용될 View와 UI 컨텐츠를 초기화
  * 그 외 초기화를 위하여 필요한 일련의 작업들

* 유저와의 관계
  * onCreate State에서 유저는 화면에서 액티비티에 관한 어느 것도 볼 수 없다.

### ② onStart() : Created State를 거치고, Start State로 전이

* 호출 시기
  * Created State에서 Start State로 완전히 넘어가고 호출

* 유저와의 관계
  * 유저가 Activity에 담겨있는 UI 컨텐츠를 볼 수 있게 된다.
  * 하지만, Activity와 아직 상호작용 할 수는 없다.
  * 연극을 보러 갔는데, 공연 자체는 시작되었고 커튼이 열리고 배우들과 연극에 필요한 제반 사항들(무대, 무대 장치 등)은 볼 수 있는 상태이지만 아직 연기는 시작이 되지 않은 상태로 비유 가능

### ③ onResume() : Start State 이후, Resume State로

* 호출 시점
  * Start State에서 Resume State로 넘어오는 경우
  * Pause State에서 Activity가 다시 Foreground로 돌아오는 경우

* 의미
  * 해당 액티비티가 완전히 Foreground에서 동작할 수 있음을 의미

* 유저와의 관계
  * 이 State에서, 비로소 유저는 액티비티와 상호작용할 수 있다.
  * 유저가 액티비티를 벗어날 때까지, 이 상태는 유지된다.

* Activity Running
  * 다른 일이 생기기 전까지는 Activity의 동작 상태를 유지

### ④ onPause()

* 호출 시점
  * ~~다른 액티비티가 Foreground에 나타날 때~~
  * 다른 UI 컨텐츠(Any Different Piece of UI)가 Foreground에 나타날 때 호출된다. 
    * ex : Dialog
  * 결국, Activity가 일부 보이지는 않지만 아직 해당 Activity가 백그라운드에서 작동하는 상태가 Pause상태라고 볼 수 있다.

* 발생
  * 이 시점에서, 액티비티에 필요한 모든 자원들은 아직 메모리에 유지된다.
  * 다이얼로그 같은 'Pieces of UI' 요소의 경우, 유저가 다시 액티비티로 돌아올 가능성이 농후한 것에 기인

* Activity가 만약 다시 Foreground로 돌아온다면?
  * User returns to the Activity
  * 다시 **Resume State**로 돌아온다. -> onResume() 호출


### ⑤ onStop() 

> navigate to another screen, only new screen is visible. no more previous screen

* 호출 시점
  * Activity가 더 이상 유저에게 보이지 않게 되는 경우(홈 버튼을 누르거나, 다른 액티비티로 이동하거나 등등)
  * not visible(stop) vs move away(pause) 구분
  * 예를 들어, A 액티비티에서 B 액티비티로 넘어가는 경우, A 액티비티에서는 onStop 호출되며, Stop State로 변화

* 유저와의 관계
  * 유저는 더 이상 해당 액티비티 일체를 볼 수 없게 된다.

* 다시 해당 Activity로 돌아오는 경우 이뤄지는 과정들
  1. onRestart() 호출 : 최소화 되었거나 보이지 않았던 액티비티가 다시 Foreground에 나타날 경우 호출되는 특별한 function
  2. onStart() 호출 : Restart State에서 Start State로 전이
  3. onResume() 호출 : 다시 유저와 상호작용 가능


### ⑥ onDestroy()

* 호출 시점
  * Activity가 Finish 된 시점 : **뒤로가기 버튼** 혹은 **finish() 메소드** 호출을 통해 의도적으로 종료 => 더 이상 필요하지 않게 되었으므로
  * 시스템에 의하여 Destroy되는 시점 : Android 운영체제가 더 높은 우선순위를 가진 애플리케이션에 대한 메모리 할당을 필요로 하는 경우, 애플리케이션을 강제로 종료
  * **Configuration Change가 발생하였을 때 : 일종의 Global Configuration Change 발생. 가장 보편적인 예시는 화면 회전(화면이 회전되면, 같은 Activity지만 보여주어야 하는 레이아웃도 바뀌어야 하므로 현재 보여지는 액티비티는 처음부터 다시 inflate되어야 할 것), 언어 변경**

* 동작
  * Activity와 관련된 모든 자원들은 메모리에서 제거(freed up)

<br>

## 주의 사항
  * onStop() 혹은 onDestroy()가 호출되지 않는 특정 경우들이 존재. Android Studio에서는 이것들의 호출을 보장해주지 않음.
  * 따라서 유저가 앱을 떠나기 전 정보를 저장해야 하는 경우 **onPause**에서 처리할 것이 권장됨

<br>

## References
* https://youtu.be/SJw3Nu_h8kk
* https://developer.android.com/reference/android/app/Activity