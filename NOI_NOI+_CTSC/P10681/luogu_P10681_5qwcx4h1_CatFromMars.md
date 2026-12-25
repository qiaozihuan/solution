声明：我是一个计数小萌新，这道题我不会做，实在是太菜了。做法来源于巨佬 [yyyxh 的题解](https://www.luogu.com.cn/article/hypndkiz)。他的题解写的非常之好，连我这种小蒟蒻都能看得懂 qwq。但是个人认为里面还是有一点不太明确的地方，这里写一下我的理解，更多是一种补充吧。~~如有雷同，我抄他的。~~

---
每行每列的 1 数量和均为 1/2。注意到如果得到一个合法矩形，我们任意交换两行两列矩形显然仍然合法。所以可以考虑找到特殊的有 2 个 1 的行或者列以此为基准计数。我们设有 $a$ 行有 $2$ 个 1，$b$ 行有 $1$ 个 1，$c$ 列有 $2$ 个 1，$d$ 列有 $1$ 个 1，那么就有 $a + b = n, c + d = m, 2a + b = 2c + d$。显然，已知其中任何一个未知数，都能把剩下三个解出来。

所以考虑枚举 $c$，此时 $a, b, d$ 也就确定了。考虑在此情况下合法的矩形数量。

现在我们对问题进行进一步抽象：假设 1 的位置是 $(2c + d)$ 个二元组 $(x_1, y_1), (x_2, y_2), \dots, (x_{2c + d}, y_{2c+d})$。那么要求构造满足的条件实际上是：

1. $y_1 \sim y_{2c+d}$ 形成的并集大小为 $m$。
2. $y$ 中有 $c$ 个数出现了 $2$ 次。
3. $x_1 \sim x_{2c+d}$ 形成的并集大小为 $n$。
4. $x$ 中有 $a$ 个数出现了 $2$ 次。

因为对 $c$ 进行了枚举，所以可以想到对这样一个问题转化：前两个条件先在 $m$ 列中选择 $c$ 个看成两个列，方案数有 $m\choose c$ 种。类似的，将 $n$ 行中选择 $a$ 个看成两行，方案数有 $n\choose a$ 种。让新的 $(m+c)$ 列按照顺序排开，对行数中的 $(n + a)$ 个行做全排列，从而和上面的列匹配。这样产生的方案数是 $\dfrac{(n+a)!}{2^a} = \dfrac{(2c + d)!}{2^a}$ 个。注意除以 $2^a$ 是因为是可重集的全排列，而大小为 $2$ 的数有 $a$ 个。也就是说答案就是 ${n\choose c}{m\choose a}\frac{(2c+d)!}{2^a}$。

但是这是错误的，错误的原因是因为：
1. 产生了不正确的计数：这样可能会出现 $x_i = x_j, y_i = y_j, i\not= j$ 的情况。如何解决？容易容斥。枚举有 $t$ 个这样的坐标，如果我们忽略一个这样的坐标，那么方案数应当有 ${a\choose t}{c \choose t}\frac{t!{(2c + d - 2t)!}}{2^{a - t}}$。容斥系数为 $(-1)^t$。上面讨论的情况不过是 $t = 0$ 的情况。

2. 产生了重复计数，可能会出现 $(x_1, y_1), (x_2, y_1)$ 和 $(x_2, y_1), (x_1, y_1)$ 被认成两种方案。显然只需要除以 $2^c$ 即可。

综上答案应该为 

$\sum\limits_{a, b, c, d}{n\choose c}{m\choose a}\sum\limits_{t = 0}^{\min\{a, c\}}(-1)^t{a\choose t}{c \choose t}\frac{t!{(2c + d - 2t)!}}{2^{a - t}\times 2^{c}}$。

代码：
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 6000;
const ll Mod = 1e9 + 7;
ll C[N + 10][N + 10], qp2[N + 10], fac[N + 10], qi2[N + 10];
ll qpow(ll n, ll m) {
	ll res = 1;
	while(m) {
		if(m & 1) res = res * n % Mod;
		n = n * n % Mod, m >>= 1;
	}
	return res;
}
void prep() {
	C[0][0] = 1;
	C[1][0] = C[1][1] = 1;
	for(int i = 2; i <= N; i++) {
		C[i][0] = 1;
		for(int j = 1; j <= i; j++)
			C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % Mod;
	}
	
	qi2[0] = fac[0] = qp2[0] = 1;
	for(int i = 1; i <= N; i++) {
		qp2[i] = qp2[i - 1] * 2 % Mod;
		qi2[i] = qpow(qp2[i], Mod - 2); 
		fac[i] = fac[i - 1] * i % Mod;
	}
}
int n, m;
int main() {
	prep();
	cin >> n >> m;	
	
	ll sum = 0, ans = 0;
	for(int c = 0; c <= m; c++) {
		int d = m - c, a = m - n + c, b = 2 * n - c - m;
		if(a < 0 || b < 0) continue;
		
		sum = 0;
		for(int t = 0; t <= min(a, c); t++)
			sum = ((sum +
			(C[a][t] * C[c][t] % Mod) % Mod * fac[t] % Mod *
			((t % 2 == 1) ? (-1) : (1)) % Mod
			* (fac[2 * c + d - 2 * t] * qi2[a + c - t] % Mod) % Mod) % Mod + Mod) % Mod;
		sum = sum * C[n][a] % Mod * C[m][c] % Mod;
//		cout << a << ' ' << b << ' ' << c << ' ' << d << ' ' << sum << endl;
		ans = (ans + sum) % Mod;
	}
	cout << ans << endl;
}
```
