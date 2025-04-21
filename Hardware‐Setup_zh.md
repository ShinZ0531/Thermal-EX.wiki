# 硬件组装

gpio引脚的使用请见`src/Config.h`。注意，文件内涉及到gpio引脚的都是使用的BCM编码而非pin的序号，请自行换算。如果想要修改使用的引脚号，也请从这里进行修改，所有类都是用这一个文档。

## 传感器与执行器

### SG90舵机
作为要驱动头部旋转的舵机，它是为数不多需要单独进行额外组装的硬件。它需要装在单独的一个3D打印套件中。注意，这个套件和SG90卡得有点紧，如果需要更换舵机可能得大力一点，想要用502把它粘在底板上的话要仔细考虑是否会更换舵机。另外，也没有给线留开头，建议在模型中修改。

<div align="center">
<img src="https://github.com/user-attachments/assets/5dd9f2f7-91a5-4088-917c-50f59440d518" width="50%" />
</div>

图中的SG90是装上了一般随舵机附赠的小轴，我们又手动把轴和一个云台的支架（黑色金属件）用铁丝固定在了一起。最后这部分会和头部的托槽相接触，完成安装。具体流程请见下文中3D打印的底盘部分的第3步。

### HCSR04超声波传感器
没有要特殊交代的。随便放。

### LED小灯
因为使用gpio控制，所以可以不加电阻。在我们的测试中，没有一个小灯报废。如果想要控制多个小灯，请使用并联的方式，每路最多一个小灯，否则就亮不起来了。

另外，使用pwm可以实现控制小灯降低亮度和提升亮度的效果。

### USB麦克风，USB音响与USB摄像头
USB设备非常方便，不用再单独考虑声卡，实属居家旅行之必备。

摄像头也建议使用USB摄像头。它与CSI摄像头有点区别，后者似乎没法使用SGtreamer。

## 3D打印部分
<div align="center">
<img src="https://github.com/user-attachments/assets/5c602530-941c-44a4-86c1-12ada8a4fdf7" width="50%" />
</div>

### 底盘部分

1. 底盘只是一个普通的底盘，将固定好的SG90舵机及其底座粘在中间靠后的位置。其他部件可以随意摆放。

<div align="center">
<img src="https://github.com/user-attachments/assets/6aebe171-651b-424c-a584-960026203e99" width="50%" />
</div>

2. 底盘之后是头部的支撑架。注意，本仓库中提供的头部支撑架的尺寸有点小，对齐的是，底盘的内径而非外径，因此没法在底盘顶端架住，建议修改尺寸或者在底盘靠近上沿的部分粘点部件撑住头部支撑架。如果采用粘部件做支撑的方式，请查看上一张图片中的底盘上边缘作为参考。

<div align="center">
<img src="https://github.com/user-attachments/assets/09c3b134-087c-4670-97cb-54835a78278d" width="50%" />
</div>

3. 最后，把组装好的头部加上去。头部的结构是一个罩子加一个带有圆形开洞的托槽。连接SG90的金属件的大小能够大概卡住这个托槽的洞，完成固定，可以随时取下。如果SG90连接不是黑色金属架而是其他零件，请重新设计托槽和SG90连接的部分。

<div align="center">
<img src="https://github.com/user-attachments/assets/1acbdc5d-34fb-4b63-b4a0-650f56732bc3" width="50%" />
</div>

### 正面

1. 头部的托槽有一个小的长方形开头，这是正面，用来插前面的手机支架。

<div align="center">
<img src="https://github.com/user-attachments/assets/ce0635d9-d066-4a96-b45d-b9468a932260" width="50%" />
</div>

2. 手机支架是分开的两个部分，可以用胶粘起来，会更牢固。手机支架背后的长方形突起是用来卡进托槽的开头的。手机支架的大小大概是对应苹果13，有预留背后的摄像机开头、左右的音量键和开关键、底部的充电口。但是尺寸卡的太好以至于有点紧不是很好塞，建议修改模型文件的尺寸，稍微大一点。这个地方除了放手机，还可以放HCSR04超声波传感器和摄像头。

<div align="center">
<img src="https://github.com/user-attachments/assets/9e0f3cc6-4d14-49ed-b85b-b2dd80b4f339" width="50%" />
</div>

3. 这里是盖上了罩子，罩子的外形是根据Thermal-EX设计的，这样看起来就更像Thermal-EX了。这个罩子的内测有小的开槽，正好卡住下面的手机支架，在3D打印完成之后记得把这个小槽清理出来，起码我们这儿的3D打印机是需要这一步的。

<div align="center">
<img src="https://github.com/user-attachments/assets/1a8a4b3c-94ee-4254-b38c-9e41d6eda26c" width="50%" />
</div>

4. 最后是一张正脸照。具体装饰看个人喜好。

<div align="center">
<img src="https://github.com/user-attachments/assets/9588a5ac-2e74-48f8-8664-b734e69b3d7c" width="50%" />
</div>

### 俯视
<div align="center">
<img src="https://github.com/user-attachments/assets/d605ec08-cf79-43de-ba48-60344f44d701" width="50%" />
</div>

### 侧视
<div align="center">
<img src="https://github.com/user-attachments/assets/5c3e4ca3-474a-44d6-853f-42a2aaa220eb" width="50%" />
</div>


