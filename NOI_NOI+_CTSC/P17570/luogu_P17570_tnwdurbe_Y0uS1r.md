把值域的所有二进制位看成向量的一维。那么对于 $(a_1,\cdots ,a_n)$ 这个向量组，由于不同基底没有本质区别，我们随意选定其一组基底 $b_1,\cdots, b_m$，那么显然有 $m\leq 17$。对于 $a$ 中的非基底元素，一定可以被某个基底的子集表示出来，所以我们可以花费 $0$ 的代价把它们连起来。

所以，我们把所有非基底元素 $x$ 和表示 $x$ 的基底的并集取出来。具体地：令 $R=\bigcup\limits_{x非基} M_x$，$M_x$ 为组成 $x$ 的基底，再令 $U=\bigcup\limits_{x非基} x\cup R$。由上面的分析，$U$ 可以花费 $0$ 的代价内部联通。此时，令 $\{b_i\}\leftarrow \{b_i\}\setminus R$，也就是刨去那些需要拼出非基底元素的基底，那么我们现在有若干个孤立的基底和一个大点 $U$，可以看出这些点之间是线性无关的。我们把这些点重新从零开始编号为 $0,\cdots ,k$，那么 $k\leq 17$。

我们现在开始 dp。设 $f_S$ 表示 $S$ 集合内的点联通的最小代价。有转移：$f_S=\min\limits_{T\subset S} (f_T + \min\limits_{S\setminus T\subseteq Q,Q\cap T\neq \varnothing}g_{Q})$，其中 $g_S$ 表示一次操作使 $S$ 联通的代价。这样要求 $Q$ 和 $S\setminus T$ 有交显然不好做。不过我们可以发现一个关键性质：如果 $A\oplus B\leq A+B$，也就是说如果两个集合没有交，那么把它们一起操作肯定不劣。这样，由于**错解不优**，我们直接修改转移：$f_S=\min\limits_{T\subset S} f_T+g_{S\setminus T}$。这样我们 $g_S$ 的定义就变成了一次操作至少使 $S$ 联通的代价。

那么我们只需要求出 $g$。对于不包含 $U$ 的 $S$，$g_S=\bigoplus\limits_{x\in S} x$。而对于包含 $U$ 的 $S$，我们需要在 $R$ 中找到一个子集，使得这个子集和 $\bigoplus\limits_{x\in S\setminus U} x$ 的异或和最小，故对 $U$ 中元素建线性基即可。

此时的 $g_S$ 是**恰好**使 $S$ 联通的代价，所以我们直接做一下高维后缀 $\min$ 就可以变成**至少**使 $S$ 联通的代价了。

时间复杂度为 $\mathcal O(3^K+K 2^K)$，$K=17$。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5, M = 17, V = (1 << M); int a[N], f[V], g[V], n; vector <int> must;in the linear base of $whole 
struct LinearBase {
	int tot, id[V], mask[V], base[V];
	int Insert(int x, int k) {
		int ret = 0;
		for(int i = M - 1; i >= 0; i--) {
			if(!((x >> i) & 1)) continue ;
			if(base[i]) x ^= base[i], ret ^= mask[i];
			else return base[i] = x, mask[i] = ret | (1 << tot), id[tot++] = k, 0;
		}
		return ret;
	}
	int Qmin(int x) { for(int i = M - 1; i >= 0; i--) if((x ^ base[i]) < x) x ^= base[i]; return x; }
} b1, b2;
int main() {
	memset(f, 0x3f, sizeof f); int whole = 0;
	scanf("%d", &n); for(int i = 1; i <= n; i++) scanf("%d", &a[i]), whole |= b1.Insert(a[i], i);
	if(n == 1) return printf("0\n"), 0;
	vector <int> wholeU; for(int i = 0; i < b1.tot; i++) if(!((whole >> i) & 1)) wholeU.push_back(a[b1.id[i]]); else b2.Insert(a[b1.id[i]], 0);
	int sz = wholeU.size(); for(int i = 0; i < (1 << sz); i++) for(int j = 0; j < sz; j++) if((i >> j) & 1) g[i] ^= wholeU[j];
	if(whole) { sz++; for(int i = (1 << sz - 1); i < (1 << sz); i++) g[i] = b2.Qmin(g[i^(1<<sz-1)]); }
	for(int i = (1 << sz) - 1; i >= 0; i--) for(int j = 0; j < sz; j++) if(!((i >> j) & 1)) g[i] = min(g[i], g[i^(1<<j)]);
	f[0] = 0;
	for(int S = 1; S < (1 << sz); S++)
		for(int T = (S - 1) & S; ; T = (T - 1) & S) { f[S] = min(f[S], f[T] + g[S^T]); if(!T) break; }
	printf("%d\n", f[(1<<sz)-1]);
 	return 0;
}
```
