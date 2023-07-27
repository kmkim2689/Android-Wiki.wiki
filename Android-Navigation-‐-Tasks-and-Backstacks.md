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
  * pop : 사용자가 뒤로가기 버튼을 누를 때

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

* Backstack에 새로운 Activity가 push되었을 때 일어나야 할 동작을 정의한 것

<br>

### ② Launch Mode의 종류

* standard