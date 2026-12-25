为 2025 攒 RP……


---



好多题解讲解求 $ABABAB$ 的对应点的时候，都是直接说将 $P$ 关于 $A$ 对称，然后关于 $B$ 对称，然后循环下去。难道不应该 $A$ 和 $B$ 之间也需要对称吗？？？

蒟蒻也不清楚是不是自己哪里理解有问题，如果有问题请指正。

参考：https://www.cnblogs.com/Zeardoe/p/17003282.html & https://www.luogu.com.cn/article/bhqmc3nc 。

## 转化
题意是每一行只有一个数不存在，$dp_{i,j}$ 表示前 $i$ 行中第 $i$ 行 $j$ 这个数不存在的方案数，有 $dp_{i,j} = \sum\limits_{k=0}^{j+1}{dp_{i-1,k}}$。

设 $f_{i,j} = \sum\limits_{k=0}^{j}{dp_{i,j}}$，有 $f_{i,j} = f_{i-1,j+1} + f_{i,j-1}$，初始状态是 $f_{0,0} = 1$，答案是 $f_{n,m}$。

画到网格图上是这样：![](https://s1.ax1x.com/2018/10/18/iwUEt0.png) 问题是求左上角到右下角的路径数。

可以依次把一行右移一位，得到图：![](https://s1.ax1x.com/2018/10/18/iwUwBd.png)

拿到 $xOy$ 图上：![](https://s1.ax1x.com/2018/10/18/iwUt1O.png)

问题变为：求从 $(0,0)$ 到 $(n + m + 1, n)$ 的方案数，每次只能向上或右走，不可触碰 $y=x+1$ 和 $y=x-m-2$ 这两条线。

这就是反射容斥板子了。

## 反射容斥
### 前置知识
每次只能向上走或向右走，$(0,0)$ 到 $(n,m)$ 有 $\dbinom{n+m}{n}$ 种路径。

如果要求不能**碰** $y=x+b$ 这条线，问 $(0,0)$ 到 $(n,m)$ 有多少种路径：

- 如果碰了 $y=x+b$，可以将第一次碰的节点以及之后的路径都根据 $y=x+b$ 对称。
- $(n,m)$ 关于 $y=x+b$ 反射到 $(m-b,n+b)$。
- 那么路径数为 $\dbinom{n+m}{n} - \dbinom{m+n}{n+b}$。

$y=x+b$ 关于 $y=x+c$ 对称后的结果是 $y=x+2c-b$。

### 反射容斥

如果要求不能**碰** $y=x+b$ 和 $y=x+c$ 这两条线（$c < 0 < b$），问 $(0,0)$ 到 $(n,m)$ 有多少种路径：

（下面很多话可能和 https://www.cnblogs.com/Zeardoe/p/17003282.html 一样，图也都是从那里偷的……）

先思考一下如何求先经过 $y=x+b$ 若干次再经过 $y=x+c$ 若干次的路径数？

- 类似这样的路径：![](https://cdn.luogu.com.cn/upload/image_hosting/mosus4qx.png)
- 设终点为 $P$。第一次关于 $y=x+b$ 对称，第二次关于 $y=x+2b-c$（也就是 $y=x+b$ 关于 $y=x+c$ 的结果） 对称。
- 如图：![](https://cdn.luogu.com.cn/upload/image_hosting/42jsca2w.png)
- 答案就是 $(0,0)$ 到 $P$ 的方案数。

对于一条路径，每次碰 $y=x+b$ 或 $y=x+c$ 都在字符串 $S$ 后添加一个字符 $A$ 或 $B$。$S$ 中如果有相邻的 $A$ 或 $B$，就只保留一个。这样一条路径都有一个对应的字符串 $S$。$S$ 是类似 `ABAB` 、`ABABABAB` 这样的字符串。

设 $F(S)$ 条路径对应的字符串是 $S$。

求 $F(S)$：

- 顺序便利字符。
- 如果是 $A$：$P$ 和 $y=x+c$ 都关于 $y=x+b$ 对称。
- 如果是 $B$：$P$ 和 $y=x+b$ 都关于 $y=x+c$ 对称。
- 最后得到的 $P$ 到 $(0,0)$ 的路径数就是 $F(S)$。
- 如果 $P$ 的横坐标或纵坐标小于 $0$，就舍去。

根据容斥原理答案是 $F(空) - F(AB) - F(BA) + F(ABA) + F(BAB
) - F(ABAB) - \cdots$。

## Code
```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;
using PII = pair<int, int>;

const LL mod = 1e9 + 7;
const int MAXN = 5e6 + 3;

LL qpow(LL A, LL B){
	LL ret = 1;
	while(B > 0){
		if(B & 1) ret = ret * A % mod;
		A = A * A % mod, B >>= 1;
	}
	return ret;
}

int n, m;
LL fac[MAXN], ifac[MAXN];

LL Get(int A, int B){ return (A < 0 | B < 0 ? 0ll : fac[A + B] * ifac[A] % mod * ifac[B] % mod); }

inline void F1(int &x, int y){ x = y * 2 - x; }                   // y=x+x 关于 y=x+y 对称
inline void F2(PII &p, int x){ p = {p.second - x, p.first + x}; } // p 关于 y=x+x 对称

int main(){
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m;
	fac[0] = ifac[0] = 1;
	for(int i = 1; i <= 5e6; i++) fac[i] = fac[i - 1] * i % mod, ifac[i] = qpow(fac[i], mod - 2);
	int x = 1, y = - m - 2;
	PII p = {n + m + 1, n};
	LL ans = Get(p.first, p.second), op = -1;
	while(p.second >= 0 && p.first >= 0){
		F2(p, x), ans += op * Get(p.first, p.second) + mod, ans %= mod, F1(y, x), op *= -1;
		F2(p, y), ans += op * Get(p.first, p.second) + mod, ans %= mod, F1(x, y), op *= -1;
	}
	p = {n + m + 1, n}, x = 1, y = - m - 2, op = -1;
	while(p.second >= 0 && p.first >= 0){
		F2(p, y), ans += op * Get(p.first, p.second) + mod, ans %= mod, F1(x, y), op *= -1;
		F2(p, x), ans += op * Get(p.first, p.second) + mod, ans %= mod, F1(y, x), op *= -1;
	}
	cout << ans;
	return 0;
}
```
## 为什么其他题解那样写可以通过？
也就是我的 Code 中不使用 `F1()` 这个函数。

还是来看看这个例子：![](https://cdn.luogu.com.cn/upload/image_hosting/42jsca2w.png) 

由于 $S$ 是 $A,B$ 交替的，每次 $y=x+b$ 关于 $y=x+c$ 对称然后 $y=x+c$ 关于 $y=x+b$ 对称，显然两个直线的 $b-c$ 都是定值，可以画出这样一个图：![](https://cdn.luogu.com.cn/upload/image_hosting/frf388uw.png)。

顺序处理字符，设最开始字符是 $A$，那第 $i$ 次 $P$ 对称是关于 $y=x+c$ 向上第 $i$ 条直线对称。

很容易脑补出这个过程，也就是 $P$ 向左上移动两个直线的间距大小，然后在区间中反过来。

把所有字符串 $S$ 得到的 $P$ 都画出来，也就是：![](https://cdn.luogu.com.cn/upload/image_hosting/ekwv6kw6.png)

那直接关于固定的 $y=x+b,y=x+c$ 对称效果是怎样？

也可以脑补出这个过程，$P$ 点会一上一下。

发现得到的点集和上面那个图完全一样的！至于为什么，留给读者思考（~~其实是不想写了……~~）。

这样实现，复杂度很显然是 $O(\frac{n + m}{b-c})$（这里的 $n,m,c,b$ 是“反射容斥”中使用的量）。

## Code
```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;
using PII = pair<int, int>;

const LL mod = 1e9 + 7;
const int MAXN = 5e6 + 3;

LL qpow(LL A, LL B){
	LL ret = 1;
	while(B > 0){
		if(B & 1) ret = ret * A % mod;
		A = A * A % mod, B >>= 1;
	}
	return ret;
}

int n, m;
LL fac[MAXN], ifac[MAXN];

LL Get(int A, int B){ return (A < 0 | B < 0 ? 0ll : fac[A + B] * ifac[A] % mod * ifac[B] % mod); }

inline void F1(int &x, int y){ x = y * 2 - x; }                   // y=x+x 关于 y=x+y 对称
inline void F2(PII &p, int x){ p = {p.second - x, p.first + x}; } // p 关于 y=x+x 对称

int main(){
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m;
	fac[0] = ifac[0] = 1;
	for(int i = 1; i <= 5e6; i++) fac[i] = fac[i - 1] * i % mod, ifac[i] = qpow(fac[i], mod - 2);
	int x = 1, y = - m - 2;
	PII p = {n + m + 1, n};
	LL ans = Get(p.first, p.second), op = -1;
	while(p.second >= 0 && p.first >= 0){
		F2(p, x), ans += op * Get(p.first, p.second) + mod, ans %= mod, op *= -1;
		F2(p, y), ans += op * Get(p.first, p.second) + mod, ans %= mod, op *= -1;
	}
	p = {n + m + 1, n}, x = 1, y = - m - 2, op = -1;
	while(p.second >= 0 && p.first >= 0){
		F2(p, y), ans += op * Get(p.first, p.second) + mod, ans %= mod, op *= -1;
		F2(p, x), ans += op * Get(p.first, p.second) + mod, ans %= mod, op *= -1;
	}
	cout << ans;
	return 0;
}
```
