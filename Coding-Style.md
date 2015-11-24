## Java
기본적으로 Android Opensource Project에서 권장하는 Java Language Rules를 따릅니다.  
reference : https://source.android.com/source/code-style.html

### 변수명
변수명에대해서는 다음과같은 좋은 예가 있습니다.

| Good          | Bad            |
| :-------------| :------------- |
| XmlHttpRequest| XMLHTTPRequest |
| getCustomerId | getCustomerID  |
| class Html    | class HTML     |
| String url    | String URL     |
| long id       | long ID        |

위와 같은 네이밍 컨벤션을 따르면서, 클래스에 멤버변수로서 존재해야하는 변수(코드 상단에 선언되어야하는 변수)는 앞에 ```mXmlHttpRequest```와 같은 형태로 네이밍을 지어주세요. 단 특정 함수나 구역에서만 사용하는 지역 변수는 m을 붙이지 않습니다.

## XML