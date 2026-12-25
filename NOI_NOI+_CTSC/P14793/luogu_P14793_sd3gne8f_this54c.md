套路题。

首先我们来解决题目中 $P_k$ 在上下文相同时如何分配每个词元的值使得最终值最大。

考虑只有两种类词元，分配到的概率为 $P_a$ 与 $P_b$，出现数量分别为 $x$ 与 $y$。满足 $P_a+P_b=1$。

直接上拉格朗日乘数，发现取得最大值时满足 $\frac{P_a}{x}=\frac{P_b}{y}$，同理可以扩展到有 $n$ 种次元的，设第 $i$ 种词元出现 $t_i$ 次，所有词元共 $t$ 个，那么答案如下。

$$\sum_{i=1}^{n}-t_i \log_2 \frac{t_i}{t}$$

拆掉对数中的分数，发现可以变为更简洁的形式。

$$t \log_2 t - \sum_{i=1}^{n}t_i \log_2 t_i$$

然后考虑如何解决这个问题。批量处理一个字符串中多个字串，可以考虑跑 SA 然后建笛卡尔树。这样，笛卡尔树上的节点计算的值会贡献给 $(height_{fa_i},height_i]$。我们这样贡献的理由就是当前笛卡尔树包含的后缀的 LCP 为 $height_i$，而长度不大于 $height_{fa_i}$ 的后缀一定会在 $fa_i$ 处与更多的后缀计算贡献，所以我们贡献到这里一定考虑了所有相等字串。

发现计算上式时如果暴力枚举所有词元时间复杂度一定炸。但是 $t \log_2 t$ 这一部分可以 $O(1)$ 算，然后后面那部分可以支持 $O(1)$ 修改一个 $t_i$，于是我们在笛卡尔树上 DFS 的过程启发式合并就解决了。

然后我们发现有一个点很难受，就是当一个词元的前缀长度不足 $k$ 时仍然能计算贡献，这部分在上述过程中没有解决。

于是我们考虑到产生这部分贡献的一定是某些长度相等的前缀之间互相有贡献，这部分可以直接按照 $rank$ 排序之后做，然后贡献给所有大于长度的 $k$。因为我们这个过程本质上是枚举所有前缀，时间复杂度均摊仍然是正确的。

实现过程中考虑到一个词元的贡献是一段前缀，于是反转字符串。每一个词元可以直接开一个 map 分配一个序号。

时间复杂度为 $O(n\log^2n)$，瓶颈在于 set 启发式合并，有条件的可以手写线段树合并或者平衡树合并。

```cpp
#include <bits/stdc++.h>
#define N 400010
#define double long double
#define log2 log2l
using namespace std;
int t, l[N], n, mx;
string c;
int s[N], * p = s + 1;
int* a[N];
int m = 300001;
char op[N];
bool f[N];
double ans[N];
map<string, int> mp;
int tot;
namespace SA
{
	int sa[N], x[N], y[N], t[N], cnt, ht[N], rk[N], rs[N], ls[N], st[21][N], lg[N];
	stack<int> stk;
	inline double g(int x) { if (x) return -x * log2(x); return 0; }
	inline void getsa()
	{
		for (int i = 1; i <= n; i++) t[x[i] = s[i]]++;
		for (int i = 1; i <= m; i++) t[i] += t[i - 1];
		for (int i = n; i; i--) sa[t[x[i]]--] = i;
		for (int k = 1; k <= n; k <<= 1)
		{
			cnt = 0;
			for (int i = n - k + 1; i <= n; i++) y[++cnt] = i;
			for (int i = 1; i <= n; i++) if (sa[i] > k) y[++cnt] = sa[i] - k;
			for (int i = 1; i <= m; i++) t[i] = 0;
			for (int i = 1; i <= n; i++) t[x[i]]++;
			for (int i = 1; i <= m; i++) t[i] += t[i - 1];
			for (int i = n; i; i--) sa[t[x[y[i]]]--] = y[i];
			swap(x, y);
			x[sa[1]] = m = 1;
			for (int i = 2; i <= n; i++)
				if (y[sa[i]] == y[sa[i - 1]] && y[sa[i] + k] == y[sa[i - 1] + k]) x[sa[i]] = m;
				else x[sa[i]] = ++m;
			if (m == n) return;
		}
	}
	inline void getht()
	{
		for (int i = 1; i <= n; i++) rk[sa[i]] = i;
		for (int i = 1, k = 0; i <= n; i++)
		{
			if (rk[i] == 1) continue;
			if (k) k--;
			int j = sa[rk[i] - 1];
			while (i + k <= n && j + k <= n && s[i + k] == s[j + k]) k++;
			ht[rk[i]] = k;
		}
	}
	inline void getst()
	{
		lg[0] = -1;
		for (int i = 1; i <= n; i++) lg[i] = lg[i >> 1] + 1, st[0][i] = ht[i];
		for (int i = 1; i <= lg[n]; i++)
			for (int j = 1; j + (1 << i) - 1 <= n; j++)
				st[i][j] = min(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
	}
	inline void getct()
	{
		stk.push(0), ht[0] = -1;
		for (int i = 1; i <= n; i++)
		{
			while (ht[stk.top()] > ht[i]) stk.pop();
			ls[i] = rs[stk.top()], rs[stk.top()] = i;
			stk.push(i);
		}
	}
	inline int lcp(int x, int y)
	{
		if (x == -1 || y == -1) return -1;
		if ((x = rk[x]) > (y = rk[y])) swap(x, y);
		int k = lg[y - x++];
		return min(st[k][x], st[k][y - (1 << k) + 1]);
	}
	inline void ins(map<int, int>& mp, double& val, int& sz, int p) { if (f[p - 1]) mp[s[p - 1]]++, sz++; }
	void dfs(int u, int f, map<int, int>& mp0, double& val0, int& sz0)
	{
		map<int, int> mp1; double val1 = 0;int sz1 = 0;
		if (ls[u]) dfs(ls[u], u, mp0, val0, sz0);
		else if (u != 1) ins(mp0, val0, sz0, sa[u - 1]);
		if (rs[u]) dfs(rs[u], u, mp1, val1, sz1);
		else ins(mp1, val1, sz1, sa[u]);
		if (mp1.size() > mp0.size()) swap(mp1, mp0), swap(val1, val0), swap(sz1, sz0);
		sz0 += sz1;
		for (auto [p, v] : mp1) val0 -= g(mp0[p]), val0 += g(mp0[p] += v);
		ans[ht[f] + 1] += val0 - g(sz0), ans[ht[u] + 1] -= val0 - g(sz0);
	}
	vector<int> v, v1, v2;
	inline void sol(int p)
	{
		sort(v2.begin(), v2.end(), [](int x, int y) {return rk[x] < rk[y]; });
		v2.push_back(-1);
		double val = 0;
		for (int i = 0; i < v2.size() - 1;)
		{
			int j = i + 1;
			while (lcp(v2[i], v2[j]) >= p) j++;
			map<int, int> mp;
			for (int k = i; k < j; k++) mp[s[v2[k] - 1]]++;
			int siz = j - i;
			val -= g(siz);
			for (auto [x, v] : mp) val += g(v);
			i = j;
		}
		ans[p + 1] += val;
	}
	inline void init()
	{
		map<int, int> mp; double val = 0; int sz = 0;
		getsa(); getht(); getct(); getst(); dfs(rs[0], 0, mp, val, sz);
		for (int i = 1; i <= n; i++) if (s[i] > tot) v.push_back(i);
		for (int i = 0; i < mx; i++)
		{
			v2.clear();
			for (int p : v) if (f[p - 1]) v2.push_back(p);
			sol(i);
			v1.clear();
			for (int p : v) if (s[p - 1] <= tot) v1.push_back(p - 1);
			swap(v, v1);
		}
	}
}
inline int gt(string& x)
{
	if (mp[x]) return mp[x];
	else return mp[x] = ++tot;
}
int main()
{
	cin >> t;
	for (int i = 1; i <= t; i++)
	{
		cin >> l[i]; a[i] = p, mx = max(mx, l[i]);
		p += l[i] + 1, n += l[i] + 1;
		s[n] = ++m;
		for (int j = 1; j <= l[i]; j++) cin >> c, s[n - j] = gt(c);
		cin >> op + 1;
		for (int j = 1; j <= l[i]; j++) f[n - j] = op[j] == 'L';
	}
	SA::init();
	for (int i = 0; i < mx; i++) ans[i + 1] += ans[i], printf("%.10Lf\n", ans[i]);
	return 0;
}
```
