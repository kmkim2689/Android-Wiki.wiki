> 목차<br>
> 1. ViewModel이란?


## 1. ViewModel이란 무엇인가?

> 앱을 개발할 때, 코드 작성에 있어 일관성을 유지하고자 하는데 이는 확장성과 가독성을 높이기 위함. 이를 위해, 우리는 아키텍처 및 디자인 패턴이라는 것을 활용함. 안드로이드에서는 특히 MVVM 아키텍처가 가장 널리 받아들여지는 디자인 패턴으로, Model, View, ViewModel로 구성되어 있음. 그 중 ViewModel이라는 것의 역할에 대해 알아보고자 함.

![image](https://github.com/kmkim2689/Android-Wiki/assets/101035437/931986f4-4e96-41ff-9683-640de3ed08dc)

* View : 앱의 UI 컨텐츠를 가리킴
* Model : 앱에서 사용될 데이터를 담아놓은 장소로, 주로 데이터베이스나 remote API를 처리할 수 있는 코드가 여기에 해당
* ViewModel : View와 Model을 잇는 가교(Bridge) 역할

  > 1. Model로부터 raw data를 가져와서,
  > 2. 그 raw data를 ui에 띄우기 좋은 형태로 잘 가공하여
  > 3. 정제된 데이터를 View에 넘겨주는 역할

  * Model에서 가져온 데이터 형태를 그대로 활용하여 ui에 띄우는 것은 사용자가 알아보기 힘들며 그렇게 하는 일도 거의 존재하지 않음... 타임 스탬프 데이터가 그 예시
  * viewModel의 역할은 ui에서 별도의 데이터 처리 없이 바로 viewmodel로부터 그대로 가져온 데이터를 토대로 ui에 띄워줄 수 있도록 한다는 점

