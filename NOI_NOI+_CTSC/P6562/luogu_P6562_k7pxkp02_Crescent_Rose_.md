写了个和已有做法本质相同的容斥。

限制相当于先判是否 $a\&b=a$，否就不处理（但询问要回答）；然后要求 $a$ 中的 $1$ 位必须填 $1$，$b$ 中的 $0$ 位必须填 $0$，其他位任意填 $0/1$。

首先直接折半没前途，用 DS 维护不来，考虑对操作分块或根号重构，这里选择根号重构。思考怎么重构，若只有上限（$b$ 的限制）或只有下限（$a$ 的限制）就可以使用子集和 DP 来处理，考虑做一步转化，在这里使用折半。

我们先不区分修改和查询，只考虑如何将范围集合转为可维护的若干集合（相加减）。

- 若 $|a|$ 较大，自由位就较少，直接枚举每个自由位填啥。时间复杂度为 $O(2^{|b|-|a|})$。
	- 转化为了若干单点加。
- 若 $|a|$ 较小，容斥掉“必须填 $1$”的限制：钦定必须填 $1$ 的位的集合 $S$ 的子集 $T$（可为空集）必须填 $0$，必须填 $1$ 的其他位任意，剩余位限制不变（有的必须填 $0$，有的随意填），容斥系数是 $(-1)^{|T|}$。时间复杂度为 $O(2^{|a|})$。
	- 这个容斥和递推是等价的，递推相当于一位位选择钦定或任意，容斥相当于提取递推的系数。
	- 转化为只有“必须填 $0$”的限制，把任意填的位置都设成 $1$，则每次钦定的范围是一个集合的子集。
- 因此，可以均衡复杂度为 $O(2^{n\over2})$。

容斥不只是计算时用，修改时也可以用（最简单的例子：差分）！于是我们修改时枚举上述范围并累加贡献（先都只做单点加），每过 $B$ 次进行子集和 DP（以及超集和），查询时，重构了的信息枚举范围后直接查询，重构前的信息容易算范围的交（条件的并）来计算贡献系数。DP 数组有三个，分别表示子集加、单点的真实值、子集和。

现在考虑最优块长 $B$：
- 修改和重构的复杂度：$O(q2^{n\over2}+{q\over B}n2^n)$。
- 查询的复杂度：$O(q2^{n\over2}+qB)$。

$$
\begin{aligned}
{q\over B}n2^n&=qB \\
B^2&=n2^n \\
B>0, B&=2^{n\over2}\sqrt n
\end{aligned}
$$

故时间复杂度为 $O(q2^{n\over2}\sqrt n)$。

```cpp
#include <bits/stdc++.h>
#define gc getchar
#define I inline
#define C const
#define R register
#define ui unsigned int
using namespace std;
int rd() {
	int x = 0, f = 1; char c = gc();
	while(c < '0' || c > '9') { if(c == '-') f = (- 1); c = gc(); }
	while(c >= '0' && c <= '9') { x = x * 10 + (c - '0'); c = gc(); }
	return (x * f);
}
const int N = 16, Q = 200000;
int n;
void Dp_Up(ui f[]) { for(R int i = 0; i < n; ++ i) for(R int j = 0; j ^ (1 << n); ++ j) if(j >> i & 1) f[j] += f[j ^ (1 << i)]; }
void Dp_Dn(ui f[]) { for(R int i = 0; i < n; ++ i) for(R int j = 0; j ^ (1 << n); ++ j) if(j >> i & 1) f[j ^ (1 << i)] += f[j]; }
int q, B; ui f[1 << N], g[1 << N], h[1 << N];
struct Mdf { int a, b; ui k; }; Mdf mdf[Q + 1]; int cnt;
int main() {
	n = rd(); q = rd(); B = sqrt(n); B *= (1 << (n >> 1)); // 注意 B 是否要精细，注意到 B 粗略即可。
	for(R int i = 0; i ^ (1 << n); ++ i) scanf("%u", & g[i]);
	for(R int i = 0; i ^ (1 << n); ++ i) h[i] = g[i]; Dp_Up(h);
	for(R int i = 1; i <= q; ++ i) {
		int op, a, b; op = rd(); a = rd(); b = rd();
		int cnta = __builtin_popcount(a);
		if(op == 1) {
			ui k; scanf("%u", & k);
			if((a & b) ^ a) continue;
			mdf[++ cnt] = {a, b, k};
			if(cnta >= (n >> 1)) {
				int S = (a ^ b);
				for(int T = S; T; T = ((T - 1) & S)) g[(T | a) & b] += k;
				g[a & b] += k; // and T = 0
			} else {
				for(int T = a; T; T = ((T - 1) & a)) {
					if(__builtin_popcount(T) & 1) f[T ^ (a | b)] -= k; // ?
					else f[T ^ (a | b)] += k;
				}
				f[a | b] += k; // and T = 0
			}
			if(i % B == 0) {
				Dp_Dn(f); for(R int j = 0; j ^ (1 << n); ++ j) g[j] += f[j]; // 想清楚容斥的含义
				for(R int j = 0; j ^ (1 << n); ++ j) h[j] = g[j]; Dp_Up(h);
				for(int j = 0; j ^ (1 << n); ++ j) f[j] = 0;
				cnt = 0;
			}
		} else {
			if((a & b) ^ a) {
				printf("0\n"); //
				continue;
			}
			ui res = 0;
			if(cnta >= (n >> 1)) {
				int S = (a ^ b);
				for(int T = S; T; T = ((T - 1) & S)) res += g[(T | a) & b];
				res += g[a & b]; // and T = 0
			} else {
				for(int T = a; T; T = ((T - 1) & a)) {
					if(__builtin_popcount(T) & 1) res -= h[T ^ (a | b)]; // ?
					else res += h[T ^ (a | b)];
				}
				res += h[a | b]; // and T = 0
			}

//			// temp
//			int S = (a ^ b);
//			for(int T = S; T; T = ((T - 1) & S)) res += g[(T | a) & b];
//			res += g[a & b]; // and T = 0

			for(int j = 1; j <= cnt; ++ j) {
				int cntm = __builtin_popcount(mdf[j].a);
				if(cntm < (n >> 1) || (cntm >= (n >> 1) && cnta < (n >> 1))) {
					int x = (a | mdf[j].a), y = (b & mdf[j].b);
					if((x & y) == x) res += mdf[j].k * (1 << __builtin_popcount(x ^ y)); // if
				}
			}
			printf("%u\n", res);
		}
	}
	return 0;
}
// 修改时也能用容斥！
// 感谢 fsfdgdg 学长、exCat 的讲解。
```

2025.7.21
