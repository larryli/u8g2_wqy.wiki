# 自行生成字库数据

多数情况下，并不需要使用到 GB2312 字符集的七千多个字符，直接使用现有的字库数据会浪费空间。所以，根据需要自行生成字库数据更加合适。

## 系统要求

Linux 与 Mac 下均自带有 bash 和相关工具，如果没有请自行安装相关软件包。

Windows 下请直接使用 [Git for Windows](https://git-for-windows.github.io/) 所携带的 Git BASH。

## 收集字符到 txt 文件

虽然 iconv 工具支持几乎所有的字符集编码，但建议原始 txt 文件还是采用 UTF-8 编码保存。

txt 文本文件可以换行，也可以存在重复的字符。但不能含有 ASCII 字符。比如下列 `str.txt` 文件：

```
主菜单
菜单一
菜单二
菜单三
确定
取消
返回
```

## 将 txt 转换成 bdfconv 所需要的 map

```
echo '32-128,' > myfont.map
cat str.txt | iconv -f utf-8 -t c99 | sed 's/\\u\([0-9a-f]\{4\}\)/\$\1,\n/g' | sort | uniq | sed '/^$/d' | tr '/a-f/' '/A-F/' >> myfont.map
# Mac
# cat str.txt | iconv -f utf-8 -t c99 | sed 's/\\u\([0-9a-f]\{4\}\)/\$\1,\'$'\n/g' | sort | uniq | sed '/^$/d' | tr '/a-f/' '/A-F/' >> myfont.map
```

得到 `myfont.map`：

```
32-128,
$4E00,
$4E09,
$4E3B,
$4E8C,
$5355,
$53D6,
$56DE,
$5B9A,
$6D88,
$786E,
$83DC,
$8FD4,
```
