一道很喜欢的题，表白出题人。

首先先理解 P14141 的最短路形式，[link](https://www.luogu.com.cn/article/2cyf45cg)。

由于向左、向下不需要花费代价，考虑每条斜线长度应较小。

轰击范围为 $1$ 行 $O(n)$ 列或是 $O(n)$ 行 $1$ 列时，斜线为向右上跳 $1$ 格，贡献 $O(n)$。

考虑让这种斜线贡献 $O(n^2)$ 次。

轰击范围为 $1$ 行 $O(n)$ 列如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/mctecamo.png)

黑色箭头花费代价 $O(n)$，灰色箭头花费 $0$，最大化最短路。

容易想到构造：

![](https://cdn.luogu.com.cn/upload/image_hosting/8luyu2z1.png)

然后你会发现这大概是 $\frac{n^3}{3}$ 左右，就做完了。
