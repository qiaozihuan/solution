[题目传送门](https://www.luogu.com.cn/problem/P10186)。

简单题。

## 思路

枚举点 $(i,j)$，考虑 $(0,0)$ 到 $(i,j)$ 的直线对答案的贡献，为了不算重，我们钦定 $i\bot j$，那么这对 $(i,j)$ 的贡献就是 $\biggl\lfloor \dfrac{n}{\max(i,j)} \biggl\rfloor^2$，答案就是 

$$\sum_{i=1}^n\sum_{j=i}^n \biggl\lfloor\dfrac{n}{j}\biggl\rfloor^2[i\bot j]\\$$

交换求和顺序得到

$$\sum_{j=1}^n \biggl\lfloor\dfrac{n}{j}\biggl\rfloor^2 \sum_{i=1}^j [i\bot j]$$

后面那个显然是欧拉函数，$\varphi(j)$，最终得到

$$\sum_{j=1}^n\biggl\lfloor\dfrac{n}{j}\biggl\rfloor^2  \varphi(j)$$

杜教筛即可。
