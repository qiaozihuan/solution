我们最终一定从 $x, y$ 分别走不降的路径跳到两个值相同的点 $u, v$，然后再从 $u$ 走到 $v$。

继续观察，我们发现最后跳到的高度只可能是 $[x, y]$ 中的最大值，或者 $x$ 左边第一个比 $mx$ 大的，或者 $y$ 右边第一个比 $mx$ 大的。

记 $f(x, d)$ 表示从 $x$ 出发，总共走 $d$ 步能跳到的最左边的点。那么我们找到最小的 $d$ 使得 $val(f(x, d)) = h$，这个点就是暴力做法中那个点集中较小的点。

同理记 $g(x, d)$ 表示最右边的那个点。

考虑如果一个元素能被 $x$ 在 $(d+1)$ 步到达，那么它最后一步一定从 $f(x, d)$ 或 $g(x, d)$ 出发。证明可以分讨一些情况。

因此我们只关心能到达的左右端点。

这两种信息可以倍增维护。互相转移即可，做起来是简单的。



查询的时候，我们先从 $x$ 跳尽可能多的步数，使得当前步数下 $x$ 不可能走到 $y$ 以右，那么现在要么跳到了中间最大值 $M$，要么跳到了 $x$ 左侧第一个大于最大值的位置。记停下的时候，$x$ 可能的最靠右的位置为 $p$。容易发现这个点一定是最优解中两部分相接的那个位置。

不管 $p$ 取到什么，我们从 $y$ 出发跳步数，直到当前步数下 $y$ 不可能走到 $p$ 或者它左侧。这时候停下。

- 如果 $p$ 是中间最大值 $M$：如果 $y$ 跳到中间，它下一步一定可以跳到 $p$；否则 $y$ 跳到右侧第一个大于最大值的位置，它下一步同样可以跳到 $p$。

- 当 $p$ 是 $x$ 左侧第一个大于最大值的位置时：$y$ 一定跳到 $p$ 右边的第一个值为 $M$ 的位置，不然还能接着跳。这时候下一步同样可以跳到 $p$。

关于为什么这样是对的：上面的讨论其实已经说明了，$p$ 就是我们最优解中那个两部分相接的位置。那么对 $y$ 而言，它跳的时候就只需要尽快和第一部分接上即可。上面的所有分讨其实都是在干这样的事情。

实际上这个实现非常巧妙，没有什么奇怪的细节。


```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;
int n, q, k, a[N], x, y;
int F[21][N], G[21][N];
stack<int> stk;

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> k >> q;
	for(int i = 1; i <= n; i++) cin >> a[i];
	memset(F, 0x3f, sizeof F);
	memset(G, 0, sizeof G);
	
	while(!stk.empty()) stk.pop();
	for(int i = 1; i <= n; i++)
	{
		while(!stk.empty() && a[i] > a[stk.top()]) stk.pop();
		if(!stk.empty())
		{
			int j = stk.top();
			F[0][i] = j;
		}
		stk.push(i);
	}
	
	while(!stk.empty()) stk.pop();
	for(int i = n; i >= 1; i--)
	{
		while(!stk.empty() && a[i] > a[stk.top()]) stk.pop();
		if(!stk.empty())
		{
			int j = stk.top();
			G[0][i] = j;
		}
		stk.push(i);
	}
	
	F[0][1] = 1;
	G[0][n] = n;
	
	for(int j = 1; j <= 20; j++)
	for(int i = 1; i <= n; i++)
	{
		if(1 <= F[j - 1][i] && F[j - 1][i] <= n)
		{
			F[j][i] = min(F[j][i], F[j - 1][F[j - 1][i]]);
			G[j][i] = max(G[j][i], G[j - 1][F[j - 1][i]]);
		}
		if(1 <= G[j - 1][i] && G[j - 1][i] <= n)
		{
			F[j][i] = min(F[j][i], F[j - 1][G[j - 1][i]]);
			G[j][i] = max(G[j][i], G[j - 1][G[j - 1][i]]);
		}
	}
	

	while(q--)
	{
		cin >> x >> y;
		if(x == y) {cout << 0 << '\n'; continue;}
		if(x > y) swap(x, y);
		
		int res = 0;
		int L = x, R = x;
		for(int j = 20; j >= 0; j--)	
		{
			int nl = min(F[j][L], F[j][R]);
			int nr = max(G[j][L], G[j][R]);
			if(nl < 1 || nl > n || nr < 1 || nr > n) continue;
			if(nr < y) L = nl, R = nr, res += 1 << j;
		}
		
		int p = R;
		
		L = y, R = y;
		for(int j = 20; j >= 0; j--)	
		{
			int nl = min(F[j][L], F[j][R]);
			int nr = max(G[j][L], G[j][R]);
			if(nl < 1 || nl > n || nr < 1 || nr > n) continue;
			if(nl > p) L = nl, R = nr, res += 1 << j;
		}
	
		cout << res << '\n';
	}
	return 0;
}
```

---

考场上的思维路径是，对图做了一点转化，每个点向它左/右侧第一个严格大于它的点连边。然后我们发现从一个点开始沿这种边往上跳，每个高度对应的点集大小都不超过 $2$。

但是这样一来边权不是 $1$，就导致倍增写的特别大，而且很难合并信息。

以后做 DS 题想到做法之后还是冷静一下，别啥大份都吃。
