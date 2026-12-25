upd：之前的转移方程有误，现在修正了。感谢 [__CrossBow_EXE__](https://www.luogu.com.cn/user/967841) 的指出。

---

NOIP 模拟赛 T3，场切失败。

从特殊性质入手是解决题目的一种好方法。不妨考察字符集只有 $\texttt{AB}$ 的特殊性质。那么我们赋权 $\texttt{A}=2,\texttt{B}=1$，那么一次交换 $\texttt{AB}$ 等价于交换一个逆序对，所以最多的交换次数就是**逆序对数**。这个上界是一定能取到并且容易构造的，你每一次把最靠后的一对 $\texttt{AB}$ 交换即可。

对于字符集只有 $\texttt{AB}, \texttt{BC}, \texttt{AC}$ 的三种情况，都可以仿照上面的方法做。那么对于一般的情况该怎么做呢？我们可以发现，可以将原字符串**划分为若干个子串**，满足每一个子串的字符集大小都为 $2$，然后求出所有子串的逆序对数之和，可以发现这样划分总是有一种方案使得交换数最大。证明是容易的，手摸一下就会发现两边子串交换完之后两个子串之间就没法交换了。

然后思考如何求一个子串的逆序对数。我们可以做如下记录：记 $p1_{i}$ 表示 $[1,i]$ 区间中的 $\texttt{A}$ 数量，$p2_{i}$ 表示 $[1,i]$ 区间中的 $\texttt{B}$ 数，$p3_{i}$ 表示 $[1,i]$ 区间中的逆序对数。查询区间 $[l,r]$ 的时候，我们想要的是从 $p3_r$ 中去掉左端点在 $[1,l-1]$ 的逆序对，这个可以分成两个部分考虑：两端都在 $[1,l-1]$ 的子序列，和左端在 $[1,l-1]$，右端在 $[l, r]$ 的子序列。第一部分显然是 $p3_{l-1}$，第二部分使用乘法原理可以知道是 $p1_{l-1}\times(p2_{r}-p2_{l-1})$。那么总结一下式子：

$$\operatorname{inv}(l,r)=p3_r-p3_{l-1}-p1_{l-1}(p2_r-p2_{l-1})$$

于是我们可以直接采用朴素的子序列划分 DP 来做这个题目。设 $dp_{i}$ 表示 $[1,i]$ 区间内的最大交换次数，显然有转移：

$$dp_{i}=\max_{1\leq j<i}dp_{j}+\operatorname{inv}(j+1,i)$$

当然还有一个转移的条件，就是 $[j+1, i]$ 区间的字符集大小 $\leq 2$。对着这个式子直接上斜率优化可以，但是还有一种更强的做法，稍微依靠一点注意力。首先使用一些性质来引出这个方法。

> **性质** $1$：不可能把一个字符集为 $2$ 的连续段从中间切开，然后作为两个独立的子序列。
>
> 证明是简单的，把这两半边给合并起来，逆序对显然不会变少。

> **性质** $2$：不可能把一个字符集为 $1$ 的子串从中间切开。
>
> 我们认为在左边，能够与这个字符匹配为一个逆序对的字符数是 $x$，在右边的字符数是 $y$。那么假如 $x\geq y$，把这段字符全部归类到左边显然不劣。否则，把这段字符归类到右边显然不劣。

于是我们现在就可以做一个 $O(n)$ 的 DP 了。记 $l_i$ 表示这个点往左保持字符集小于等于 $2$ 最多可以先扩展到哪里，$r_i$ 表示这个字符往右一直走相同字符能够拓展到最远的右端点。$l_i$ 显然可以双指针，$r_i$ 的求法很多但显然弱于求 $l_i$，所以不赘述。

接着，我们可以发现，$dp_i$ 只有可能从两个地方转移过来是最优的：$l_i$ 和 $r_{l_i}$。这两个地方的区别就是把最当前节点扩展的最长连续段最靠左的一段连续字符是放给左边还是右边。所以每一个点就可以 $O(1)$ 转移了。个人认为代码是比较好写的。

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep(i, l, r) for(int i = l; i <= r; i ++ )
#define per(i, r, l) for(int i = r; i >= l; i -- )
#define endl '\n'
using namespace std;

inline int& chkmax(int &x, int y) { return x = x > y ? x : y; }
inline int& chkmin(int &x, int y) { return x = x < y ? x : y; }

const int N = 1e6 + 5;
int T, n, l[N], r[N], buc[3], pa[N], pb[N], pc[N], pab[N], pbc[N], pca[N], dp[N];
string s;

int get(int l, int r) {
	int sa = pa[r] - pa[l - 1], sb = pb[r] - pb[l - 1], sc = pc[r] - pc[l - 1];
	if((bool)sa + (bool)sb + (bool)sc == 1) return 0;
	if(sa && sb) return pab[r] - pab[l - 1] - pa[l - 1] * (pb[r] - pb[l - 1]);
	if(sb && sc) return pbc[r] - pbc[l - 1] - pb[l - 1] * (pc[r] - pc[l - 1]);
	if(sa && sc) return pca[r] - pca[l - 1] - pc[l - 1] * (pa[r] - pa[l - 1]);
	return 0;
}

void solve() {
	int j = 1;
	memset(buc, 0, sizeof buc);
	rep(i, 1, n) dp[i] = -1e18;
	rep(i, 1, n) {
		buc[s[i] - 'A'] ++ ;
		while(buc[0] && buc[1] && buc[2]) {
			buc[s[j] - 'A'] -- ;
			j ++ ;
		}
		l[i] = j;
		pa[i] = pa[i - 1] + (s[i] == 'A');
		pb[i] = pb[i - 1] + (s[i] == 'B');
		pc[i] = pc[i - 1] + (s[i] == 'C');
		pab[i] = pab[i - 1] + (s[i] == 'B') * pa[i - 1];
		pbc[i] = pbc[i - 1] + (s[i] == 'C') * pb[i - 1];
		pca[i] = pca[i - 1] + (s[i] == 'A') * pc[i - 1]; 
	}
	r[n] = n;
	per(i, n - 1, 1) {
		if(s[i] == s[i + 1]) r[i] = r[i + 1];
		else r[i] = i;
	}
	rep(i, 1, n) {
		int lp = l[i];
		chkmax(dp[i], dp[lp - 1] + get(lp, i));
		if(r[lp] <= i) chkmax(dp[i], dp[r[lp]] + get(r[lp] + 1, i));
	}
	cout << dp[n] << endl;
}

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> T;
	rep(i, 1, T) {
		cin >> n >> s;
		s = " " + s; 
		solve();
	}
	return 0;
} 
```
