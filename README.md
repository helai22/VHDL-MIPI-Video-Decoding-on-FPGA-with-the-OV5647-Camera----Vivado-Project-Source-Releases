![语言](https://img.shields.io/badge/语言-verilog_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">FPGA纯VHLD实现MIPI视频解码，基于OV5647摄像头，提供4套工程源码和技术支持</span>
===========================

# 1、创作背景
## FPGA实现MIPI视频解码现状

MIPI视频解码分为D-PHY和CSI-2两大部分，其中D-PHY属于物理层，依托硬件，灵活性不高，方案不多；CSI-2属于协议层，依托代码，灵活性很高，方案很多；所以只要实现了D-PHY，MIPI-CSI解码其实就很灵活了；

第一种D-PHY方案是使用FPGA内部资源，目前FPGA内部继承了硬核MIPI D-PHY的可选方案还是很丰富，国产的高云、安路、易灵思等都有，Xilinx则只有UltraScale高端系列FPGA才有，该方案优点是设计简单，缺点是硬件成本较高；

第二种是使用专用的D-PHY芯片，比如MC20901，该方案优点是设计简单，缺点是硬件成本较高；

第三种是使用权电阻网络实现D-PHY功能，该方案是Xilinx官方推荐的一种简单、低速的D-PHY方案，通常用于测试，该方案优点是电路简单，硬件成本低，缺点是性能适中，无法用于高端场景；

本设计使用权电阻网络实现D-PHY功能；

D-PHY过后是协议层的CSI-2 RX解码，目前各大FPGA厂商几乎都有自己的IP核，当然，用户也可以自己用RTL实现CSI-2 RX解码；

本设计直接使用纯VHDL代码实现MIPI CSI-2 RX解码。

## 工程概述
本设计基于Xilinx系列FPGA的开发板采集OV5647摄像头MIPI视频并转换为HDMI输出显示；

其中MIPI CSI-2 RX解码部分采用纯VHDL代码实现，这是本设计的主要亮点之一；

本设计提供完整的、上板验证过的vivado工程源文件，并提供配套的PDF版本的原理图，您可直接进行项目移植；

适用于在校学生、研究生项目开发，或者在职工程师做项目开发，加速您的项目开发进度，缩短您的项目开发进度；

可应用于医疗、军工等行业的数字成像和图像传输领域；

FPGA采集OV5647摄像头的2Lane MIPI视频，引脚经过权电阻方案后接入FPGA的HS BANK的LVDS差分IO；

使用纯verilog代码实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW10颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后DPHY视频送入纯VHDL代码实现MIPI协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入纯verilog代码实现的AXIS转Native视频模块，将AXIS接口视频转换为hs、vs、de的Native视频接口；

然后Native视频送入纯verilog代码实现的Bayer转RGB888模块实现色度像素嵌入功能，输出RGB888视频；

然后RGB888视频送入纯verilog代码实现的伽马校正模块实现视频矫正；

然后矫正视频送入纯verilog代码实现的图像缓存架构实现图像三帧缓存；

然后使用纯verilog实现的Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入纯verilog实现的RGB转HDMI模块实现视频接口转换，将RGB888视频流编码为HDMI差分视频流输出；

最后使用HDMI显示器显示即可；

针对市场主流需求，本设计提供4套vivado工程源码，具体如下：

![](https://i-blog.csdnimg.cn/direct/155e7ec29ec945d0b4cd95aaa1e2f9c5.png)

现对上述4套工程源码做如下解释，方便读者理解：

### 工程源码1
开发板FPGA型号为Xilinx-Artix-7-xc7a35tfgg484-2；

输入视频源为OV5647摄像头，首先MIPI差分信号经开发板权电阻网络 实现MIPI-DPHY功能，分离出LP和HS电路，然后MIPI差分信号进入FPGA LVDS差分BANK；

使用纯verilog代码实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW10颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后DPHY视频送入纯VHDL代码实现MIPI协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入纯verilog代码实现的AXIS转Native视频模块，将AXIS接口视频转换为hs、vs、de的Native视频接口；

然后Native视频送入纯verilog代码实现的Bayer转RGB888模块实现色度像素嵌入功能，输出RGB888视频；

然后RGB888视频送入纯verilog代码实现的伽马校正模块实现视频矫正；

然后矫正视频送入纯verilog代码实现的图像缓存架构实现图像三帧缓存；

然后使用纯verilog实现的Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入纯verilog实现的RGB转HDMI模块实现视频接口转换，将RGB888视频流编码为HDMI差分视频流输出；

输出分辨率为1920x1080@60Hz；

最后使用HDMI显示器显示即可；

本工程适用于Xilinx 7系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码2
开发板FPGA型号为Xilinx-Artix-7-xc7a100tfgg484-2；

输入视频源为OV5647摄像头，首先MIPI差分信号经开发板权电阻网络 实现MIPI-DPHY功能，分离出LP和HS电路，然后MIPI差分信号进入FPGA LVDS差分BANK；

使用纯verilog代码实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW10颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后DPHY视频送入纯VHDL代码实现MIPI协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入纯verilog代码实现的AXIS转Native视频模块，将AXIS接口视频转换为hs、vs、de的Native视频接口；

然后Native视频送入纯verilog代码实现的Bayer转RGB888模块实现色度像素嵌入功能，输出RGB888视频；

然后RGB888视频送入纯verilog代码实现的伽马校正模块实现视频矫正；

然后矫正视频送入纯verilog代码实现的图像缓存架构实现图像三帧缓存；

然后使用纯verilog实现的Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入纯verilog实现的RGB转HDMI模块实现视频接口转换，将RGB888视频流编码为HDMI差分视频流输出；

输出分辨率为1920x1080@60Hz；

最后使用HDMI显示器显示即可；

本工程适用于Xilinx 7系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码3
开发板FPGA型号为Xilinx-Kintex-7-xc7k325tffg900-2；

输入视频源为OV5647摄像头，首先MIPI差分信号经开发板权电阻网络 实现MIPI-DPHY功能，分离出LP和HS电路，然后MIPI差分信号进入FPGA LVDS差分BANK；

使用纯verilog代码实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW10颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后DPHY视频送入纯VHDL代码实现MIPI协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入纯verilog代码实现的AXIS转Native视频模块，将AXIS接口视频转换为hs、vs、de的Native视频接口；

然后Native视频送入纯verilog代码实现的Bayer转RGB888模块实现色度像素嵌入功能，输出RGB888视频；

然后RGB888视频送入纯verilog代码实现的伽马校正模块实现视频矫正；

然后矫正视频送入纯verilog代码实现的图像缓存架构实现图像三帧缓存；

然后使用纯verilog实现的Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入纯verilog实现的RGB转HDMI模块实现视频接口转换，将RGB888视频流编码为HDMI差分视频流输出；

输出分辨率为1920x1080@60Hz；

最后使用HDMI显示器显示即可；

本工程适用于Xilinx 7系列FPGA实现MIPI视频解码转HDMI应用；

### 工程源码4
开发板FPGA型号为Xilinx-Zynq7000-xc7z020clg400-2；

输入视频源为OV5647摄像头，首先MIPI差分信号经开发板权电阻网络 实现MIPI-DPHY功能，分离出LP和HS电路，然后MIPI差分信号进入FPGA LVDS差分BANK；

使用纯verilog代码实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW10颜色格式的、分辨率为1920x1080@30Hz的状态输出；

然后DPHY视频送入纯VHDL代码实现MIPI协议层解码功能，解出有效视频数据和控制数据；

然后解码视频送入纯verilog代码实现的AXIS转Native视频模块，将AXIS接口视频转换为hs、vs、de的Native视频接口；

然后Native视频送入纯verilog代码实现的Bayer转RGB888模块实现色度像素嵌入功能，输出RGB888视频；

然后RGB888视频送入纯verilog代码实现的伽马校正模块实现视频矫正；

然后矫正视频送入纯verilog代码实现的图像缓存架构实现图像三帧缓存；

然后使用纯verilog实现的Native视频时序生成模块控制视频从DDR3中读出，并做输出视频同步；

然后同步视频送入纯verilog实现的RGB转HDMI模块实现视频接口转换，将RGB888视频流编码为HDMI差分视频流输出；

输出分辨率为1920x1080@60Hz；

最后使用HDMI显示器显示即可；

本工程适用于Xilinx 7系列FPGA实现MIPI视频解码转HDMI应用；

## 免责声明
本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、相关方案推荐
## 我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目
其实一直有朋友反馈，说我的博客文章太多了，看得一头雾水，不方便快速定位找到自己想要的项目，所以本博文置顶，列出我目前已有的所有项目，并给出总目录，每个项目的文章链接，当然，本博文实时更新。以下是博客地址：

[点击直接前往](https://blog.csdn.net/qq_41667729/article/details/136248861)

## 我这里已有的 MIPI 编解码方案
我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，还有国产FPGA的MIPI解码方案，基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下：

[点击直接前往](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

# 3、纯VHDL代码解码MIPI方案--性能及其优越性
表现如下：
1：纯VHDL代码实现，学习性和阅读性很强；

2：移植性还可以，只要兼容Xilinx解串源语的FPGA均可移植；

3：算法很强，标准的CSI2接收协议实现解码；

4：实用性很强，采用OV5640摄像头作为输入(主要是便宜)，不同于市面上验证性和实验性的工程，本设计直接面向实用工程，贴近真实项目，做类似项目的兄弟可直接拿去用，一个月工资直接拿到手；

5：支持高达1920X1080分辨率的MIPI视频解码；

6：时序收敛很到位，考虑到MIPI协议的复杂性和时序的高要求，所以没有采用时序收敛不强的verilog，而是VHDL，虽然阅读性可能会低一些，但用户只需要知道用户接口即可，并不需要去看内部的复杂代码；

7：使用方便，虽然是VHDL代码实现，但均已封装为自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

# 4、详细设计方案

## 设计原理框图
设计原理框图如下：

![](https://i-blog.csdnimg.cn/direct/e849abd081f6460e84591fefc9d79989.png)

## OV5647摄像头及其配置
视频输入源为OV5647 MIPI摄像头，FPGA首先使用纯verilog代码是实现的OV5647配置模块对OV5647摄像头做i2c配置，将其配置为MIPI 2 Lane的、RAW10颜色格式的、分辨率为1920x1080@30Hz的状态输出；

OV5647摄像头如下：

![](https://i-blog.csdnimg.cn/direct/f4cbca1b34d14dedb21670e681123ce1.jpeg#pic_center)

OV5647配置模块代码如下：

![](https://i-blog.csdnimg.cn/direct/40eb9657917149938b2cdb56afc530b2.png)

## MIPI-DPHY硬件权电阻方案
使用Xilinx官方推荐的权电阻硬件方案将输入的差分MIPI对恢复HS和PL，原理图部分截图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

注意：权电阻方案只在低速率的MIPI模式下可用，高速率的MIPI请用专用芯片实现，比如MC20001，MC系列这种方案可以支持到2Gbps/Lane速率以上，只要FPGA的IO速率够用；

## MIPI-CSI-2-RX 模块
关于MIPI CSI-2-RX，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

MIPI-CSI-2-RX 模块实现MIPI协议层解析功能，并提取出有效的像素数据以及行场等同步信号，并封装为AXI4-Stream接口协议输出，采用纯VHDL代码实现；

为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用；

当然，如果你想看里面的源码依然可以直接打开观看；

本MIPI CSI-2-RX只能支持1、2、4line的MIPI视频，数据格式支持RAW10；

本工程中的CSI-2-RX自定义IP调用如下：

![](https://i-blog.csdnimg.cn/direct/6d8736bd0be048719928e260f45bd50a.png)

MIPI CSI-2-RX纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/direct/fecd0536ca194149bbb641362819858a.png)

## CSI-2-RX 转 AXIS流模块
CSI-2-RX 转 AXIS流模块实现视频接口转换，转换为AXI4-Strwam视频流输出；

本工程中的CSI-2-RX 转 AXIS流模块自定义IP调用如下：

![](https://i-blog.csdnimg.cn/direct/8129738d5db24d91984d25a44dd03314.png)

CSI-2-RX 转 AXIS流模块纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/direct/fecd0536ca194149bbb641362819858a.png)

## AXIS转Native模块
纯verilogAXIS转Native模块实现视频接口转换，输出行同步、场同步、视频有效信号等的Native视频时序，也就是VGA时序，方便喜欢VGA时序处理的工程师使用。

![](https://i-blog.csdnimg.cn/direct/beff4f3da71a4503ad070eb763cf88ae.png)

## Bayer转RGB888模块
Bayer转RGB888模块实现颜色空间转换，将RAW10图像转换为RGB888图像，采用双线性插值算法；

代码如下：

![](https://i-blog.csdnimg.cn/direct/5c4c3b1f9ab64928bf565bf3c554b960.png)

## 图像缓存
图像缓存方案采用纯verilog实现，缓存介质为DDR3/4；

图像缓存架构实现的功能是将输入视频缓存到板载DDR中再读出送后续模块，目的是实现视频同步输出，实现输入视频到输出视频的跨时钟域问题，更好的呈现显示效果；

由于调用了Xilinx官方的MIG作为DDR控制器，所以FDMA图像缓存架构就是实现用户数据到MIG的桥接作用；

架构如下：

![](https://i-blog.csdnimg.cn/direct/adb009dd04f14fdcaf8b5e60f1c6a055.png)

图像缓存架构代码如下：

![](https://i-blog.csdnimg.cn/direct/50083cdbd26e423cb5e0d72547401967.png)

图像缓存架构由FDMA控制器+FDMA组成；

FDMA实际上就是一个AXI4-FULL总线主设备，与MIG对接，MIG配置为AXI4-FULL接口；

FDMA控制器实际上就是一个视频读写逻辑，以写视频为例，假设一帧图像的大小为M×N，其中M代表图像宽度，N代表图像高度；

FDMA控制器每次写入一行视频数据，即每次向DDR中写入M个像素，写N次即可完成1帧图像的缓存，读视频与之一样；

同时调用两个FIFO实现输入输出视频的跨时钟域处理，使得用户可以AXI4内部代码，以简单地像使用FIFO那样操作AXI总线，从而达到读写DDR的目的，进而实现视频缓存；

本设计图像缓存方式为3帧缓存；

图像缓存使用Xilinx vivado的Block Design设计，如下图：

![](https://i-blog.csdnimg.cn/direct/b0f09a0aa968431e8fb4e6a2323c9870.png)

## HDMI视频输出架构
缓存图像从DDR3读出后经过Native时序生成模块输出标准的VGA时序视频，然后经过纯verilog显示的RGB转HDMI模块输出HDMI差分视频；最后送显示器显示即可；

代码例化如下：

![](https://i-blog.csdnimg.cn/direct/3d7ff714450c460a8c476f914170449b.png)

## 工程源码架构
提供4套工程源码，以工程1为例，vivado Block Design设计架构如下：

![](https://i-blog.csdnimg.cn/direct/02af5c883a4f4ef2be5c655c04c5d5e5.png)

提供4套工程源码，以工程1为例，综合后的工程代码架构如下：

![](https://i-blog.csdnimg.cn/direct/d6e1146afd744711b3c0c342642de58e.png)

# 5、vivado工程1介绍-Artix7-35T版本
开发板FPGA型号：Xilinx–Artix7–xc7a35tfgg484-2；

开发环境：Vivado2019.1；

视频输入：OV5647摄像头--MIPI--2 Line--RAW10-1920x1080@30Hz；

视频输出：HDMI-RTL逻辑编码，分辨率为1920x1080@60Hz；

MIPI-DPHY方案：权电阻网络；

MIPI-CSI2-RX方案：纯VHDL代码实现；

图像缓存方案：纯verilog实现，图像3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：让读者掌握Xilinx系列FPGA纯VHDL代解码 MIPI 视频解码的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/328e53ba9da540ffb9bdc5a6b0f05569.png)

# 6、vivado工程2介绍-Artix7-100T版本
开发板FPGA型号：Xilinx–Artix7–xc7a100tfgg484-2；

开发环境：Vivado2019.1；

视频输入：OV5647摄像头--MIPI--2 Line--RAW10-1920x1080@30Hz；

视频输出：HDMI-RTL逻辑编码，分辨率为1920x1080@60Hz；

MIPI-DPHY方案：权电阻网络；

MIPI-CSI2-RX方案：纯VHDL代码实现；

图像缓存方案：纯verilog实现，图像3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：让读者掌握Xilinx系列FPGA纯VHDL代解码 MIPI 视频解码的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/4b6b98938aea4be1912da737051eeb12.png)

# 7、vivado工程3介绍-Kintex7-325T版本
开发板FPGA型号：Xilinx–Kintex7–xc7k325tffg900-2；

开发环境：Vivado2019.1；

视频输入：OV5647摄像头--MIPI--2 Line--RAW10-1920x1080@30Hz；

视频输出：HDMI-RTL逻辑编码，分辨率为1920x1080@60Hz；

MIPI-DPHY方案：权电阻网络；

MIPI-CSI2-RX方案：纯VHDL代码实现；

图像缓存方案：纯verilog实现，图像3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：让读者掌握Xilinx系列FPGA纯VHDL代解码 MIPI 视频解码的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/2dfd7788e4b34aca9039bd6c28bff929.png)

# 8、vivado工程4介绍-Zynq7020版本
开发板FPGA型号：Xilinx-Zynq7000-xc7z020clg400-2；

开发环境：Vivado2019.1；

视频输入：OV5647摄像头--MIPI--2 Line--RAW10-1920x1080@30Hz；

视频输出：HDMI-RTL逻辑编码，分辨率为1920x1080@60Hz；

MIPI-DPHY方案：权电阻网络；

MIPI-CSI2-RX方案：纯VHDL代码实现；

图像缓存方案：纯verilog实现，图像3帧缓存；

工程源码架构请参考前面第3章节中的《工程源码架构》小节；

工程作用：让读者掌握Xilinx系列FPGA纯VHDL代解码 MIPI 视频解码的设计能力，以便能够移植和设计自己的项目；

工程的资源消耗和功耗如下：

![](https://i-blog.csdnimg.cn/direct/6f374520c24f4f61b64107287192c0b4.png)

# 9、工程移植说明
## vivado版本不一致处理
1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件-->另存为；但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3：如果你的vivado版本高于本工程vivado版本，解决如下：

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

打开工程后会发现IP都被锁住了，如下：

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理
如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

## 其他注意事项
1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 10、上板调试验证
## 准备工作
需要准备的器材如下：

FPGA开发板，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

MIPI-OV5647摄像头，可以自己准备，也可以购买本博主使用的同款开发板，省事儿；

HDMI显示器；

MIPI-OV5640摄像头与开发板连接如下：

![](https://i-blog.csdnimg.cn/direct/2aec6028c0034f359089b5031353794a.jpeg)

然后上电并下载bit测试；

## 上板调试-视频演示
视频如下：

[点击前往观看](https://live.csdn.net/v/embed/529084)

# 8、工程代码获取
代码太大，无法邮箱发送，以百度网盘链接方式发送；

网盘资料如下：

![](https://i-blog.csdnimg.cn/direct/5416e633520140499b6bdbe94313df1f.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=718592159160)

# 相关链接
本博主所有FPGA工程源码总目录-方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

本博主阿里巴巴旗下淘宝主页：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

<span id="en">Pure-VHDL MIPI Video Decoding on FPGA with the OV5647 Camera -- Four Project Source Releases and Technical Support</span>
===========================

# 1. Background
## Current State of MIPI Video Decoding on FPGAs

MIPI video decoding consists of two parts: D-PHY and CSI-2. D-PHY is the physical layer, which depends on hardware and therefore offers limited flexibility and few implementation options; CSI-2 is the protocol layer, implemented in logic, which offers high flexibility and many possible architectures. Once the D-PHY is in place, MIPI CSI-2 decoding becomes highly flexible;

The first D-PHY option uses resources inside the FPGA. There is now a wide choice of FPGAs integrating a hardened MIPI D-PHY, including domestic devices from Gowin, Anlogic and Efinix; at Xilinx, only the high-end UltraScale families offer it. This option is simple to design but has a higher hardware cost;

The second option uses a dedicated D-PHY device such as the MC20901. It is likewise simple to design but carries a higher hardware cost;

The third option implements the D-PHY with a passive resistor network. Recommended by Xilinx as a simple, low-speed D-PHY solution, it is typically used for test and evaluation. Its advantages are a simple circuit and low hardware cost; its limitations are moderate performance and unsuitability for high-end applications;

This design uses the resistor network to implement the D-PHY function;

Beyond the D-PHY comes CSI-2 RX decoding at the protocol layer. Nearly every major FPGA vendor now offers its own IP core, although users may of course implement a CSI-2 RX decoder in RTL themselves;

This design implements MIPI CSI-2 RX decoding entirely in pure VHDL.

## Project Overview
This design captures MIPI video from an OV5647 camera on Xilinx FPGA development boards and converts it to HDMI output for display;

The MIPI CSI-2 RX decoding section is implemented entirely in pure VHDL, which is one of the main highlights of this design;

Complete, board-validated Vivado project sources are provided together with the schematics in PDF format, so the design can be ported directly;

It is intended for undergraduate and postgraduate project work as well as for practicing engineers, accelerating development and shortening time-to-market;

Target applications include digital imaging and image transmission in the medical and defense industries;

The FPGA captures 2-lane MIPI video from the OV5647; the pins pass through the resistor network and connect to LVDS differential I/Os in a high-speed (HS) bank of the FPGA;

A pure-Verilog OV5647 configuration module performs I2C configuration of the camera, setting it to MIPI 2-lane, RAW10 color format, 1920x1080@30Hz output;

The D-PHY video then enters the pure-VHDL MIPI protocol-layer decoder, which extracts valid video data and control data;

The decoded video then enters a pure-Verilog AXIS-to-Native video module, which converts the AXI4-Stream (AXIS) interface to a native video interface with hsync, vsync and data-enable (hs, vs, de);

The native video then enters a pure-Verilog Bayer-to-RGB888 module, which performs chroma pixel reconstruction (Bayer demosaic) and outputs RGB888 video;

The RGB888 video then enters a pure-Verilog gamma correction module for video correction;

The corrected video then enters a pure-Verilog frame buffer architecture implementing triple-frame buffering;

A pure-Verilog native video timing generation module then controls readout of the video from DDR3 and performs output video synchronization;

The synchronized video then enters a pure-Verilog RGB-to-HDMI module for video interface conversion, encoding the RGB888 video stream into an HDMI differential (TMDS) video stream;

Finally, an HDMI monitor is used for display;

To address mainstream market requirements, this design provides four Vivado project source releases, as follows:

![Overview of the four project source releases](./figures/fig01_project_list_EN.png)

The four project source releases listed above are explained below for clarity:

### Project 1
The FPGA on the development board is a Xilinx-Artix-7-xc7a35tfgg484-2;

The input video source is an OV5647 camera. The MIPI differential signals first pass through the resistor network on the board to implement the MIPI D-PHY function, separating the LP and HS circuits; the MIPI differential signals then enter an LVDS differential bank of the FPGA;

A pure-Verilog OV5647 configuration module performs I2C configuration of the camera, setting it to MIPI 2-lane, RAW10 color format, 1920x1080@30Hz output;

The D-PHY video then enters the pure-VHDL MIPI protocol-layer decoder, which extracts valid video data and control data;

The decoded video then enters a pure-Verilog AXIS-to-Native video module, which converts the AXI4-Stream (AXIS) interface to a native video interface with hsync, vsync and data-enable (hs, vs, de);

The native video then enters a pure-Verilog Bayer-to-RGB888 module, which performs chroma pixel reconstruction (Bayer demosaic) and outputs RGB888 video;

The RGB888 video then enters a pure-Verilog gamma correction module for video correction;

The corrected video then enters a pure-Verilog frame buffer architecture implementing triple-frame buffering;

A pure-Verilog native video timing generation module then controls readout of the video from DDR3 and performs output video synchronization;

The synchronized video then enters a pure-Verilog RGB-to-HDMI module for video interface conversion, encoding the RGB888 video stream into an HDMI differential (TMDS) video stream;

Output resolution: 1920x1080@60Hz;

Finally, an HDMI monitor is used for display;

This project targets MIPI video decoding to HDMI conversion on Xilinx 7-series FPGAs;

### Project 2
The FPGA on the development board is a Xilinx-Artix-7-xc7a100tfgg484-2;

The input video source is an OV5647 camera. The MIPI differential signals first pass through the resistor network on the board to implement the MIPI D-PHY function, separating the LP and HS circuits; the MIPI differential signals then enter an LVDS differential bank of the FPGA;

A pure-Verilog OV5647 configuration module performs I2C configuration of the camera, setting it to MIPI 2-lane, RAW10 color format, 1920x1080@30Hz output;

The D-PHY video then enters the pure-VHDL MIPI protocol-layer decoder, which extracts valid video data and control data;

The decoded video then enters a pure-Verilog AXIS-to-Native video module, which converts the AXI4-Stream (AXIS) interface to a native video interface with hsync, vsync and data-enable (hs, vs, de);

The native video then enters a pure-Verilog Bayer-to-RGB888 module, which performs chroma pixel reconstruction (Bayer demosaic) and outputs RGB888 video;

The RGB888 video then enters a pure-Verilog gamma correction module for video correction;

The corrected video then enters a pure-Verilog frame buffer architecture implementing triple-frame buffering;

A pure-Verilog native video timing generation module then controls readout of the video from DDR3 and performs output video synchronization;

The synchronized video then enters a pure-Verilog RGB-to-HDMI module for video interface conversion, encoding the RGB888 video stream into an HDMI differential (TMDS) video stream;

Output resolution: 1920x1080@60Hz;

Finally, an HDMI monitor is used for display;

This project targets MIPI video decoding to HDMI conversion on Xilinx 7-series FPGAs;

### Project 3
The FPGA on the development board is a Xilinx-Kintex-7-xc7k325tffg900-2;

The input video source is an OV5647 camera. The MIPI differential signals first pass through the resistor network on the board to implement the MIPI D-PHY function, separating the LP and HS circuits; the MIPI differential signals then enter an LVDS differential bank of the FPGA;

A pure-Verilog OV5647 configuration module performs I2C configuration of the camera, setting it to MIPI 2-lane, RAW10 color format, 1920x1080@30Hz output;

The D-PHY video then enters the pure-VHDL MIPI protocol-layer decoder, which extracts valid video data and control data;

The decoded video then enters a pure-Verilog AXIS-to-Native video module, which converts the AXI4-Stream (AXIS) interface to a native video interface with hsync, vsync and data-enable (hs, vs, de);

The native video then enters a pure-Verilog Bayer-to-RGB888 module, which performs chroma pixel reconstruction (Bayer demosaic) and outputs RGB888 video;

The RGB888 video then enters a pure-Verilog gamma correction module for video correction;

The corrected video then enters a pure-Verilog frame buffer architecture implementing triple-frame buffering;

A pure-Verilog native video timing generation module then controls readout of the video from DDR3 and performs output video synchronization;

The synchronized video then enters a pure-Verilog RGB-to-HDMI module for video interface conversion, encoding the RGB888 video stream into an HDMI differential (TMDS) video stream;

Output resolution: 1920x1080@60Hz;

Finally, an HDMI monitor is used for display;

This project targets MIPI video decoding to HDMI conversion on Xilinx 7-series FPGAs;

### Project 4
The FPGA on the development board is a Xilinx-Zynq7000-xc7z020clg400-2;

The input video source is an OV5647 camera. The MIPI differential signals first pass through the resistor network on the board to implement the MIPI D-PHY function, separating the LP and HS circuits; the MIPI differential signals then enter an LVDS differential bank of the FPGA;

A pure-Verilog OV5647 configuration module performs I2C configuration of the camera, setting it to MIPI 2-lane, RAW10 color format, 1920x1080@30Hz output;

The D-PHY video then enters the pure-VHDL MIPI protocol-layer decoder, which extracts valid video data and control data;

The decoded video then enters a pure-Verilog AXIS-to-Native video module, which converts the AXI4-Stream (AXIS) interface to a native video interface with hsync, vsync and data-enable (hs, vs, de);

The native video then enters a pure-Verilog Bayer-to-RGB888 module, which performs chroma pixel reconstruction (Bayer demosaic) and outputs RGB888 video;

The RGB888 video then enters a pure-Verilog gamma correction module for video correction;

The corrected video then enters a pure-Verilog frame buffer architecture implementing triple-frame buffering;

A pure-Verilog native video timing generation module then controls readout of the video from DDR3 and performs output video synchronization;

The synchronized video then enters a pure-Verilog RGB-to-HDMI module for video interface conversion, encoding the RGB888 video stream into an HDMI differential (TMDS) video stream;

Output resolution: 1920x1080@60Hz;

Finally, an HDMI monitor is used for display;

This project targets MIPI video decoding to HDMI conversion on Xilinx 7-series FPGAs;

## Disclaimer
This project and its source code consist partly of my own work and partly of material obtained from public sources (including CSDN, the Xilinx and Altera websites, and other open/free channels). If any original author considers this inappropriate, please contact me privately so that I can correct it;

Some module sources are reproduced from the above sources and remain the property of their original authors; please contact me for removal in the event of infringement;

Accordingly, this project and its source code are provided for the personal study and research of readers only. Any legal issues arising from commercial use by readers are the sole responsibility of the user and are unrelated to this blog or its author. Please use with care.

# 2. Related Solutions
## Master Index of All My FPGA Project Sources ---- Find the Project You Want Quickly
Readers have often told me that my blog has so many posts that it is hard to locate a specific project quickly. This post is therefore pinned as a master index listing all projects I currently offer, with a link to each article; it is updated continuously. Blog address:

[Go to the post](https://blog.csdn.net/qq_41667729/article/details/136248861)

## MIPI Encode/Decode Solutions Available Here
I offer a broad set of FPGA-based MIPI encode/decode solutions, mainly MIPI decoding: pure-VHDL MIPI decoding as well as decoding using official Xilinx IPs; 2-lane and 4-lane MIPI decoding; resolutions from 4K down to 720P; MIPI decoding on Xilinx, Altera and Lattice FPGAs, plus solutions on domestic FPGAs. I have created a dedicated column for MIPI encoding/decoding and collected all related posts there. Readers with project requirements or an interest in FPGA-based MIPI encoding/decoding are welcome to visit the column:

[Go to the column](https://blog.csdn.net/qq_41667729/category_12243354.html?spm=1001.2014.3001.5482)

# 3. Pure-VHDL MIPI Decoding Solution -- Performance and Advantages
The advantages are as follows:
1: Implemented entirely in pure VHDL, which makes the code highly instructive and readable;

2: Reasonably portable -- it can be ported to any FPGA that supports the Xilinx deserialization primitives;

3: A robust algorithm implements decoding according to the standard CSI-2 receiver protocol;

4: Highly practical -- the OV5640 camera (chosen mainly for its low cost) is used as the input. Unlike proof-of-concept or experimental projects on the market, this design targets real engineering applications and closely matches actual projects; engineers working on similar projects can use it directly, saving weeks of development effort;

5: Supports MIPI video decoding at resolutions up to 1920x1080;

6: Timing closure is well under control. Given the complexity of the MIPI protocol and its demanding timing requirements, VHDL was chosen rather than Verilog, which is weaker in timing closure; readability may be slightly lower, but users only need to understand the user interface and do not need to inspect the complex internal code;

7: Easy to use -- although implemented in VHDL, all modules are packaged as custom IP cores; users need not deal with the complex internal logic, and simply instantiate the IP and configure it through the GUI; the source code is of course still available for inspection;

# 4. Detailed Design

## Design Block Diagram
The design block diagram is shown below:

![Pure-VHDL MIPI decoding design block diagram](./figures/fig02_block_diagram_EN.png)

## OV5647 Camera and Its Configuration
The video input source is an OV5647 MIPI camera. The FPGA first uses a pure-Verilog OV5647 configuration module to perform I2C configuration of the camera, setting it to MIPI 2-lane, RAW10 color format, 1920x1080@30Hz output;

The OV5647 camera is shown below:

![OV5647 ultra-HD camera module](./figures/fig03_ov5647_camera_EN.png)

The OV5647 configuration module code is shown below:

![OV5647 configuration module Verilog code](https://i-blog.csdnimg.cn/direct/40eb9657917149938b2cdb56afc530b2.png)

## MIPI D-PHY Hardware Resistor-Network Solution
The Xilinx-recommended resistor-network hardware solution recovers the HS and LP (low-power) signals from the incoming differential MIPI pairs; a schematic excerpt is shown below:

![Schematic excerpt of the resistor-network D-PHY solution](https://i-blog.csdnimg.cn/blog_migrate/b76087882312338c5c3d90dc7dde8ba7.png)

Note: the resistor-network solution is usable only in low-speed MIPI modes. For high-speed MIPI, use a dedicated device such as the MC20001; the MC series supports lane rates above 2 Gbps/lane, provided the FPGA I/Os can handle the rate;

## MIPI CSI-2 RX Module
There are countless online articles explaining the principles and concepts of MIPI CSI-2 RX, so they are not repeated here; the focus is on the FPGA implementation;

The MIPI CSI-2-RX module implements MIPI protocol-layer parsing, extracts valid pixel data as well as horizontal/vertical synchronization signals, and encapsulates them into an AXI4-Stream interface protocol output; it is implemented entirely in pure VHDL;

To accommodate readers who are not accustomed to reading VHDL code, this portion of the code has been packaged as custom IP cores; users need not concern themselves with the complex implementation logic -- they only instantiate the IP and configure it through the GUI;

The source code is of course still available for inspection;

This MIPI CSI-2-RX supports only 1-, 2- and 4-lane MIPI video, with RAW10 as the supported data format;

The CSI-2-RX custom IP instantiation in this project is shown below:

![CSI-2 D-PHY RX IP configuration](./figures/fig06_csi2rx_ip_config_EN.png)

The pure-VHDL MIPI CSI-2-RX source code is shown below:

![MIPI CSI-2-RX pure-VHDL source hierarchy with annotations](./figures/fig07_csi2rx_vhdl_source_EN.png)

## CSI-2-RX to AXIS Stream Module
The CSI-2-RX to AXIS Stream module implements video interface conversion, outputting an AXI4-Stream video stream;

The instantiation of the CSI-2-RX to AXIS Stream custom IP core in this project is shown below:

![CSI-2-RX to AXIS Stream custom IP core instantiation](https://i-blog.csdnimg.cn/direct/8129738d5db24d91984d25a44dd03314.png)

The pure-VHDL source code of the CSI-2-RX to AXIS Stream module is shown below:

![CSI-2-RX to AXIS Stream pure-VHDL source hierarchy with annotations](./figures/fig07_csi2rx_vhdl_source_EN.png)

## AXIS-to-Native Module
The pure-Verilog AXIS-to-Native module implements video interface conversion and outputs native video timing -- hsync, vsync, data enable and so on, i.e. VGA timing -- for engineers who prefer to work with VGA timing.

![AXIS-to-Native module](https://i-blog.csdnimg.cn/direct/beff4f3da71a4503ad070eb763cf88ae.png)

## Bayer-to-RGB888 Module
The Bayer-to-RGB888 module implements color-space conversion, transforming RAW10 images into RGB888 images using a bilinear interpolation algorithm;

The code is shown below:

![Bayer-to-RGB888 module code](https://i-blog.csdnimg.cn/direct/5c4c3b1f9ab64928bf565bf3c554b960.png)

## Frame Buffering
The frame buffering solution is implemented in pure Verilog, with DDR3/4 as the buffer memory;

The frame buffer architecture buffers the input video into onboard DDR and reads it out to the downstream modules. Its purpose is to achieve synchronized video output, resolve the clock-domain crossing (CDC) between input and output video, and deliver better display quality;

Because the official Xilinx MIG is used as the DDR controller, the FDMA frame buffer architecture serves as the bridge between user data and the MIG;

The architecture is shown below:

![FDMA frame buffer architecture](./figures/fig12_fdma_arch_EN.png)

The frame buffer architecture code is shown below:

![FDMA frame buffer architecture code with annotations](./figures/fig13_fdma_code_EN.png)

The frame buffer architecture consists of an FDMA controller plus the FDMA itself;

The FDMA is essentially an AXI4-Full bus master that interfaces with the MIG, which is configured for an AXI4-Full interface;

The FDMA controller is essentially the video read/write logic. Taking the write path as an example, assume one frame is M x N, where M is the image width and N is the image height;

The FDMA controller writes one line of video data at a time, i.e. it writes M pixels into DDR per transfer, and N transfers complete the buffering of one frame; the read path works the same way;

Two FIFOs are instantiated to handle clock-domain crossing of the input and output video, allowing the user to operate the AXI bus as simply as using a FIFO -- without dealing with the internal AXI4 logic -- thereby achieving DDR read/write and frame buffering;

This design uses 3-frame buffering;

The frame buffering uses a Xilinx Vivado block design, as shown below:

![Frame buffering block design in Vivado](https://i-blog.csdnimg.cn/direct/b0f09a0aa968431e8fb4e6a2323c9870.png)

## HDMI Video Output Architecture
After the buffered image is read out from DDR3, a native timing generation module outputs standard VGA-timing video; a pure-Verilog RGB-to-HDMI module then outputs HDMI differential video; finally the video is sent to a monitor for display;

The code instantiation is shown below:

![HDMI video output architecture code instantiation with annotations](./figures/fig15_hdmi_arch_code_EN.png)

## Project Source Architecture
Four project source releases are provided. Taking Project 1 as an example, the Vivado block design is shown below:

![Vivado block design (Project 1)](https://i-blog.csdnimg.cn/direct/02af5c883a4f4ef2be5c655c04c5d5e5.png)

Four project source releases are provided. Taking Project 1 as an example, the post-synthesis project hierarchy is shown below:

![Post-synthesis project hierarchy with architecture annotations](./figures/fig17_hierarchy_EN.png)

# 5. Vivado Project 1 -- Artix7-35T Version
FPGA part on the development board: Xilinx--Artix7--xc7a35tfgg484-2;

Development environment: Vivado 2019.1;

Video input: OV5647 camera -- MIPI -- 2 Lane -- RAW10 -- 1920x1080@30Hz;

Video output: HDMI-RTL logic encoding, 1920x1080@60Hz;

MIPI D-PHY solution: resistor network;

MIPI CSI-2 RX solution: pure-VHDL implementation;

Frame buffering solution: pure-Verilog implementation, 3-frame buffering;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3 above;

Purpose of the project: to enable readers to master the design skills for pure-VHDL MIPI video decoding on Xilinx FPGAs, so that they can port and design their own projects;

Resource utilization and power consumption are shown below:

![Project 1 resource utilization and power](https://i-blog.csdnimg.cn/direct/328e53ba9da540ffb9bdc5a6b0f05569.png)

# 6. Vivado Project 2 -- Artix7-100T Version
FPGA part on the development board: Xilinx--Artix7--xc7a100tfgg484-2;

Development environment: Vivado 2019.1;

Video input: OV5647 camera -- MIPI -- 2 Lane -- RAW10 -- 1920x1080@30Hz;

Video output: HDMI-RTL logic encoding, 1920x1080@60Hz;

MIPI D-PHY solution: resistor network;

MIPI CSI-2 RX solution: pure-VHDL implementation;

Frame buffering solution: pure-Verilog implementation, 3-frame buffering;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3 above;

Purpose of the project: to enable readers to master the design skills for pure-VHDL MIPI video decoding on Xilinx FPGAs, so that they can port and design their own projects;

Resource utilization and power consumption are shown below:

![Project 2 resource utilization and power](https://i-blog.csdnimg.cn/direct/4b6b98938aea4be1912da737051eeb12.png)

# 7. Vivado Project 3 -- Kintex7-325T Version
FPGA part on the development board: Xilinx--Kintex7--xc7k325tffg900-2;

Development environment: Vivado 2019.1;

Video input: OV5647 camera -- MIPI -- 2 Lane -- RAW10 -- 1920x1080@30Hz;

Video output: HDMI-RTL logic encoding, 1920x1080@60Hz;

MIPI D-PHY solution: resistor network;

MIPI CSI-2 RX solution: pure-VHDL implementation;

Frame buffering solution: pure-Verilog implementation, 3-frame buffering;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3 above;

Purpose of the project: to enable readers to master the design skills for pure-VHDL MIPI video decoding on Xilinx FPGAs, so that they can port and design their own projects;

Resource utilization and power consumption are shown below:

![Project 3 resource utilization and power](https://i-blog.csdnimg.cn/direct/2dfd7788e4b34aca9039bd6c28bff929.png)

# 8. Vivado Project 4 -- Zynq7020 Version
FPGA part on the development board: Xilinx-Zynq7000-xc7z020clg400-2;

Development environment: Vivado 2019.1;

Video input: OV5647 camera -- MIPI -- 2 Lane -- RAW10 -- 1920x1080@30Hz;

Video output: HDMI-RTL logic encoding, 1920x1080@60Hz;

MIPI D-PHY solution: resistor network;

MIPI CSI-2 RX solution: pure-VHDL implementation;

Frame buffering solution: pure-Verilog implementation, 3-frame buffering;

For the project hierarchy, refer to the "Project Source Architecture" subsection in Section 3 above;

Purpose of the project: to enable readers to master the design skills for pure-VHDL MIPI video decoding on Xilinx FPGAs, so that they can port and design their own projects;

Resource utilization and power consumption are shown below:

![Project 4 resource utilization and power](https://i-blog.csdnimg.cn/direct/6f374520c24f4f61b64107287192c0b4.png)

# 9. Project Porting Notes
## Handling Vivado Version Mismatches
1: If your Vivado version matches the version used for this project, simply open the project;

2: If your Vivado version is older, open the project and choose File -> Save As. This is not entirely reliable, however; the safest approach is to upgrade Vivado to the version used here or newer;

![Vivado: File -> Save As](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

3: If your Vivado version is newer, proceed as follows:

![Opening a project created with an older Vivado version](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

After opening the project you will find that all IP cores are locked, as shown below:

![Locked IP cores after opening](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

The IP cores must then be upgraded, as follows:

![IP upgrade (step 1)](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)
![IP upgrade (step 2)](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## Handling FPGA Part Mismatches
If your FPGA part differs from mine, change the target part as follows:

![Changing the FPGA part (step 1)](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)
![Changing the FPGA part (step 2)](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)
![Changing the FPGA part (step 3)](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

After changing the FPGA part, the IP cores must also be upgraded using the procedure described above;

## Additional Notes
1: Since DDR memory is not identical on every board, the MIG IP must be configured according to your own schematic. You may even delete the MIG from the original project, add a fresh IP and reconfigure it from scratch;

2: Modify the pin constraints according to your own schematic, by editing the XDC file;

3: Porting a pure-FPGA design to Zynq requires adding the Zynq processing system (PS) to the project;

# 10. Hardware Bring-up and Verification
## Required Equipment
The following equipment is required:

An FPGA development board, either your own or the same model used here for convenience;

An MIPI OV5647 camera, either your own or the same module used here for convenience;

An HDMI monitor;

The MIPI OV5640 camera is connected to the development board as shown below:

![Connecting the MIPI camera to the development board](https://i-blog.csdnimg.cn/direct/2aec6028c0034f359089b5031353794a.jpeg)

Then power up the board, download the bitstream and run the test;

## Hardware Debug -- Video Demo
Video demo:

[Watch the video](https://live.csdn.net/v/embed/529084)

# 8. Obtaining the Project Source
The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](./figures/fig31_netdisk_EN.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=718592159160)

# Related Links
Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361　

