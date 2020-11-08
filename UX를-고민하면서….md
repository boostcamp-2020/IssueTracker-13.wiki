

 사용자가 앱을 쓸때, 어떤 부분을 개선할 수 있을까?
 라는 고민을 많이 했습니다
 
## 여러개의 textfield를 이용할때

다음과 같이 textfield가 여러개 있을떄

![](https://i.imgur.com/PCSs025.png)

첫번째 textfield인 *제목*을 다 입력하고 나서, 그 다음 text field로 넘어갈때,

굳이 화면 상단에 있는 textfield를 누르지 않고서도 키보드 바로 위에서 이동을 할수 있게 했습니다.
(덤으로 키보드를 숨기는 버튼도 넣었습니다.)

![](https://i.imgur.com/SDg23oy.png)


![](https://i.imgur.com/JT7fB7z.gif)

 
 ## validate 여부를 사용자에게 알려주기
 
 
 hex string으로 선택할수 있는 색상이 형식에 맞지 않을때는 어떻게 해야할까요?
 
 사용자에게 alert 창을 띄워 줘야할까요?

 아니면 textfield아래에 label을 이용해서 알려줘야할까요?
 
 실제 github 웹사이트에서는 어떻게 처리하는지 알아봤습니다
 
 ![](https://i.imgur.com/qRf8Ppu.png)
![](https://i.imgur.com/BKjYWxE.png)

 아예 버튼이 눌리지를 않게 disable 상태로 만들어버립니다.
 
 그래서 저는 github의 아이디어를 적용해보았습니다.
 
 
 ![](https://i.imgur.com/Rjn2zy3.gif)
