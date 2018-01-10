![文泉驿点阵宋体](wqy.jpg)

## Arduino 安装

在 https://github.com/larryli/U8g2_wqy_Arduino/releases 下载对应版本的 zip 文件，然后在 Arduino IDE 菜单项目 加载库 添加一个 .ZIP 库。

![手工添加 Arduino 库](ide.png)

## 自行生成字库数据

多数情况下，并不需要使用到 GB2312 字符集的七千多个字符，直接使用现有的字库数据会浪费空间。所以，根据需要[自行生成字库数据](../CustomFont)更加合适。

