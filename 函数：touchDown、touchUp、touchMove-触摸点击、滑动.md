### 函数名称：触摸按下、抬起、移动

### 函数功能：通过按下、抬起、移动动作发送触摸事件。
### 函数方法

### touchDown(index, x,y);
### touchMove(index,x,y);
### touchUp(index,x,y);

返回值：无

|参数|选/必填|类型|说明|
|:----:|:----:|:----:|:----|
|index|选填|number|手指序号（可省略）|
|x|必填|number|屏幕横坐标|
|y|必填|number|屏幕纵坐标|

**脚本实例：**

快速划动
```
--在坐标 (150, 550)按下
touchDown(150, 550);	
mSleep(30);
--移动到坐标 (150, 600)，注意一次滑动的坐标间隔不要太大，不宜超过 50 像素
touchMove(150, 600);	
mSleep(30);
--在坐标 (150, 600) 抬起
touchUp(150, 600);	
```

连续划动
```
--在坐标 (150, 550) 按下
touchDown(150, 550);
--使用 for 循环从起始点连续横向移动到终止点
for i = 0, 200, 10 do	
	touchMove(150 + i, 550); 
	--延迟
	mSleep(10);	    
end
--在坐标 (350, 550) 抬起
touchUp(150 + 200, 550);	
```
精准滑动
方法一：
```
--精准滑动的原理就是通过向滑动方向的垂直线方向移动 1 像素来终止滑动惯性
--简单的垂直精准滑动
touchDown(200,1000)
for i = 0, 500, 50 do
	touchMove(200, 1000-i)
	mSleep(10)
end
--只要横向滑动 1 像素就可以精准滑动
--横向滑动 1 像素
touchMove(201, 500) 
mSleep(10)
```
方法二：
```
--使用 v1.2.7 版本 TSLib 新增的 touch() 函数进行滑动
require("TSLib")
touch():Step(50):on(200,1000):move(200,500):off()
--减少步长也可以进行精准滑动
```

多点触控
```
touchDown(1, 200, 400);	            --手指 1 在坐标 (200, 400) 按下
touchDown(2, 300, 500);	            --手指 2 在坐标 (300, 500) 按下
mSleep(50);
for i = 1, 100, 1 do	            --使用 for 循环使两只手指同时分离
	touchMove(1, 200 - i, 400 - i); 
	touchMove(2, 300 + i, 500 + i);
	mSleep(10);
end
touchUp(1, 200 - 100, 400 - 100);	--抬起手指 1
touchUp(2, 300 + 100, 500 + 100);   --抬起手指 2
```
封装一个点击函数
```
function click(x, y)
    touchDown(x, y)
    mSleep(30)
	touchMove(x, y) -- 安卓部分机型单点不生效的情况下可以加上此句
    touchUp(x, y)
end

click(100, 200) --点击坐标 100,200 位置
```

方形渐开线
```
init(1)
mSleep(1000)

local x = 1010 --起始坐标 x
local y = 698  --起始坐标 y
local v = 30   --两点间距离
touchDown(x, y)
mSleep(100)
for var = 1,20 do
	j = 0
	k = v
	for _i = 1,2 do
		for i = 1,10 do
			x = x + j
			y = y + k
			touchMove(x, y)
			mSleep(20)
		end
		j = v
		k = 0
	end
	v = v * (-1.05)
end
touchUp(x, y)
```
圆形渐开线
```
init(1)
mSleep(1000)

local x0 = 1010 --起始坐标 x
local y0 = 698  --起始坐标 y
local rr = 20 --设置递增半径 
local l = 10 --设置点间距 
local p = 0 --初始化角度  
local r = 30 --设置首圈半径
local rn = 10 --设置圈数
touchDown(x0, y0)
mSleep(100)
for var = 1,rn do
	while p < math.pi * 2 do
		x = x0 + r * math.cos(p) 
		y = y0 - r * math.sin(p) 
		touchMove(x, y)
		mSleep(10)
		p = p + l/r
	end
	p = 0
	r = r + rr 
end
touchUp(x0, y0)
```

**安卓点击滑动失效处理方法**
在部分安卓应用程序中的 HTML5 页面中，出现脚本能够点击，但点击没有后续反应的问题。此问题目前可以通过以下写法来解决：
os.execute(&#34;input mouse tap x y&#34;)，其中 x y 为坐标值 
os.execute(&#34;input mouse swipe x1 y1 x2 y2&#34;)--滑动，x1，y1为滑动初始坐标，x2，y2为滑动结束坐标 
如果以上命令还是不生效可以用下面的 API 方法代替 mouse 进行尝试：
      
      keyboard  
      joystick  
      touchnavigation  
      touchpad  
      trackball  
      stylus  
      dpad  
      touchscreen  
      gamepad  
示例代码： 
```
os.execute("input keyboard tap 100 100")
```
如果仍无法滑动可以使用 [touchInputDown、touchInputMove、touchInputUp](http://www.touchsprite.com/helpdoc#/doc?id=2232 "touchInputDown、touchInputMove、touchInputUp")  函数。

**注意事项：**
- 需要注意的是在使用 `touchDown`、`touchMove`、`touchUp` 函数时，中间一定要插入一定的延时，建议大于 20 毫秒，否则可能会出现点击无效等异常情况。
- 使用滑动函数时，新手常犯的错误就是两点之间滑动距离过大，请注意`touchDown`、`touchMove` 的坐标间隔不宜超过 50 像素。
- 非多点触控可省略手指 id。
- 新手使用点击、随机点击、直线或角度滑动等相关函数请参考[函数扩展库](http://www.touchsprite.com/helpdoc#/doc?id=476 "函数扩展库")。____