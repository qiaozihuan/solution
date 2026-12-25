说一个单 $\log$。

**【sol】**

容易列出转移：$f_i=H_i+\max_{i+1\leq j\leq i+T_i}\{f_j-\lfloor\frac{j-i}{K}\rfloor\times D\}$。

将 $\lfloor\frac{j-i}{K}\rfloor$ 拆开，$\lfloor\frac{j-i}{K}\rfloor=\lfloor\frac{j}{K}\rfloor-\lfloor\frac{i}{K}\rfloor-[j\bmod K<i\bmod K]$，其中 $[]$ 为艾弗森括号。

将 $\lfloor\frac{i}{K}\rfloor\times D$ 提出来，括号内的式子就只和 $j$ 有关，根据 $j\bmod K$ 与 $i\bmod K$ 的相对关系将贡献分成两半。

把 $j$ 对应的值投到平面 $(j,j\bmod K)$ 上，询问的相当于一个 3-sides 矩形 $\max$，同时要做单点改，树套树可做到 $O(n\log^2n)$。

这个东西用树套树实际上特别地浪费，因为 $(j,j\bmod K)$ 分布稀疏且有规律，即由 $\frac{n}{K}$ 个大小为 $K$ 的分支构成。我们观察贡献形式（以 $j\bmod K\geq i\bmod K$ 为例，图中 $i=1,T_i=11,K=5$）：

![](https://cdn.luogu.com.cn/upload/image_hosting/yasi5dp1.png)

最两边的两个贡献区间较为特殊，特判即可（这个直接对横坐标建线段树）。

中间的贡献在每一支上是一个后缀，实际上求的是某个区间的所有分支的定长后缀的 $\max$

我们开 $K$ 棵线段树，每棵线段树的叶子个数是 $\frac{n}{K}$（即分支总数），第 $i$ 棵维护的是 $\bmod K=i-1$ 的点开始的后缀 $\max$。具体地，若第 $i$ 棵线段树的节点 $x$ 代表的区间为 $[l,r]$，则其存储的值为 $\max_{\lceil\frac{p}{K}\rceil\in[l,r]\land p\bmod K\geq i-1}{val_p}$。

考虑 dp 从后向前扫的过程，询问就是某棵线段树的区间查询，修改是单点修改。每个点的信息显然只会在一棵线段树上修改一次。

对于另一边的贡献，鉴于扫描方向是从后向前、从上向下，所以这两边的维护过程天然不具备对称性，所以我们选择做完一个分支之后再扫一遍来做修改，一支里的前缀、后缀 $\max$ 是容易维护的。

所以是单 $\log$ 的。

**【code】**

这里使用了末尾插入 ST 表来实现所有功能，做到修改 $O(\log n)$，询问 $O(1)$，常数非常小。

这份代码快到飞起，qoj 上拿到了当之无愧的[最优解](https://qoj.ac/submission/2588694)。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int nr = 1e5 + 10;
const int lr = 21;
const int inf = 2e9;
int lg[nr], n, K, D, H[nr], T[nr], f[nr], val[nr];

struct stlist1
{
	int mx[lr][nr];
	void build()
	{
		for (int i = 1; i <= n; i++) mx[0][i] = -inf;
	}
	void ins(int x, int k)
	{
		mx[0][x] = k;
		for (int i = 1; x + (1 << i) - 1 <= n; i++)
			mx[i][x] = max(mx[i - 1][x], mx[i - 1][x + (1 << i - 1)]);
	}
	int query(int l, int r)
	{
		if (l > n || l > r) return -inf;
		r = min(r, n); 
		int k = lg[r - l + 1];
		return max(mx[k][l], mx[k][r - (1 << k) + 1]);
	}
} st;

struct stlist2
{
	int mx[lr][nr];
	void build()
	{
		for (int i = 1; i <= n; i++) mx[0][i] = -inf;
	}
	void ins(int x, int k)
	{
		mx[0][x] = k;
		for (int i = 1; x + K * ((1 << i) - 1) <= n; i++)
			mx[i][x] = max(mx[i - 1][x], mx[i - 1][x + K * (1 << i - 1)]);
	}
	int query(int x, int cnt)
	{
		if (x > n || cnt <= 0) return -inf;
		int r = x + (cnt - 1) * K, k = lg[cnt];
		return max(mx[k][x], mx[k][r - ((1 << k) - 1) * K]);
	}
} st1, st2;

int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	lg[0] = -1;
	for (int i = 1; i < nr; i++) lg[i] = lg[i >> 1] + 1;
	cin >> n >> K >> D;
	for (int i = 1; i <= n; i++) cin >> H[i];
	for (int i = 1; i < n; i++) cin >> T[i]; 
	st.build(), st1.build(), st2.build();
	for (int k = n / K; k >= 0; k--)
	{
		int L = max(1, k * K), R = min((k + 1) * K - 1, n);
		for (int i = R; i >= L; st.ins(i, f[i] - i / K * D), i--) if (i == n) f[i] = H[i]; else
		{
			int l = i + 1, r = i + T[i], bel = l / K, ber = r / K, v = st.query(l, min(R, r));
			int ll = bel * K, lr = min((bel + 1) * K - 1, n), rl = max(1, ber * K), rr = min((ber + 1) * K - 1, n);
			if (bel > k) v = max({v, st.query(i + K, min(r, i + K)), st.query(l, min(r, i + K - 1)) + D});
			if (ber > k) v = max({v, st.query(rl + i % K, r), st.query(rl, min(r, rl + i % K - 1)) + D});
			v = max(v, st1.query(ll + K + i % K, ber - bel - 1)); if (i % K > 0) v = max(v, st2.query(ll + K + i % K - 1, ber - bel - 1) + D);
			f[i] = H[i] + i / K * D + v;
		}
		for (int i = R, mx = -inf; i >= L; i--) mx = max(mx, f[i] - i / K * D), st1.ins(i, mx);
		for (int i = L, mx = -inf; i <= R; i++) mx = max(mx, f[i] - i / K * D), val[i] = mx;
		for (int i = R; i >= L; i--) st2.ins(i, val[i]);
	}
	cout << f[1] << '\n';
	return 0;
}

```
