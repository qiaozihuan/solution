来一个 goushi 后缀数组做法，写了 3.73K，没办法蒟蒻太菜了不会后缀自动机

令 $s=a+e+b$，其中 $e$ 是特殊字符。建立 $s$ 的后缀数组。令 $n=|s|,m=|a|$，则 $a$ 的后缀对应在 $s$ 上的下标为 $1\sim m$，$b$ 的后缀对应在 $s$ 上的下标为 $m+2\sim n$。

对于每次询问，考虑二分答案，设当前二分到 $mid$。那么此时 $S$ 中 $1\sim P-mid+1$ 的后缀是代表对应在 $a$ 中能匹配到 $b$ 的子串的后缀。此时我们只需要判断是否存在 $x\in [1,P-mid+1]$ 使得 $lcp(T_x,T_{n-S+1})\geq mid$，其中 $T_i$ 为 $s$ 中以下标 $i$ 为开头的后缀。那么对应的满足 $lcp$ 条件的 $s$ 在 height 数组上可以被刻画成一个极大的包含后缀 $n-S+1$ 且最小值大于等于 $mid$ 的极大区间。考虑 ST 表 + 二分求出这个区间，然后运用主席树去判断能否满足条件。注意，由于 height 数组对于 lcp 的特性，我们需要进行两次二分来求出区间。

单次 check 的复杂度为 $O(\log n)$，则总时间复杂度为 $O(n\log^2n)$，空间复杂度为 $O(n\log n)$，可以通过。由于本身就是双 $\log$，所以 SA 单 $\log$ 或双 $\log$ 实现均可。

多测不清空，爆零两行泪。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int N = 1e6 + 10;
int sa[N], rk[N << 1], oldrk[N << 1], w;
il bool cmp(int x, int y)
{
	return rk[x] == rk[y] ? rk[x + w] < rk[y + w] : rk[x] < rk[y];
}
int h[N], n;
char c[N];
il void SA()
{
	for(int i = 1;i <= n;++i) sa[i] = i, rk[i] = c[i];
	for(w = 1;w < n;w <<= 1)
	{
		sort(sa + 1, sa + 1 + n, cmp);
		memcpy(oldrk, rk, sizeof oldrk);
		int j = 0;
		for(int i = 1;i <= n;++i)
		{
			if(oldrk[sa[i]] == oldrk[sa[i - 1]] && oldrk[sa[i] + w] == oldrk[sa[i - 1] + w]) rk[sa[i]] = j;
			else rk[sa[i]] = ++j;
		}
		if(j == n) break;
	}
	for(int i = 1, j = 0;i <= n;++i)
	{
		if(rk[i] == 1) continue;
		if(j) --j;
		while(c[i + j] == c[sa[rk[i] - 1] + j]) ++j;
		h[rk[i]] = j;
	}
}
struct node
{
	int v, lc, rc;
}ST[N * 24], nul;
int root[N], tot;
il int clone(int ind)
{
	ST[++tot] = ST[ind];
	return tot;
}
il void push_up(int ind)
{
	ST[ind].v = ST[ST[ind].lc].v + ST[ST[ind].rc].v;
}
il int upd(int ind, int l, int r, int tl, int tr, int x)
{
	if(!ind) ind = ++tot;
	else ind = clone(ind);
	if(tl <= l && r <= tr)
	{
		ST[ind].v += x;
		return ind;
	}
	int mid = (l + r) >> 1;
	if(tl <= mid) ST[ind].lc = upd(ST[ind].lc, l, mid, tl, tr, x);
	if(tr > mid) ST[ind].rc = upd(ST[ind].rc, mid + 1, r, tl, tr, x);
	push_up(ind);
	return ind;
}
il int ask(int ind, int l, int r, int tl, int tr)
{
	if(!ind) return 0;
	if(tl <= l && r <= tr) return ST[ind].v;
	int mid = (l + r) >> 1;
	if(tl <= mid && tr > mid) return ask(ST[ind].lc, l, mid, tl, tr) + ask(ST[ind].rc, mid + 1, r, tl, tr);
	if(tl <= mid) return ask(ST[ind].lc, l, mid, tl, tr);
	return ask(ST[ind].rc, mid + 1, r, tl, tr);
}
int f[N][31], lg[N], m;
il int ask2(int l, int r)
{
	if(l == r) return 1145141;
	if(l > r) swap(l, r);
	++l;
	int k = lg[r - l + 1];
	return min(f[l][k], f[r - (1 << k) + 1][k]);	
}
il bool chk(int z, int x, int y)
{
	if(!z) return true;
	int l = 1, r = rk[n - y + 1] - 1;
	while(l < r)
	{
		int mid = (l + r) >> 1;
		if(ask2(mid, rk[n - y + 1]) >= z) r = mid;
		else l = mid + 1;
	}
	if(ask2(l, rk[n - y + 1]) >= z)
	{
		int xx = l;
		l = rk[n - y + 1], r = n;
		while(l < r)
		{
			int mid = (l + r + 1) >> 1;
			if(ask2(mid, rk[n - y + 1]) >= z) l = mid;
			else r = mid - 1;	
		}	
		return ask(root[l], 1, n, 1, x - z + 1) > ask(root[xx - 1], 1, n, 1, x - z + 1);
	}
	l = rk[n - y + 1], r = n;
	while(l < r)
	{
		int mid = (l + r + 1) >> 1;
		if(ask2(mid, rk[n - y + 1]) >= z) l = mid;
		else r = mid - 1;
	}
	if(l == rk[n - y + 1] || ask2(l, rk[n - y + 1]) < z) return false;
	return ask(root[l], 1, n, 1, x - z + 1) > ask(root[rk[n - y + 1] - 1], 1, n, 1, x - z + 1);
}
il void solve(int idx)
{
	string s, t;
	int q;
	cin >> s >> t >> q;
	m = s.size();
	s = s + "#" + t;
	n = s.size();
	for(int i = 1;i <= n;++i) c[i] = s[i - 1];
	SA();
	for(int i = 2;i <= n;++i) f[i][0] = h[i], lg[i] = lg[i >> 1] + 1;
	for(int j = 1;j <= lg[n];++j)
		for(int i = 1;i + (1 << j) - 1 <= n;++i)
			f[i][j] = min(f[i][j - 1], f[i + (1 << j - 1)][j - 1]);
//	for(int i = 1;i <= n;++i) cout << h[i] <<" ";
//	cout << "\n===\n";
//	for(int i = 1;i <= n;++i) cout << rk[i] << " ";
//	cout << "\n===\n";
	for(int i = 1;i <= n;++i) root[i] = upd(root[i - 1], 1, n, sa[i], sa[i], 1);
	cout << "Case #" << idx << ": ";
	while(q--)
	{
		int x, y;
		cin >> x >> y;	
		int l = 0, r = min(x, y);
		while(l < r)
		{
			int mid = (l + r + 1) >> 1;
			if(chk(mid, x, y)) l = mid;
			else r = mid - 1;	
		} 
//		cout<<"\n===============================\n";
		cout << l << " ";
	} 
	cout << "\n";
	for(int i = 1;i <= tot;++i) ST[i] = nul;
	for(int i = 1;i <= n;++i) root[i] = 0;
	tot = 0;
	for(int i = 1;i <= n;++i) rk[i] = 0;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t;
	cin >> t;
	for(int i = 1;i <= t;++i) solve(i);
	return 0;
}
```
