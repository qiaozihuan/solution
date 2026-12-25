观前须知：这是一篇静态 SATT 的题解，融合了一些其他题解的思路和我对 SATT 的理解。对于静态 SATT 的学习可以去看这篇[动态 DP 题解](https://www.luogu.com.cn/article/42ajqoux)。

定义：$dp_i$ 为学完第 $i$ 部作品的期望时间，$fail_i$ 为学第 $i$ 部作品失败后从哪里重新开始学。

很显然，对于 $dp_i$ 的值，我们分为转移成功跟转移失败两种情况进行转移。由于其他题解讲的很清楚了，这里直接给出式子不多赘叙。

$dp_i = \frac{1}{P_i} + \frac{1 - P_i}{P_i} \sum_{fail_i \le j < i} dp_j$

然后不难发现 $[fail_i,i]$ 之间要么包含，要么不交，这不难让我们想到树上的 dfn 序，对于每个子树管辖范围也有类似性质，那我们不妨直接按照这个区间建树进行转移。特别的，为了方便统计，我们把这个森林的所有根节点全部连到一个大根节点上，最后统计大根节点的值即可。

重新定义 $f_i$ 为子树内所有 $dp_i$ 值的和，有转移如下：

$f_i = \frac{1}{P_i} + \frac{1}{P_i} \sum_{j \in son(i)} f_j$

到这里其他题解就直接用树剖或全局平衡二叉树开始 ddp 了，但是我们如果用静态 SATT 去解决，会发现维护起来非常简单。

这里使用基于重量平衡的静态 SATT，所以保证在所有 Rake 操作上界点公共，所有 Compress 操作一个下界点与另一个上界点公共。

我们定义：$u_i$ 为第 $i$ 个簇的上界点，$val_i$ 为所有属于第 $i$ 个簇内部点对于 $\sum_{j \in son(u_i)} f_j$ 的贡献和，$len_i$ 为从第 $i$ 个簇的下界点到上界点（不包括上界点）的所有点的 $\frac{1}{P_i}$ 的乘积。

对于 Compress A and B to C 的操作，存在转移：

$val_C = val_A + len_A \times val_B$

$len_C = len_A \times len_B$

对于 Rake A and B to C 的操作，存在转移：

$val_C = val_A + val_B$

$len_C = len_A$

而初始时仅包含 $i$ 与 $fa_i$ 的簇，显然有：

$val_i = len_i = \frac{1}{P_i}$

具体可以自行画图理解。至此，我们在输出答案的时候直接输出 SATT 的根部节点的 $val$ 值即可。

```cpp
#include <bits/stdc++.h>
#define N 200010
#define mod 1000000007
#define int long long
using namespace std;
inline int qp(int b, int p)
{
	int res = 1;
	for (; p; p >>= 1, b = b * b % mod)
		if (p & 1)
			res = res * b % mod;
	return res;
}
int n, m, k;
int a[N], pre[N];
vector<int> nxt[N];
int son[N];
int val[N], len[N], op[N], ls[N], rs[N], fa[N], siz[N], cnt;
namespace INIT
{
	int l[N], r[N], siz[N];
	vector<int> cz[N];
	set<int> st;
	void dfs(const int& u)
	{
		int p = u - 1; siz[u] = 1;
		while (p >= pre[u])
		{
			nxt[u].push_back(p), dfs(p);
			siz[u] += siz[p];
			if (siz[p] > siz[son[u]]) son[u] = p;
			val[p] = len[p] = a[p];
			p = pre[p] - 1;
		}
	}
	inline void init()
	{
		for (int i = 1; i <= m; i++) cz[r[i]].push_back(l[i]);
		st.insert(0);
		for (int i = n; i; i--)
		{
			for (const int& v : cz[i]) st.insert(v);
			pre[i] = *--st.lower_bound(i) + 1;
		}
		pre[n + 1] = 1;
		dfs(n + 1);
	}
}
inline void upda(const int& x)
{
	siz[x] = siz[ls[x]] + siz[rs[x]];
	if (op[x]) val[x] = (val[ls[x]] + len[ls[x]] * val[rs[x]]) % mod, len[x] = len[ls[x]] * len[rs[x]] % mod;
	else val[x] = (val[ls[x]] + val[rs[x]]) % mod, len[x] = len[ls[x]];
}
inline int merg(const int& x, const int& y, const int& p)
{
	cnt++;
	fa[x] = fa[y] = cnt;
	ls[cnt] = x, rs[cnt] = y;
	op[cnt] = p;
	upda(cnt);
	return cnt;
}
int build(vector<int>& ps, const int& l, const int& r, const int& op)
{
	if (l == r) return ps[l];
	int mid = r - 1, sum = 0, nw = 0;
	for (int i = l; i <= r; i++) sum += siz[ps[i]];
	for (int i = l; i < r; i++) if ((nw += siz[ps[i]]) * 2 >= sum) { mid = i; break; }
	return merg(build(ps, l, mid, op), build(ps, mid + 1, r, op), op);
}
int dfs(const int& u)
{
	vector<int> wts;
	if (u <= n) wts.push_back(u);
	for (int x = u; son[x]; x = son[x])
	{
		vector<int> lts;
		for (const int& v : nxt[x])
			if (v != son[x])
				lts.push_back(dfs(v));
		if (lts.empty()) wts.push_back(son[x]);
		else wts.push_back(merg(son[x], build(lts, 0, lts.size() - 1, 0), 0));
	}
	return build(wts, 0, wts.size() - 1, 1);
}
void modify(const int& u, const int& v)
{
	val[u] = len[u] = v;
	for (int f = fa[u]; f; f = fa[f]) upda(f);
}
signed main()
{
	cin >> n >> m >> k; cnt = n;
	static int u, v;
	for (int i = 1; i <= n; i++) cin >> u >> v, a[i] = v * qp(u, mod - 2) % mod, siz[i] = 1;
	for (int i = 1; i <= m; i++) cin >> INIT::l[i] >> INIT::r[i];
	INIT::init();
	static int op, x;
	int rot = dfs(n + 1);
	while (k--)
	{
		cin >> op;
		if (op == 2) cout << val[rot] << '\n';
		else cin >> x >> u >> v, modify(x, v * qp(u, mod - 2) % mod);
	}
	return 0;
}
```
