## 1. Resource란 무엇인가?

> 앱에서 사용되는 코드로 쓰이지 않은 모든 것들<br>
> 예시 : 사진, 벡터, Localized Strings...

* Resource의 종류들


## 2. res : Resources를 모아놓은 폴더
* 프로젝트 상 'res' 폴더에 기본적으로 다음과 같은 패키지들이 존재
  * drawable
    * 시각적인 모든 것과 관련된 폴더
    * 단순 사진뿐만 아니라(png, jpeg...), 벡터 그래픽(xml 포맷으로 바뀔 수 있는 svg파일)도 넣을 수 있다.
  * mipmap
  * values
  * xml

## 3. Resources에 접근하는 방법

* 리소스 id 기반 접근
  * 모든 리소스 파일들은 고유한 아이디를 가지고 있는데, 이 아이디들은 Int 형태
  * 각 리소스들을 구분하기 위하여 사용
  * R.리소스명.파일명 형태

## 4. drawable 이용

### ① jpg 파일 띄우기

  * res > drawable > kermit.jpg 파일을 띄우고자 함 : resources.getDrawable(id, theme)
  * Context에 접근할 수 있는 환경에서 resources 메소드를 사용 가능

  `val drawable = resources.getDrawable(R.drawable.kermit, null)`

  * 그렇지 않은 환경에서 사용하고자 한다면, 

  `val drawable = applicationContext.resources.getDrawable(R.drawable.kermit, null)`

  * Composable 함수 Image 컴포넌트 사용

  `Image(painter = drawable, contentDescription = "image")`

### ② Vector Graphic 사용하기
> android app은 기본적으로 svg 파일을 읽어낼 수 있는데, 이에 따라 svg 파일을 xml 파일로 변환할 수 있다.

* drawable > new > vector asset
* 생성하기

## 5. mipmap

* 애플리케이션의 실행 아이콘을 두기 위해 사용
* 디바이스의 크기 별 해상도 이슈로 인함. 다른 크기의 아이콘을 두어야 하기 때문.
* hdpi, mdpi, xhdpi, xxhdpi, xxxhdpi... 

## 6. values
  * colors
  * strings
  * themes
  > qualifier를 이용하여 다양한 상황에 맞게 띄워줄 수 있음..

  * 사용법
    * Activity 내에서
    `val color = getColor(R.color.purple200)`
    * composable이 사용되는 곳에서
    `val color = colorResource(id = R.color.purple_200)`

## 7. qualifier란 무엇인가?

  > res 폴더의 resources 파일들을 보면, 파일명 뒤에 괄호로 어떤 것이 쓰여있는 것들이 있음

  * 해당 리소스가 특정 디바이스 configuration에서만 사용됨을 의미
  * 같은 이름으로 다양한 qualifier를 가진 리소스를 생성하면, 상황에 따라 보여지는 resource를 다르게 할 수 있다. 이를 안드로이드가 자동적으로 수행해주며, 개발자는 조건문을 사용하여 상황에 따라 보여줄 리소스를 직접 설정할 필요가 없다.

* resource의 qualifier를 설정하는 방법
  * new resource file > available qualifiers에서 추가

* qualifiers

  * v24
    * 해당 리소스가 안드로이드 디바이스 API 레벨 24이상부터 사용될 수 있음을 의미
    * 그 이하 버전 디바이스의 경우, 사용되지 않음

  * country code -> 추가 후 국가 코드 설정(germany : 24)
    * 디바이스가 해당 국가에 있어야만 사용됨

  * smallest screen width -> 디바이스 크기에 따라 다양한 뷰를 보여주기 위함(태블릿 등..)
    * dp 단위로 설정 가능

  * Night Mode : 특정 리소스를 나이트 모드에서만 보여지게 함(night / not night 선택 가능)
    * 텍스트와 달리 vector graphic의 경우 안드로이드가 자동적으로 밤에 색을 바꿔주지 않음
    * 이 때 같은 이름으로 night mode의 vector를 따로 마련해두면, 알아서 밤에 해당 벡터를 띄워줌

## References
* https://developer.android.com/guide/topics/resources/providing-resources?hl=ko
* https://youtu.be/vj1ZdUfPlJM