# Teensy系列单片机使用教程

Teensy支持全平台

由于teensy2和teensy2++的接口和烧录方式都一模一样，所以下面的方法适用于Teensy系列，只是图里使用的是teensy2.



![image-20200314214703725](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209665.png)

### 默认已有设备

- teensy单片机一个可以是2.0也可以是2.0++

![image-20200314205205397](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209175.png)

- USB-A 转USB-B 线一根

![image-20200314205323045](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209453.png)



- 串口转USB一个

![image-20220916124650548](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161246591.png)

- 杜邦线若干（母对母）

  ![image-20220916124716073](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161247113.png)

###  第一次烧程序

只要需要重新烧写程序那么，就一定要按照这个步骤来

#### 烧写软件

teensy.exe，群文件有下载，第一次打开会提示安装驱动，直接安装就行了，哪个win系列系统都能正常安上。

打开以后显示是灰色的

![image-20200314205712780](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209139.png)

#### 准备工作

首先把USB-B(方口)接到单片机上，另一端USB-A（扁口）接电脑上

- 注意这里会听到电脑usb插入的声音，第一次

然后看下图，按下单片机上唯一的按钮

- 正确操作的话会听到电脑有一个USB设备接入的声音，第二次！


![image-20200314205646159](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209423.png)

烧写软件会自动变化成下图的样子，不同板子可能显示略有不同

![image-20200314205747376](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209751.png)

#### 烧写

![image-20200314205852612](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209032.png)

- 1是选择hex文件
- 2是下载

选好hex，下载完就能拔下来了，然后连接到switch那边去就行了

### 串口和单片机以及PC的连接

- 串口可能需要串口驱动，问店家要，装好以后可以在设备管理器里面看到对应的串口设备和串口号，类似于下图，但是名字可能不一样。

  ![image-20200328003141885](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209492.png)

  

请严格按照下图示例来连接

![image-20200328003508060](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202209161209183.png)

```
串口的跳帽请连接3v3与VCC，这个位置可能不太一样，但是操作是一样的
GND接GND
TX接D2
RX接D3
```

这样连好以后，就可以开始伊机控的各种操作了。

剩下就是打开伊机控，自动搜索端口，连接单片机，打开脚本，编译并烧录，远程运行

然后看提示回报的各种信息就好了

- 在注意一下伊机控这里必须要使用自动搜索端口，如果提示搜不到，尝试交换tx和rx
- 如果还搜不到，先断开单片机到switch的连接，同时断开串口到pc的连接，但是串口和单片机还是通过杜邦线连接的，然后先插入单片机到switch，再插入串口到pc


