`Task와 Backstack은 안드로이드에서 Navigation과 관련된 가장 기초적인 개념`

> 목차<br>
> 1. Backstacks
> 2. Tasks
> 3. Launch Modes

<br>

## 1. Backstacks

### ① Backstack이란 무엇인가?

  > How Screens are Arranged

* 화면들의 정렬 모습을 표현하기 위해 존재하는 자료구조

* 모든 애플리케이션에는 고유한 Backstack이 존재
  * Activity(Screen)들을 쌓아놓은 Stack 형태

* Backstack의 원리
  * Backstack에서 가장 위에 존재하는 Activity -> 사용자의 시야에 나타나는 Activity
  * 화면을 `Navigate하는 시점`마다 Backstack 내부에 `Activity를 push 혹은 pop`
    * 이 과정에 따라 사용자의 시야에서 보이는 Activity가 결정
  * push : 사용자가 새로운 Activity/Screen를 열 때
    * startActivity()
  * pop : 사용자가 뒤로가기 버튼을 누를 때 혹은 액티비티 종료 코드
    * finish()

### ② 예시 : 브라우저 앱 실행 과정

  ![Untitled](https://github.com/kmkim2689/Android-Wiki/assets/101035437/5a08407c-1760-402c-b0d8-6517e224e3d2)

* 상황 가정

  * 사용자는 Browser 애플리케이션을 이용하여 Browser Screen을 띄운 상태로, url을 입력할 수 있고 그 결과를 화면에서 확인할 수 있다.

  * push
    * 유저가 만약 북마크 같은 브라우저 앱의 다른 기능을 사용한다면? (= 다른 스크린으로 이동한다면?)
    * 애플리케이션의 Backstack에 Bookmark Screen이 push된다.(즉, 위에 쌓이게 됨). 해당 스크린은 백스택에 가장 위에 있는 스크린이며 사용자의 시야에 나타나는 스크린이다.
    * 이 상태에서 다시 유저가 북마크를 추가하기 위한 버튼을 누르면, 백스택에 또 다른 스크린(New Bookmark Screen)이 push되며 시야에서 보이게 된다.

  * pop
    * New Bookmark Screen이 보이는 시점에서 뒤로가기 버튼을 누르면, New Bookmark Screen이 스택에서 pop된다. 그러면 가장 스택에서 가장 위에 존재하는 스크린은 Bookmark Screen이 되며, 해당 스크린이 시야에서 보여지게 된다.

<br>

## 2. Tasks

### ① Task란 무엇인가?

  > Task = Whole thing of Backstack

* Backstack 단위로 내부에 존재하는 **모든 Activity/Screen들**을 모아놓은 집합체

* Backstack vs Task

  * Backstack : 어떻게 화면들이 '정렬'되어 있는지에 관함. 
    * Backstack에 화면들이 쌓여있는 순서, 즉 어떤 화면이 가장 위에 있고 어떤 화면이 가장 아래에 있는지 등을 중점적으로 고려

  * Task : Backstack에 있는 모든 화면들을 하나의 단위(Unit)로 간주한 것
    * 하나의 Application에서 Backstack에 쌓인 모든 Screen = 하나의 Task

* Task의 특징
  * Android 디바이스는 여러 개의 다양한 Task를 가진다.
  * 우리는 스마트폰 사용 시, Android 운영체제는 여러 개의 Task를 수행시킨다. 우리는 하나의 애플리케이션(하나의 Task)만을 사용하지 않고, 수많은 애플리케이션을 사용하기 때문

<br>

### ② 예시 : 브라우저 -> 인스타그램 Navigation 과정

![Untitled](https://github.com/kmkim2689/Android-Wiki/assets/101035437/c6ca1817-83f9-4290-8d0c-47fad6e41b4b)

- 만약, 위에서 예로 들었던 브라우저 애플리케이션에서 인스타그램 링크를 눌렀을 경우, 기존의 브라우저 앱이 실행되는 와중에 인스타그램 애플리케이션이 실행
  - 이 시점에서, 새로운 애플리케이션이 실행되는 만큼 ‘새로운 task’가 실행
  - 즉 안드로이드 시스템 상에서 2개의 task가 실행되고 있는 것

- 인스타그램 태스크에서 2개의 화면이 백스택에 있는 와중에 뒤로가기를 2번 실행한다면, 인스타그램 태스크는 사라지고 브라우저 태스크의 스택 최상단에 있는 new bookmark screen이 시야에서 보여지게 될 것이다.
  - 특정 애플리케이션의 Backstack 내부에 아무런 Activity/Screen도 남아있지 않게 된다면, Task는 더 이상 존재하지 않게 됨

<br>

## 3. Launch Modes

### ① Launch Mode란 무엇인가?

* Backstack에 새로운 Activity가 push되는 방식을 정의
* 설정 방법
  * AndroidManifest.xml > activity 태그 > launchMode 속성을 설정

<br>

### ② Launch Mode의 종류

* standard
  * default mode
  * Activity는 여러 번 인스턴스화 될 수 있으며, 각 인스턴스는 서로 다른 Task에 속할 수 있음
  * 한 Task(애플리케이션) 내부에서 해당 Activity는 여러 번 실행될 수 있다.
  * 예를 들어, 크롬의 Browser Activity의 launch mode가 standard로 설정되었다면,
    * Browser Activity에서 다른 앱을 실행시키는 링크를 클릭하여 다른 앱으로 이동
    * 다른 앱에서 Browser Activity로 이동하는 링크를 클릭
    * 크롬의 Backstack에는 Browser Activity가 두 번 쌓이게 됨. 즉, Browser Activity에 대한 두 개의 인스턴스가 생성되어 스택에 쌓이게 된 셈. 물론 뒤로가기 버튼 등을 통해 최상단의 Activity Instance를 종료시키면, 다른 Browser Activity가 보이게 됨

* singleTop
  * Task의 Backstack **최상단**에 특정 액티비티의 인스턴스가 존재하면, 새로운 인스턴스를 생성하지 않고 이미 만들어진 인스턴스로 navigate 시키겠다는 의미
  * 예를 들어, 크롬의 Browser Activity의 launch mode가 singleTop로 설정되었다면,
    * 크롬의 Backstack에서 Browser Activity가 최상단에 위치하는 상황에서, 다른 앱에서 Browser Activity로 이동하는 링크를 클릭했다면, 크롬의 Backstack 상에서는 **아무런 변화도 일어나지 않는다.**
    * 다른 앱에서 링크를 클릭 시, 별도로 인스턴스를 만들지 않고 Activity의 기존 active instance로 navigate
  * Task의 맨 위에 Activity의 Instance가 이미 존재하는 경우라면, onNewIntent() 메소드를 호출하여 인텐트를 기존 인스턴스로 라우팅
  * 반면, Activity의 Instance가 최상단에 존재하지 않는다면, 여러 개의 인스턴스를 호출할 수 있음에 유의

<br>

  > standard vs singleTop Comparison from Android Developers<br>  예를 들어 작업의 백 스택이 루트 활동 A와 활동 B 및 C 그리고 맨 위의 활동 D로 구성되어 있다고 가정합니다(스택은 A-B-C-D이며 D가 맨 위에 있음). D 유형 활동의 인텐트가 도착합니다. D에 기본 "standard" 실행 모드가 있으면 클래스의 새 인스턴스가 실행되고 스택이 A-B-C-D-D가 됩니다. 하지만 D의 실행 모드가 "singleTop"이면 D의 기존 인스턴스는 [onNewIntent()](https://developer.android.com/reference/android/app/Activity?hl=ko#onNewIntent(android.content.Intent))를 통해 도착한 인텐트를 받습니다. D의 기존 인스턴스가 스택의 맨 위에 있기 때문이며 스택은 계속 A-B-C-D로 유지됩니다. 그러나 B 유형 활동의 인텐트가 도착하면 B의 새 인스턴스가 스택에 추가되며 B의 실행 모드가 "singleTop"이더라도 그렇습니다.

<br>

* singleTask
  * task에 특정 Activity의 인스턴스가 이미 존재하는 상황에서 또 다시 같은 Activity의 인스턴스 생성을 요청하면, 기존의 task가 아닌 독립된 다른 task에 해당 Activity의 인스턴스가 추가
  * 어떤 경우에 사용되는가? : 유저를 이미 존재하는 액티비티의 인스턴스로 보낼 수 없는 상황에서 사용
    * 예를 들어, 브라우저와 인스타그램을 같이 사용하는 경우
      * 브라우저의 Bookmark Activity에 있는 상태에서, Browser Activity로 이동(Backstack에는 두 개의 액티비티 인스턴스가 존재)
      * Browser Activity로 어떤 정보를 보다가 인스타그램으로 넘어가는 링크 클릭
      * 인스타그램의 게시글을 보다가 Browser Activity로 넘어가는 광고 클릭
      * 브라우저(Browser Activity)로 넘어온 상태에서, 뒤로 가기를 눌렀을 때 어떤 일이 일어나야 하는가?
        1. 다시 인스타그램으로 돌아온다. -> Browser Activity가 singleTask로 설정된 경우
        2. BookMark Activity로 넘어온다. -> Browser Activity가 singleTop으로 설정된 경우
        3. 또 다른(처음에 Bookmark Activity에서 열었던) Browser Activity로 넘어온다 -> standard로 설정된 경우
      * 다시 인스타그램으로 돌아오는 것(1)이 사용자에게 좋을 것. 이미 존재하는 task 상에서 처리하도록 한다면, 사용자들은 사용에 불편함을 겪을 수 있음

<br>

* singleInstance
  * singleTask와 동일하나, singleInstance로 지정된 Activity가 추가된 Task에서는 다른 Activity를 추가할 수 없으며, 다른 Activity는 별도의 Task에 추가된다. 즉 task 하나에는 singleInstance activity가 최상단에 위치한 경우 그 순간부터 Activity 인스턴스 추가 시 다른 task에 추가되기 시작
  * 잘 사용되지는 않으며, 결제 앱으로 넘어가는 경우 같이 보안 이슈 등을 신경써야 할 때 주로 사용

<br>

## References
* https://youtu.be/Z0AzoFOiH9c
* https://developer.android.com/guide/components/activities/tasks-and-back-stack?hl=ko
* https://yebon-kim.tistory.com/6