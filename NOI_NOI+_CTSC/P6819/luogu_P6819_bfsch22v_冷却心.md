too hard。

注意到两个棋子在同一个位置就删除的操作，和不删除本质相同，原因是如果不删除那么每个棋子都是独立的，考察 sg 值，两个棋子在同一个位置后面的状态完全相同，所以 sg 值相同，异或起来依然抵消，和删除是一样的。所以每个棋子都是一个普通 Nim 游戏，第 $i$ 个棋子为：有 $\lfloor\log_2(n/i)\rfloor$ 个石子，每次取出正整数个，不能操作的一方输，sg 值就是石子数 $\lfloor\log_2(n/i)\rfloor$。那么 $n$ 个棋子的局面总 sg 值为 $f(n)=\bigoplus_{i=1}^n \lfloor\log_2(n/i)\rfloor$。问题即为满足 $f(n)=0$ 的第 $k$ 小的正整数 $n$。

考察 $f(n)$。把后面的异或改为统计每个值被异或的次数：$\lfloor\log_2(n/i)\rfloor\ge x$ 当且仅当 $i\le \lfloor n/(2^x)\rfloor$。所以 $\lfloor\log_2(n/i)\rfloor=x$ 的 $i$ 的个数为 $\lfloor n/(2^x)\rfloor-\lfloor n/(2^{x+1})\rfloor$，故 
$$
\begin{aligned}
f(n)&=\bigoplus_{i=0}^{\log_2n} i\times\left(\left(\left\lfloor \frac{n}{2^i}\right\rfloor-\left\lfloor \frac{n}{2^{i+1}}\right\rfloor\right)\bmod 2\right)\\
&=\bigoplus_{i=0}^{\log_2n} i\times\left[\left\lfloor \frac{n}{2^i}\right\rfloor\bmod 2\ne\left\lfloor \frac{n}{2^{i+1}}\right\rfloor\bmod 2\right]\\
&=\bigoplus_{i=0}^{\log_2n} i\times [\text{bit}(n,i)\ne \text{bit}(n,i+1)].
\end{aligned}
$$
其中 $\text{bit}(n,i)$ 表示 $n$ 在二进制下从低到高第 $i$ 位。

于是我们二分答案 $x$，求出 $n\le x \wedge f(n)=0$ 的 $n$ 个数。数位 dp。记 $g_{d,s,0/1,0/1}$ 表示当前确定了二进制从高往低的 $d$ 位，这些位在 $f(n)$ 里的异或和贡献为 $s$，是否顶到了 $x$ 的上界，上一位填的是 $0/1$，直接记忆化搜索做完了。复杂度 $O(\log^3 n)$。注意 dp 会把 $f(0)=0$ 统计入，所以要减一。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;


LL F[64][64][2][2], X;
LL DFS(int d, int s, bool lst, bool lim) {
	if (d == -1) return s == 0;
	if (F[d][s][lst][lim] != -1) return F[d][s][lst][lim];
	int p = (lim ? ((X >> d) & 1) : 1); LL res = 0;
	for (int i = 0; i <= p; i ++)
		res += DFS(d - 1, s ^ ((i != lst) * d), i, (lim && (i == p)));
	return F[d][s][lst][lim] = res;
}

LL Solve(LL n) {
	X = n; memset(F, -1, sizeof F);
	return DFS(62, 0, 0, 1);
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	LL n; cin >> n; ++ n;
	LL L = 1, R = 1e13;
	while (L + 1 < R) {
		LL mid = (L + R) >> 1;
		if (Solve(mid) >= n) R = mid;
		else L = mid;
	}
	cout << (Solve(L) >= n ? L : R) << "\n";
	return 0;
}
```
