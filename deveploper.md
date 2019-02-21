### 总体介绍
代码总分划分为四个部分：
* 欢迎界面
  欢迎界面包括界面绘制(WelcomePaint()) 与 监听点击事件(Welcome())。

* 图片初始化
  图片初始化(InitImage())完成图片绘制，图片加载。

* 选择关卡
  选择关卡包括界面绘制(ChooseGradePaint())与(ChooseGrade())。其中ChooseGrade()监听点击事件，并根据点击事件返回int类型数值。
  并根据返回值进行如下操作：
  * 返回值为负数，返回上一级。
  * 返回值为正数，进入这个正数关卡。

* 游戏界面
  游戏初始化(GameInit(int grade))与游戏绘制( GamePaint())与游戏监听(Game(int grade))。
  并根据游戏返回值进行操作：
  * 返回值为负数，返回上一级。
  * 返回值为0，重新开始这个游戏。
  * 返回值为正数，进入下一级游戏。

### 配置文件的读取
游戏所有的关卡中的数据都来自于游戏的配置文件[game.ini](https://github.com/smile-yan/LineWay/blob/master/game.ini)。

配置文件中Grade.grade属性表示玩家的分数，而a.b则表示a关卡的第b行，其中的数据中，1表示空白（不进行任何绘制），2表示待绘制，4表示已经绘制的界面，8表示玩家当前的位置。默认情况下a.b = 111111。


