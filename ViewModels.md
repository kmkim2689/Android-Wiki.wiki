> 목차<br>
> 1. ViewModel이란 무엇인가?
> 2. Android ViewModel 예시


## 1. ViewModel이란 무엇인가?

> 앱을 개발할 때, 코드 작성에 있어 일관성을 유지하고자 하는데 이는 확장성과 가독성을 높이기 위함. 이를 위해, 우리는 아키텍처 및 디자인 패턴이라는 것을 활용함. 안드로이드에서는 특히 MVVM 아키텍처가 가장 널리 받아들여지는 디자인 패턴으로, Model, View, ViewModel로 구성되어 있음. 그 중 ViewModel이라는 것의 역할에 대해 알아보고자 함.

  ![image](https://github.com/kmkim2689/Android-Wiki/assets/101035437/931986f4-4e96-41ff-9683-640de3ed08dc)

### MVVM의 데이터 처리 과정

  ① ui sends user actions to viewmodel(button clicks, swipe to different page...)

  ② viewmodel reacts to user action and update model

  ③ notify changes to viewmodel

  ④ notify changes to ui

  > 데이터 소스 접근과 관련이 없는 경우, ②, ③ 과정 생략<br>
  > ex) 클릭시 단순히 버튼의 색깔만 바꾸고자 하는 경우

<br>

### MVVM의 구성 요소
  * View : 앱의 UI 컨텐츠를 가리킴
  * Model : 앱에서 사용될 데이터를 담아놓은 장소로, 주로 데이터베이스나 remote API를 처리할 수 있는 코드가 여기에 해당
  * ViewModel : View와 Model을 잇는 가교(Bridge) 역할

  > 1. Model로부터 raw data를 가져와서,
  > 2. 그 raw data를 ui에 띄우기 좋은 format로 잘 가공하여
  > 3. ui readable 데이터를 View에 넘겨주는 역할

  * Model에서 가져온 데이터 형태를 그대로 활용하여 ui에 띄우는 것은 사용자가 알아보기 힘들며 그렇게 하는 일도 거의 존재하지 않음... 타임 스탬프 데이터가 그 예시로, long number로 이뤄져 있는 데이터를 사용자가 보기 쉽도록 하기 위해 date와 local time 등으로 정제할 필요가 있음
  * viewModel의 역할은 ui에서 별도의 데이터 처리 없이 바로 viewmodel로부터 그대로 가져온 데이터를 토대로 ui에 띄워줄 수 있도록 한다는 점

<br>

### 결국, ViewModel은 View를 위해 맞춤으로 제작된 Model
  * Android 개발에서는 1개의 화면 단위에 1개의 ViewModel을 두는 것이 일반적이다.
  * 그렇게 함으로써, ViewModel은 View(해당 화면) 계층으로부터 오는 모든 사용자 동작을 받아들이고 관련 변경사항을 state 변수들에 반영하여 화면에 update

<br>

## 2. Android ViewModel 예시

### ① ViewModel 클래스 생성

* 클래스가 ViewModel을 상속받지 않는다면, ViewModel의 제 기능을 할 수 없다.
  * Configuration Change 발생 시 Activity는 destroy되며 ViewModel에 담아놓은 state들이 모두 초기화되는 문제(Activity recreation으로 viewmodel의 인스턴스도 다시 선언)

* ViewModel() : **only be destroyed** when user actually **pops the activity** from the backstack!!!
=> 화면(액티비티)의 생명주기를 따르지 않도록 하는 ViewModel을 생성 -> 액티비티의 configuration change로 인한 destroy에도 viewmodel 인스턴스는 그 영향을 받지 않는다. 결과적으로 viewmodel은 데이터를 유지할 수 있게 되는 것

### ② Screen에서 유지해야 할 state 변수들과 발생 가능한 모든 User Action들을 함수 형태로 정의
* 간단한 예시 : 화면의 백그라운드 색상을 변경하는 사용자 액션

`class ContactsViewModel: ViewModel() {<br>    // mutableState -> 해당 변수에 변화 발생 시마다, Jetpack Compose가 자동으로 해당 데이터를 사용하는 곳을 update<br>    var backgroundColor by mutableStateOf(Color.White)<br>        private set // 이것을 private set로 만든다. ViewModel 내부에서만 해당 값을 바꿀 수 있어야 하기 때문(즉, UI 레벨에서 이 변수를 변경할 수 없도록 한다.)<br><br>    // 버튼 클릭 시 호출<br>    fun changeBackgroundColor() {<br>        // white to red<br>        backgroundColor = Color.Red<br>    }<br>}'

### ③ Activity에서 사용

// 인스턴스 선언 방법 1 - 액티비티 전역적으로 사용하도록 하는 방법(onCreate 이전에 선언)
// private val viewModel by viewModels<ContacksViewModel>()

Surface(color = viewModel.backgroundColor) {
// 인스턴스 선언 방법2 - 해당 화면에 대해서만 viewmodel 접근이 가능하도록 하고 싶다면
// inside specific compose
// 별도의 dependency 필요... lifecycle-viewmodel-compose
val viewModel = viewModel<ContactsViewModel>()
Button(onClick = {
    viewModel.changeBackgroundColor()
}) {
    Text(text = "change color!")
}
}

## ViewModel에 생성자가 필요한 경우(dependencies)
* contactsviewmodel에 helloworld 변수가 필요하다고 가정
  * contactsviewmodel에 생성자로 넣는 작업 선행
* 일반적인 인스턴스 선언으로 액티비티에서 사용할 수 없음
* Factory 개념을 도입하는 것이 필요

val viewModel = viewModel<ContactsViewModel>(
    factory = object: ViewModelProvider.Factory {
        // viewModel의 instance를 'create'
        override fun <T: ViewModel> create(modelClass: Class<T>): T {
            return ContactsViewModel(helloWorld = "helloworld") as T
        }
    }
)

* 그 외, hilt, koin, dagger 등 다른 라이브러리를 활용 가능

<br>

## References

* https://www.youtube.com/watch?v=9sqvBydNJSg&list=PLQkwcJG4YTCSVDhww92llY3CAnc_vUhsm&index=3
* https://developer.android.com/topic/libraries/architecture/viewmodel?hl=ko