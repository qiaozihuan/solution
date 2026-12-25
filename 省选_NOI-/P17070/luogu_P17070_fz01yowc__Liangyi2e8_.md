# 题解：[P17070 [ICPC 2017 Shenyang R] Heron and His Triangle](https://www.luogu.com.cn/problem/P17070)
## 题外话
本题的思路来自笔者班里的一位数竞大牛，并经过了笔者的少量修缮。
## 题意简述
给定一个整数 $n$（$1\le n\le10^{30}$），求最小的整数 $t$ 满足 $t\ge n$ 且 $\sqrt{\frac{3}{2}t\left(\frac{1}{2}t-1\right)\left(\frac{1}{2}t\right)\left(\frac{1}{2}t+1\right)}\in \mathbb Z$。
## 思路
首先上式整理得：
$$
\sqrt{\frac{3}{2}t\left(\frac{1}{2}t-1\right)\left(\frac{1}{2}t\right)\left(\frac{1}{2}t+1\right)}
=\frac{1}{4}t\sqrt{3\left(t^2-4\right)}
\in \mathbb Z
$$
显然 $t$ 必须是偶数，证明见下方折叠框。

::::info[证明 $t$ 是偶数]
利用反证法。

假设 $t$ 为奇数，那么显然 $3\left(t^2-4\right)$ 也为奇数，使得 $\sqrt{3\left(t^2-4\right)}$ 不可能是偶数。两个奇数的积不可能被 $4$ 整除，导致 $\frac{1}{4}t\sqrt{3\left(t^2-4\right)} \notin \mathbb Z$。

假设不成立，故 $t$ 是偶数。
::::
因为 $t$ 是整数，所以我们需要保证 $3\left(t^2-4\right)$ 是完全平方数。注意到它是 $3$ 的倍数，那么我们可以将其表示为 $(3k)^2$，即：
$$
\begin{align*}
3\left(t^2-4\right) &= (3k)^2 \\
t^2-4 &= 3k^2
\end{align*}
$$
其中 $k$ 为整数。

因为 $t$ 为偶数，那么显然 $k$ 也为偶数，将等式两端同除以 $4$ 得：
$$
\left(\frac{n}{2}\right)^2-1 = 3\left(\frac{k}{2}\right)^2
$$
令 $x=\frac{n}{2}$，$y=\frac{k}{2}$，移项得：
$$
x^2-3y^2=1
$$
像这类形如 $x^2-dy^2=1$（$d\in \mathbb Z$ 但 $\sqrt{d}\notin\mathbb Z$）的方程称为 **Pell 方程**。设 $x_1$ 和 $y_1$ 为其最小整数解，那么其第 $m$ 组解为：
$$
\begin{cases}
x_m=\frac{(x_1+y_1\sqrt{d})^m+(x_1-y_1\sqrt{d})^m}{2}\\
y_m=\frac{(x_1+y_1\sqrt{d})^m-(x_1-y_1\sqrt{d})^m}{\sqrt{d}}
\end{cases}
$$
而通过瞪眼法，我们可以得到这个方程最小整数解为 $x_1=2$，$y_1=1$。再将其和 $d=3$ 一并带入上述式子得到：
$$
x_m=\frac{(2+\sqrt{3})^m+(2-\sqrt{3})^m}{2}
$$
所以：
$$
t_m=2x_m=(2+\sqrt{3})^m+(2-\sqrt{3})^m
$$
不难发现 $t$ 是指数增长的，所以在数据范围内的 $t$ 是极少的。看上去我们直接用这个式子算出每个 $t$ 之后，这道题就被解决了。

但真的是这样吗？实际上由于 $n$ 高达 $10^{30}$，导致这种方式会产生**精度误差**，使得你的第 $17002$ 行的输出第 $19$ 个字符错误（~~别问我咋知道的，你猜我咋知道的~~）。

看来用浮点数来计算的方式行不通，注意到无论输入还是输出都是整数，那么是否有一种全程只用整数计算的方法呢？

~~有的兄弟有的，像这样的方法我一共有......只有一种~~。

令：
$$
\begin{align*}
a &= 2+\sqrt{3} \\
b &= 2-\sqrt{3}
\end{align*}
$$
则有：
$$
t_m=a^m+b^m
$$
容易算出：
$$
\begin{align*}
a+b &= 4\\
ab &=1
\end{align*}
$$
根据**韦达定理**，不难发现它们是一元二次方程 $x^2-4x+1=0$ 的两个根。所以有：
$$
\begin{align*}
x^2-4x+1 &= 0 \\
x^2 &= 4x-1\\
x^m &= 4x^{m-1}-x^{m-2}
\end{align*}
$$
将 $x=a$ 和 $x=b$ 分别带入得：
$$
\begin{align}
a^m &= 4a^{m-1}-a^{m-2}\\
b^m &= 4b^{m-1}-b^{m-2}
\end{align}
$$
两式相加得：
$$
\begin{align*}
a^m + b^m &= 4a^{m-1}-a^{m-2} + 4b^{m-1}-b^{m-2}\\
&= 4\left(a^{m-1}+b^{m-1}\right)-\left(a^{m-2}+b^{m-2}\right)
\end{align*}
$$
即：
$$
t_m=4t_{m-1}-t_{m-2}
$$
于是我们便得到了这个递推式，我们可以手算出 $t_1=4$，$t_2=14$，后面几项都可以直接递推出来。
## 实现
前面提到过，$t$ 是指数增长的，所以在数据范围内的 $t$ 是非常少的。

利用计算器我们会发现 $10^{30}$ 以内的 $t$ 不到 $60$ 个。那么我们可以先把 $t_{1}\sim t_{60}$ 全部预处理出来，对于每个 $n$ 只需要 `lower_bound` 一遍就行了。

预处理复杂度：$O(\log n)$。

查找复杂度：$O(\log\log n)$。

总时间复杂度：$O(\log n + T\log\log n)$。
## 代码
```cpp
#include<bits/stdc++.h>
//#define int long long
#define int __int128
using namespace std;
const int MOD = 998244353;
inline int read() { //简单快读
	char c = getchar();
	int x = 0, f = 1;
	for(; !isdigit(c); c = getchar())
		if(c == '-') f = -1;
	for(; isdigit(c); c = getchar())
		x = (x << 3) + (x << 1) + (c ^ 48);
	return x * f;
}
inline void write(int x) { //简单快写
	if(x < 0) {
		putchar('-');
		x = ~(x - 1);
	}
	if(x > 9) write(x / 10);
	putchar((x % 10) ^ 48);
	return ;
}
int T; //数据组数
int t[61]; //所有的 t
int n;
signed main() {
	t[1] = 4; //简单预处理
	t[2] = 14;
	for(int i = 3; i <= 60; i++) { //简单循环
		t[i] = t[i - 1] * 4 - t[i - 2]; //简单递推
	}
	T = read();
	while(T--) {
		n = read(); //简单读入
		write(*lower_bound(t + 1, t + 60, n)); //简单输出
		putchar('\n'); //简单换行
	}
	return 0; //简单收工
} //bye~
```
## 又是题外话
体感难度大约青到紫吧，用到了一些不是很常见的数学结论和比较多的数学推导，但是编码很简单。

以上就是本篇题解的全部内容啦，喜欢的话可以点个免费的赞嘛 qwq。
