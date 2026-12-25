## Problem

> 给定三个序列 $A_{0,i},A_{1,i},A_{2,i}(A_{j,i}<A_{j+1,i})$，你需要选择两个不同的长度为 $r$ 的区间，使得 $w$ 是所有情况中第 $k$ 小的。定义 $w(S,T)=\sum a 
_{[i\in S]+[i\in T],i}$。

## Solution

首先有两个 trick：

* 分情况讨论的一般做法，是统计符合要求的方案个数比较简单，分情况统计即可。  
* 多个关联量（tuple）要做统计等操作时，可以前缀和等优化，去掉成二维统计。  

这里把 $A_{0,i}$ 拆出来，最后让答案加上 $\sum A_{j,i}$ 即可。  
于是变成了两个序列，$A'_{0,i}$ 和 $A'_{1,i}$。  
考虑二分答案。  
于是就变成了一个统计符合条件方案的题。  
即给定 $x$，选取两个区间，要求交集的部分的 $A'_{1,i}$ 之和加其他在集合内部分的 $A'_{0,i}$ 之和小于等于 $x$ 的选取方案数。  
接下来分情况讨论：

不妨设 $S$ 为 $[s,s+r-1]$，$T$ 为 $[t,t+r-1]$。
* $S$ 与 $T$ 无交，答案即为 $\sum A'_{0,i \in S}+\sum A'_{0,i \in T}$，也即 $A'_{0,s\sim s+r-1}$ 与 $A'_{1, t\sim t+r-1}$ 之和。设 $f_i$ 为 $A'_{0,i\sim i+r-1}$ 之和（用前缀和处理即可），答案即为 $f_s+f_t$。
* $S$ 与 $T$ 有交，答案即为 $\sum A'_{0,s\sim t-1}+\sum A'_{1,t\sim s+r-1}+\sum A'_{0,s+r\sim t+r-1}$。预处理出 $s_1$ 为 $A'_{0,i}$ 的前缀和，$s_2$ 为 $A'_{1,i}$ 的前缀和，则答案为 $(s_{1,t-1}-s_{2,t-1}+s_{1,t+r-1})-(s_{1,s+r-1}+s_{1,s-1}-s_{2,s+r-1})$。再设 $g_{1,i}$ 为 $s_{1,i-1}-s_{2,i-1}+s_{1,i+r-1}$，$g_{2,i}$ 为 $-(s_{1,i+r-1}+s_{1,i-1}-s_{2,i+r-1})$，则答案为 $g_{1,t}+g_{2,s}$。

于是对于这两种情况，都可以用双指针加树状数组解决。  
但是注意到数组并不单调，所以我们需要记录下标后排序，然后单调做，树状数组维护每个位置之前的符合要求 $s$ 个数即可。   
第一种情况的 $S$ 与 $T$ 对应的都是 $f$，而第二种情况 $S$ 对应 $g_2$，$T$ 对应 $g_1$。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 30010;

int n, r, k;
struct Data
{
	int a, b, c;
} q[N];
struct New_data
{
	int a, b;
} p[N];
struct NEEEE
{
	int v, id;
	bool operator < (const NEEEE &W) const
	{
		return v < W.v;
	}
} p1[N], p2[N], p3[N];
int s1[N], s2[N], f1[N], g1[N], g2[N];
struct Tree
{
	int tr[N];
	void init() { memset(tr, 0, sizeof tr); }
	void add(int x, int v) { for (int i = x; i < N; i += (i & -i)) tr[i] += v; }
	int query(int x) { int res = 0; for (int i = x; i > 0; i -= (i & -i)) res += tr[i]; return res; }
} T;

int check(int x)
{
	// p1[s+r-1]-p1[s-1]
	int cnt = 0;
	T.init();
	for (int t = n - r + 1, s = 1; t; t -- )
	{
		while (s + r - 1 <= n && p1[s].v + p1[t].v <= x) T.add(p1[s].id, 1), s ++ ;
		cnt += T.query(p1[t].id - r);
	}
	T.init();
	for (int t = n - r + 1, s = 1; t; t -- )
	{
		while (s + r - 1 <= n && p3[s].v + p2[t].v <= x) T.add(p3[s].id, 1), s ++ ;
		cnt += T.query(p2[t].id - 1) - T.query(p2[t].id - r);
	}
	return cnt;
}

signed main()
{
	cin >> n >> r >> k;
	for (int i = 1; i <= n; i ++ ) cin >> q[i].a;
	for (int i = 1; i <= n; i ++ ) cin >> q[i].b;
	for (int i = 1; i <= n; i ++ ) cin >> q[i].c;
	
	int s = 0;
	for (int i = 1; i <= n; i ++ ) 
		s += q[i].a, p[i].a = q[i].b - q[i].a, p[i].b = q[i].c - q[i].a;
	for (int i = 1; i <= n; i ++ )
	{
		s1[i] = s1[i - 1] + p[i].a; 
		s2[i] = s2[i - 1] + p[i].b;
		if (i - r >= 0) 
		{
			f1[i - r + 1] = s1[i] - s1[i - r];
			// p1[s~t-1]+p2[t~s+r-1]+p1[s+r~t+r-1]
			// (s1[t-1]-s2[t-1]+s1[t+r-1])-(s1[s+r-1]+s1[s-1]-s2[s+r-1])
			g1[i - r + 1] = s1[i - r] - s2[i - r] + s1[i];
			g2[i - r + 1] = -(s1[i] + s1[i - r] - s2[i]);
		}
	}
	for (int i = 1; i <= n; i ++ )
		p1[i] = {f1[i], i}, p2[i] = {g1[i], i}, p3[i] = {g2[i], i};
	sort(p1 + 1, p1 + 1 + n - r + 1);
	sort(p2 + 1, p2 + 1 + n - r + 1);
	sort(p3 + 1, p3 + 1 + n - r + 1);
	int l = 0, R = 1e18, res = 0;
	while (l <= R)
	{
		int mid = l + R >> 1;
		if (check(mid) >= k) R = mid - 1, res = mid;
		else l = mid + 1;
	} 
	
	cout << res + s << '\n';
	
	return 0;
}
```
