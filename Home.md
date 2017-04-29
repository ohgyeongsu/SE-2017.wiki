# Project#1 2014038059 오경수
1. **Memory**

![](http://postfiles16.naver.net/MjAxNzA0MjlfMTc0/MDAxNDkzNDc0MTMxMjQ4.zN3My1QZNjj9KHQR2DJ-sDj1jObV5euIkjdnNrS0vyYg.WfEaJUGaO-ZOLB2MIwaZV6B3VAl-DDUD-DlgWsK5Tpkg.PNG.dhrudtn7187/noname01.png?type=w3)
* Memory페이지인데 노트의 저장된 내용을 불러오는 페이지 입니다. 저장된 순서대로 위에서 왼쪽부터 오른쪽으로 나열되어 있으며 각각의 노트에 화면이 무한정 커지지않기 위해서 노트 크기를 지정하고 스크롤바로 볼 수 있게 했습니다. 다른기능으로는 NEW버튼은 클릭시 Write페이지로 이동하도록 구현이 되어있습니다.

* 기획서에서 구현하고자 했어던 여러 기능들 중 당장 구현할수 있을 것 같은 노트 삭제와 불러와서 수정하는 기능을 위해서 DELETE,MODIFY 버튼을 추가했으나 아쉽게도 구현하지 못했기 때문에 언제가 구현해보고 싶다.

* 백엔드를 Node.js의 Express를 실행하면서 sqlite3를 이용해 만들어놓은 DB파일에 테이블에 저장되어있는 노트의 내용을 api/list라는 주소에 담아서 가져오면 Polymer 라이브러리에서 가져온 기능을 통해서 실제로 보여주는것으로 구현되어 있습니다.

2. **Other**

![](http://postfiles8.naver.net/MjAxNzA0MjlfNjkg/MDAxNDkzNDc0MTMxNjAy.Q1vuviMOdpR_URKc-coNqsGf9M9u6c96CKvh34vQEUMg.OZwgqQ0bFSKeCIx7anylmiZA8nA7GHwm1_XhKsuvJzkg.PNG.dhrudtn7187/noname02.png?type=w3)
* 두 종류의 노래를 재생가능하면서 다른 페이지에서도 작동되어 노래를 들으면서 다른 작업을 할 수 있습니다. 아래 그림은 여러 그림을 슬라이드로 표시하고 있습니다. 그림에 마우스를 올려놓으면 다음 화면으로 넘길 수 있는 화살표가 생성되어 두 번 클릭시 다음 화면으로 넘어갑니다.

3. **Write**

![](http://postfiles14.naver.net/MjAxNzA0MjlfMjQ2/MDAxNDkzNDc0MTMxNzkz.95qfwzvniOQJ_9hlphsINv3jJ3oeh1zFSU5y94DJiWMg.T2wcirHGHwfF9pK4mG5VwdjoZLvf7Dc79kUvaXQWgXcg.PNG.dhrudtn7187/noname03.png?type=w3)
* 노트 앱에서 가장 중요한 노트쓰기를 하는 Write페이지입니다. 기본적으로 작성하려고 Write페이지를 호출한 시간이 표시되어 있으며 아래 SAVE버튼을 통해서 노트의 내용을 저장할 수 있습니다. 옆에는 구글맵을 추가해서 지도를 볼 수 있는 소소한 묘미를 즐길수 있으며 노트창의 상단 오른쪽에서 페이지를 공유하는 공유버튼을 통해서 여러 사이트에 이 사이트를 공유할 수 있습니다. SAVE버튼 옆에 조그만한 파레트버튼이 있는데 이 버튼은 RGB형태로 되어있는 색깔들을 확인할 수 있습니다.

* Polymer 라이브러리에서 import해서 쓰는 기능을 구현했는데 라이브러리 설명에는 글씨 크기 조절 및 밑줄 추가 등등의 기능들이 구현되어야 하나 막상 구현을 해보니 쓰기 기능만 구현되어서 무슨문제인지 알 수 없었습니다. 이 구현이 안되는 것에는 좀 억울한 감이 있습니다.

* 노트내용을 SAVE버튼을 눌러 저장하는데 저장이되는 순서는 SAVE버튼이 눌리면 버튼이 눌렸을 때 실행하는 이벤트를 설정해놓았는데 노트를 쓴 내용이 api주소를 타고 벡엔드서버로가서 그 안에있는 DB에 테이블을이 생성되어서 테이블에 맞는 곳에 내용을 저장하고 그 와 동시에 Memory페이지로 이동해서 내가 저장한 노트내용을 볼 수 있습니다.


4. **etc**

![](http://postfiles7.naver.net/MjAxNzA0MjlfMjUy/MDAxNDkzNDc0MTMxOTUy.uBrKPeZYE3zYHjVmm4llvJBmYlHon5zdLIecb1bjsBsg.L4URP691LvNvJDANXFU4UseCelfm5KH1jEhGrO4z9hwg.PNG.dhrudtn7187/noname04.png?type=w3)
* 포켓몬 도감을 추가했는데 사진 외에도 다른 종류의 포켓몬 도감을 추가해서 2가지 바가 생성되어 있습니다. 언더바를 생성해서 찾을 수 있으며 아니면 이름 검색을 통해서 원하는 포켓몬을 찾을 수 있습니다.

![](http://postfiles16.naver.net/MjAxNzA0MjlfMTY1/MDAxNDkzNDc0MTMyMTc2.P4boJ2dSdPYQFc604sXMSqRaoKuNX9LIrbZTFugjIdEg.zLVXrEPZLqgGrmGiiJjJ6nxTjKFtmH5seKdaTYEiUFog.PNG.dhrudtn7187/noname05.png?type=w3)
* 실시간으로 현재시간을 시,분,초로 나타내주는 시계와 걸린시간을 측정하거나 타임어택을 할 때 사용하는 스톱워치도 2종류를 구현했습니다. start버튼을 누르면 시작하고 reset버튼을 누르면 초기화가 됩니다.

![](http://postfiles16.naver.net/MjAxNzA0MjlfMzgg/MDAxNDkzNDc0MTMyNDY5.nH9szWvE2qd99o1jATafP9m14YX8oV7tM6Jk8GyZvlQg.Bu-8EMYxIrM6D0MrI_TtvdkhUvQrWsDkZyLxH2_gjl4g.PNG.dhrudtn7187/noname06.png?type=w3)
* 포켓몬 도감과 비슷한 것으로 나라 이름검색 기능입니다. 검색한 결과로 나온 나라의 국기를 추가로 보여줍니다.

![](http://postfiles7.naver.net/MjAxNzA0MjlfMjIx/MDAxNDkzNDc0MTMyNjkx.OSp45Gr1uZrzOLwzBLerPo16e2LmP5SCwZMn6w8fnaEg.cepB9Y_B-eRH9kwh5hA9fCnprSeeJyN8XsN6Sz2yoJ8g.PNG.dhrudtn7187/noname07.png?type=w3)
* 보시는데로 캘린더입니다. 연도를 더블클릭하면 다른 연도를 볼 수 있으며 마찬가지로 월이나 일도 움직여서 볼 수 있습니다. 또한 업로드 버튼을 통해서 파일을 업로드 할 수 있는 상태를 만들었으나 파일이 실제로는 업로드되는 기능을 구현하지 못해서 그림의 떡의 기능이라고 할 수 있습니다.

* 전체적으로 수정한 것들은 각각의 html의 폰트의 크기와 색깔을 바꿨습니다.

**참고한 링크** : https://github.com/ohgyeongsu/SE-2017.git, https://www.webcomponents.org/