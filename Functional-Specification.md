* 안드로이드 LED 전광판 앱의 기본 동작과 유사해야 한다.
* [https://www.youtube.com/watch?v=tLgdOuyLL-w&feature=youtu.be](https://www.youtube.com/watch?v=tLgdOuyLL-w&feature=youtu.be)

### Save/Load
* down 버튼을 누르면 json 파일로 입력 옵션이 저장된다.
* load 버튼을 누르면 json 파일을 읽어와 화면에 표시한다.
* json 파일의 구조 (URL + options? or json 구조체?) 일단 json 구조체로 구현
* page URL option 을 통해 옵션을 전달하면 load 했을때와 동일하게 동작해야 한다.
* player=1 옵션이 url 로 추가되면 입력 창과 배경은 사라지고 글씨만 옵션에 따라 이동해야 한다.

### Action
* 왼쪽, 오른쪽, 위로, 아래로 움직이는 방향을 선택할수 있다.
* 기본적으로 중간에 멈추었다가 다시 움직이는 형태로 동작한다.
* 속도 옵션에 따라 글자가 나타났다가 사라지는 시간이 달라진다.
* 크기 옵션에 따라 글자의 크기가 달라진다.

### Safety
* 속도 옵션에 따라 중간에 멈추는 시간도 달라져야 한다.
* 크기 옵션에 따라 글자가 중간에 멈추고 있는 위치도 달라져야 한다.
* 화면 사이즈에 따라 글자가 중간에 멈추고 있는 위치도 달라져야 한다.