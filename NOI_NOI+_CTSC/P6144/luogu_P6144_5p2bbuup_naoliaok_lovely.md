###### 各位大佬的题解结论来的有点快，蒟蒻看不太懂，于是决定在自己折腾大半天后自己写一篇...

# 次方和
看到 $k$ 次方之和，显然是套路，需要用到**二项式定理**存储下 $0\sim k$ 每个次方之和。这里不多叙述。

# DP 推导
首先按照左端点把线段进行排序（这也算是套路了）。  

手搓样例，于是发现所谓的“复杂度”与之前选择线段的右端点有关。定义状态 $f_i$ 表示右端点为 $i$ 的所有选法，对应的次方和。考虑新加入一条 $[l,r] $ 的线段：

- 之前的右端点 $\in[1,l-1]$，那么设之前的复杂度为 $w$，则 $f_i$ 要加上 $(w+1)^k$。
- 之前的右端点 $\in[l,r]$，则 $f_i$ 要加上 $w^k$。
- 之前的右端点 $\in[r+1,2n]$，则 $f_{r+1\sim2n}$ 要乘一个 $2$（是否选择当前线段）。

于是一个 $O(n^2)$ 的暴力就写完了，期望得分 $50pts$。

# 线段树优化
上述操作均为区间操作，可以使用线段树优化。

# Code
```
#include<bits/stdc++.h>
using namespace std;
#define LL long long
#define PII pair<int, int>

const int N = 2e5 + 10, mod = 1e9 + 7;
int n, m;
PII seg[N];
struct tree
{
	int l, r;
	LL sum[20];
	int lazy = 1;
}a[N * 4];

int c[30][30];
void init(int n)
{
	for(int i = 0; i <= n; i++)
	{
		c[i][0] = 1;
		for(int j = 1; j <= i; j++) c[i][j] = (c[i - 1][j] + c[i - 1][j - 1]) % mod;
	}
}

void pushup(tree &a, tree &x, tree &y)
{
	for(int i = 0; i <= m; i++) a.sum[i] = (x.sum[i] + y.sum[i]) % mod;
}
void pushup(int p)
{
	pushup(a[p], a[p << 1], a[p << 1 | 1]);
}
void pushdown(int p)
{
	for(int i = 0; i <= m; i++) a[p << 1].sum[i] = a[p << 1].sum[i] * a[p].lazy % mod;
	for(int i = 0; i <= m; i++) a[p << 1 | 1].sum[i] = a[p << 1 | 1].sum[i] * a[p].lazy % mod;
	a[p << 1].lazy = 1ll * a[p << 1].lazy * a[p].lazy % mod, a[p << 1 | 1].lazy = 1ll * a[p << 1 | 1].lazy * a[p].lazy % mod, a[p].lazy = 1;
}

void maketree(int p, int l, int r)
{
	a[p].l = l, a[p].r = r;
	if(l != r)
	{
		int mid = l + r >> 1;
		maketree(p << 1, l, mid);
		maketree(p << 1 | 1, mid + 1, r);
	}
}

void modify(int p, int l, int r)
{
	if(l <= a[p].l && a[p].r <= r)
	{
		for(int i = 0; i <= m; i++) a[p].sum[i] = a[p].sum[i] * 2 % mod;
		a[p].lazy = a[p].lazy * 2 % mod;
		return;
	}
	
	pushdown(p);
	int mid = a[p].l + a[p].r >> 1;
	if(l <= mid) modify(p << 1, l, r);
	if(r > mid) modify(p << 1 | 1, l, r);
	pushup(p);
}

void modify(int p, int x, tree &d)
{
	if(a[p].l == a[p].r)
	{
		for(int i = 0; i <= m; i++) a[p].sum[i] = (a[p].sum[i] + d.sum[i]) % mod;
		return;
	}
	
	pushdown(p);
	int mid = a[p].l + a[p].r >> 1;
	if(x <= mid) modify(p << 1, x, d);
	else modify(p << 1 | 1, x, d);
	pushup(p);
}

tree getans(int p, int l, int r)
{
	if(l <= a[p].l && a[p].r <= r)
		return a[p];
	
	pushdown(p);
	int mid = a[p].l + a[p].r >> 1;
	if(r <= mid) return getans(p << 1, l, r);
	if(l > mid) return getans(p << 1 | 1, l, r);
	tree ans, x = getans(p << 1, l, r), y = getans(p << 1 | 1, l, r);
	pushup(ans, x, y);
	return ans;
}

int main()
{
	init(20);
	
	cin >> n >> m;
	for(int i = 1; i <= n; i++) scanf("%d%d", &seg[i].first, &seg[i].second);
	sort(seg + 1, seg + n + 1);
	maketree(1, 1, 2 * n);
	
	for(int i = 1; i <= n; i++)
	{
		tree ans = getans(1, seg[i].first, seg[i].second);
		modify(1, seg[i].second, ans);
		if(seg[i].second != 2 * n) modify(1, seg[i].second + 1, 2 * n);
		memset(ans.sum, 0, sizeof(ans.sum));
		if(seg[i].first != 1) ans = getans(1, 1, seg[i].first - 1);
		for(int j = m; j >= 0; j--)
		{
			for(int k = j - 1; k >= 0; k--)
				ans.sum[j] = (ans.sum[j] + c[j][k] * ans.sum[k]) % mod;
			ans.sum[j] = (ans.sum[j] + 1) % mod;
		}
		modify(1, seg[i].second, ans);
	}
	
	cout << a[1].sum[m] << endl;
	return 0;
}
```
