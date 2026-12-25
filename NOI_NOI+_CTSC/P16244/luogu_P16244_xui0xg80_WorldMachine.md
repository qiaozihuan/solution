> 重ねる  
> 重ねる  
> 違いは僕を置いていく

组合观察太困难了呀看不懂，来点 Argon 教我的纯良 GF 做法。

设 $A,B$ 的重叠提取为 $C$。

将 $\texttt($ 视作 $1$，$\texttt)$ 视作 $-1$，设 $A,B,C$ 当前的前缀和分别为 $p_A,p_B,p_C$。

考虑每一步 $(A_i,B_i)$ 的四种情况，对 $p_A+p_B$ 和 $p_C$ 的影响：

1. $(\texttt{(},\texttt{(})$：$p_A+p_B$ 加 $2$，$p_C$ 加 $1$；
2. $(\texttt{)},\texttt{)})$：$p_A+p_B$ 减 $2$，$p_C$ 减 $1$；
3. $(\texttt{(},\texttt{)})$ 或 $(\texttt{)},\texttt{(})$：$p_A+p_B$ 不变，$p_C$ 不变。

发现恒有 $p_C=\dfrac{p_A+p_B}2$，那么任意一对 $(A,B)$ 提取出的 $C$ 都一定是合法的，且 $\text{dep}(C)\le h$ 等价于任意时刻 $p_A+p_B\le 2h$。

现在问题转化为：从 $(0,0)$ 出发走 $n$ 步回到 $(0,0)$，每步是 $(\pm1,\pm1)$，求始终满足 $p_A\ge0,p_B\ge0,p_A+p_B\le2h$ 的方案数。

先把坐标整体平移 $1$，设 $L=2h+4$，这样起点终点都是 $(1,1)$，合法区域是 $X>0,Y>0,X+Y<L$，不能碰到 $X=0,Y=0,X+Y=L$ 这三条线。

用二元 Laurent 生成函数表示，一步的转移是 $P=(x+x^{-1})(y+y^{-1})$。

如果能构造一个初始 Laurent 级数 $F_0$，使得在合法区域内只有唯一一项 $x^1y^1$，且走任意步后，在非法直线上的系数都恒为 $0$，那么答案就是 $\text{ans}_{\le h}=[x^1y^1]F_0P^n$。

注意到 $P$ 有对称性 $x\leftrightarrow x^{-1},y\leftrightarrow y^{-1},(x,y)\leftrightarrow(y^{-1},x^{-1})$，只需让 $F_0$ 关于这三个变换反对称即可（本质上是使得对应系数满足 $[x^iy^j]=-[x^iy^j]$）：

1. 消去 $X=0$：要求 $F_0(x^{-1},y)=-F_0(x,y)$；
2. 消去 $Y=0$：要求 $F_0(x,y^{-1})=-F_0(x,y)$；
3. 消去 $X+Y=L$：要求 $F_0(x,y)=-x^Ly^LF_0(y^{-1},x^{-1})$。

考虑解出 $F_0$。由 1, 2 知 $x^1y^1$ 必须捆成 $D=(x-x^{-1})(y-y^{-1})$，设 $F_0=\sum_{a,b\in\mathbb Z}c_{a,b}x^{aL}y^{bL}D$，代入对称条件得到系数递推：
$$
c_{-a,b}=c_{a,-b}=c_{a,b}=-c_{1-b,1-a}
$$
从 $c_{0,0}=1$ 出发，唯一解就是 $c_{a,b}=[a\equiv b\pmod 2]\cdot(-1)^a$。

于是：
$$
F_0(x,y)=\sum_{a\equiv b\pmod 2}(-1)^ax^{aL}(x-x^{-1})\cdot y^{bL}(y-y^{-1})
$$
记 $A_k(x)=\sum_{a\equiv k\pmod 2}x^{aL}(x-x^{-1})$，有 $F_0=A_0(x)A_0(y)-A_1(x)A_1(y)$；同时 $P$ 也是 $x,y$ 分离的，要提取的项也是 $[x^1y^1]$，因此直接有：
$$
\text{ans}_{\le h}=\left(\sum_{2\mid a}f(a)\right)^2-\left(\sum_{2\nmid a}f(a)\right)^2\\
f(a)=[x^1]x^{aL}(x-x^{-1})(x+x^{-1})^n=\binom{n}{\frac{n+aL}{2}}-\binom{n}{\frac{n+aL}{2}-1}
$$
有效的 $a$ 只有 $\mathcal O\left(\dfrac nh\right)$ 个，调和级数枚举，最后差分就能得到答案 $\text{ans}_{=h}$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 407695, P = 998244353;
int n, m, fc[N], ifc[N], ans[N / 2];
int qpow(int a, int b) {
	int c = 1;
	for (; b; a = (ll)a * a % P, b >>= 1) if (b & 1) c = (ll)c * a % P;
	return c;
}
inline int C(int n, int m) {
	return n < m || m < 0 ? 0 : (ll)fc[n] * ifc[n - m] % P * ifc[m] % P;
}
inline int f(int a, int L) {
	int k = (n + a * L) >> 1, ret = C(n, k) - C(n, k - 1);
	return ret < 0 ? ret + P : ret;
}
int main() {
	cin >> n, m = n / 2;
	fc[0] = 1;
	for (int i = 1; i <= n; i++) fc[i] = (ll)fc[i - 1] * i % P;
	ifc[n] = qpow(fc[n], P - 2);
	for (int i = n; i; i--) ifc[i - 1] = (ll)ifc[i] * i % P;
	for (int h = 1; h <= m; h++) {
		int L = 2 * h + 4, _ = (n + 2) / L; ll s0 = 0, s1 = 0;
		for (int a = -_; a <= _; a++) (a & 1 ? s1 : s0) += f(a, L);
		s0 %= P, s1 %= P, ans[h] = (s0 * s0 - s1 * s1) % P + (s0 < s1 ? P : 0);
	}
	for (int h = 1; h <= m; h++)
		cout << ans[h] - ans[h - 1] + (ans[h] < ans[h - 1] ? P : 0) << ' ';
}
```
