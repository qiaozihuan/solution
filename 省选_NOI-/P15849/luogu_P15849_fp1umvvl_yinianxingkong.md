三种颜色总数极差 $\le k$ 的最大区间长度。

区间拆成两个前缀做差。每个前缀四个属性：$(a,b,c,x)$，分别表示前缀三种颜色的数量和前缀长度。考虑两个前缀 $(a_1,b_1,c_1,x_1)$ 和 $(a_2,b_2,c_2,x_2)$，当

$$
|(a_2-a_1)-(b_2-b_1)|\le k
\\
|(b_2-b_1)-(c_2-c_1)|\le k
\\
|(a_2-a_1)-(c_2-c_1)|\le k
$$

满足时做贡献 $|x_2-x_1|$。当然注意到 $|x_2-x_1|=\max(x_2-x_1,x_1-x_2)$ 所以绝对值符号是不需要的。

上面的式子拆一下：

$$
-k\le (a_2-b_2)-(a_1-b_1)\le k
\\
-k\le (b_2-c_2)-(b_1-c_1)\le k
\\
-k\le (a_2-c_2)-(a_1-c_1)\le k
$$

记 $x=a-b,y=b-c,x+y=a-c$，于是

$$
-k\le x_2-x_1\le k
\\
-k\le y_2-y_1\le k
\\
-k\le (x_2+y_2)-(x_1+y_1)\le k
$$

对一个点 $(x,y)$ 考虑合法的点的范围：

![](https://cdn.luogu.com.cn/upload/image_hosting/l0ipygru.png)

我们找这范围内的 $x$ 最大值和最小值。

稍微割一下：

![](https://cdn.luogu.com.cn/upload/image_hosting/srwuqmtr.png)

两个黑色正方形和绿色斜正方形的并就是答案。

二维数点即可，斜正方形转下切比雪夫。

复杂度 $O(n\log n)$。
