感谢 [Rolling_star](/user/510649), [SoyTony](/user/321177) 合作 .

首先考虑 $\{a\}$ 经过一次大豆化之后得到的序列 $\{b\}$ 满足递推：
$$b_m=a_m-\sum_{d=2}^mb_{\lfloor\frac md\rfloor}$$
那么暴力递归记忆化即可做到 $O(k\cdot m^{3/4})$ .

原递推式可以改写为：
$$b_m=a_m+b_m-\sum_{d=1}^mb_{\lfloor\frac md\rfloor}$$
那么就有 $\displaystyle \sum_{d=1}^mb_{\lfloor\frac md\rfloor}=a_m$，施[整除 Möbius 反演](https://www.cnblogs.com/CDOI-24374/p/17437278.html)，即得：
$$b_m=\sum_{i=1}^m\mu(i)a_{\lfloor\frac mi\rfloor}$$
进而考察 $\{b\}$ 的差分：
$$\begin{aligned}\begin{aligned}b_m-b_{m-1}&=\sum_{i=1}^m\mu(i)(a_{\lfloor\frac mi\rfloor}-a_{\lfloor\frac{m-1}i\rfloor})\\&=\sum_{i\mid m}\mu(i)(a_{\frac mi}-a_{\frac{m}i-1})\end{aligned}\end{aligned}$$
其中 $a_0=0$ .

那么 Dirichlet 前缀和即可求出 $b$ 的差分，前缀和后即为 $b$，从而可以做到小范围预处理，若 $\le B$ 的部分预处理，结合杜教筛的时间复杂度分析，复杂度就是 $O\left(B\log\log B+\dfrac{m}{\sqrt B}\right)$，取 $B=m^{2/3}$ 那么就是 $O(km^{2/3}\log\log m)$，可以通过本题 .
