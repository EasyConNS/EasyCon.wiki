# EasyCon STM32系列单片机使用指南



STM32系列目前价格比较低，相对于UNO和Teensy性价比更高一些，有线连接比ESP32更稳定一些



## 适配芯片

以下任意款皆可使用，选便宜的即可

- STM32F103C6T6（STM32FEBKC6T6）

- STM32F103C8T6 

- STM32F401CCU6
- STM32F411CEU6

国产的某些可以平替的芯片，也同样支持





## 准备

- STM32单片机一个

![image-20221205225714440](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052257486.png)

- USB-A转USB-Micro线一根，一般单片机会送

  ![image-20221205225943430](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052259463.png)



- 串口转USB一个

![image-20221205225624503](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052256542.png)

- 杜邦线若干（母对母）

![image-20221205225647563](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052256050.png)

## 烧写

务必按照说明操作

固件不更新的情况下，烧写仅需要一次，后续直接使用即可，不用反复烧写



#### 连接串口

![image-20221208201930379](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212082019517.png)

TX连接PA10

RX连接PA9

GND连接GND

单片机的USB口连接NS

串口的USB口连接电脑

如果串口上有3V3、VCC、5V的选择，那么用跳帽连接VCC和3V3



#### 烧写准备

烧写需要ISP下载软件`FlyMcu.exe`，群内有下载

![image-20221205222750555](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052227642.png)

将单片机boot切换为

- BOOT0选择1，BOOT0用跳帽连接靠近1的那两个引脚
- BOOT1选择0，BOOT1用跳帽连接靠近0的那两个引脚



#### 烧写

![image-20221205224040748](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052240793.png)

最好点一下单片机上的reset或者断开单片机电源重新上电以后再操作

1. 根据你的单片机选择对应名称的固件，不要选错了，会出问题的
2. 选择刚才的串口
3. 波特率选择115200
4. 选择不使用RTS和DTR
5. 勾选校验
6. 开始编程，等待进度条走完

烧写成后有类似显示，如果提示失败，请从第一步开始检查，重新来过即可

![image-20221205224102054](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052241095.png)



#### 恢复boot

将单片机boot切换为

- BOOT0选择0，BOOT0用跳帽连接靠近0的那两个引脚
- BOOT1无所谓，可以不动

然后按下重启按键或者断电重连，LED开始闪烁，表示正常工作了，连接如图所示

![image-20221208202101706](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212082021802.png)



## 连接伊机控

关闭刚才的烧写软件，选择刚才烧写的串口，点击自动连接，显示已连接说明成功，可以使用了。

![image-20221205224440983](http://img.elmagnifico.tech:9514/static/upload/elmagnifico/202212052244036.png)





## 开源

使用EasyConAPI，适配STM32芯片的例程

> https://github.com/EasyConNS/EasyConAPI

