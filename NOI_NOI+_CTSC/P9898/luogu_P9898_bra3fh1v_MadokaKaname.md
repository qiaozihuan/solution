本文同时发表于个人[博客园](https://www.cnblogs.com/monster-hunter/p/17901574.html)。

## 前言

题目出的很好，下次别出了。

~~猪棋=猪国杀+棋~~

~~多图警告~~

## 题解

平局很好做，一直乱放就行。

因此可以发现**如果要赢必然要一直保持主动**。

如果让对方两手都不用防，则对方一直做平局即可。

考虑怎么保持主动。

首先可以发现如果黑做出这种局面一定能赢：

![](https://cdn.luogu.com.cn/upload/image_hosting/k7ay0yry.png)

考虑第一个子怎么下。

发现下一同一行或同一列有点烦，考虑先下两个斜子。

后手应对本质上只有三种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/2xsig4sy.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/3jzlopr3.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/gzxpwurd.png)

先考虑第一种。似乎对方反占了先机，但是没关系，我们可以右上连下两个子反击：

![](https://cdn.luogu.com.cn/upload/image_hosting/up87jkph.png)

这样对方只能补上方和右边，我们可以顺利的用左边的黑棋做出杀棋：

![](https://cdn.luogu.com.cn/upload/image_hosting/6i23rnhj.png)

现在考虑第二种。本质上和第一种相同，我们也只需要做两个必须要后手补的点即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/hww5oqph.png)

考虑第三种。发现两个黑子都做不成了，因此考虑新开辟一个点来做。

可以这么下：

![](https://cdn.luogu.com.cn/upload/image_hosting/j63ugsbd.png)

可以发现有两种变化：

![](https://cdn.luogu.com.cn/upload/image_hosting/h7l63fn1.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/nffobp0c.png)

对于第一种，我们直接利用右下黑棋做杀：

![](https://cdn.luogu.com.cn/upload/image_hosting/as7yr7p3.png)

对于第二种，我们还需要防一手换回主动：

![](https://cdn.luogu.com.cn/upload/image_hosting/x6193nf3.png)

然后再做杀棋：

![](https://cdn.luogu.com.cn/upload/image_hosting/b7i076pg.png)

[极度屎山的代码](https://www.luogu.com.cn/paste/rns3k5a4)
