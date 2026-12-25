## 思路
首先找到区间 $[l,r]$ 的最大值，水面一定不会高于它。也就是说，其所在位置 $x$ 一定将两边的水隔开，我们可以对 $x$ 的两边分别求解。先考虑 $<x$ 的一部分：  

考虑将柱子 $x$ 开始倒水，则被水淹后从左到右高度单调不下降，并且水面与左边的柱子齐平。由此可以反推出与其右边水面齐平的柱子恰好构成这个序列中的单调不下降的单调栈。

![](https://cdn.luogu.com.cn/upload/image_hosting/s64ih2t8.png)

我们取出在单调栈中相邻的两个位置 $i$ 和 $j$（钦定 $i<j$）。则恰好有一潭水对于 $(i,j)$ 的每个位置，水面高度都为 $H_i$。可以得到这一部分的贡献为 $\sum_{k=i+1}^{j-1}H_i-H_k$。所有贡献的和的即为 $x$ 左边的积水的面积。  

由此可以得到：对于一个柱子 $y$，它在区间 $[l,x]$ 中有贡献，当且仅当 $y$ 在单调栈中。记 $r_i=\min\{j|j>i\land a_j\ge a_i\}$，$sum_i=\sum_{j=1}^i H_j$，则 $y$ 会产生 $(r_y-y)H_y-(sum_{r_y}-sum_y)$ 的贡献。怎么求？显然 $l$ 在单调栈中，然后 $r_l$ 也一定在单调栈中，$r_{r_l}$ 也在单调栈中……其他的一定不会在单调栈中。因此可以倍增求和。

显然对于 $>x$ 的一部分是对称的。
## 代码
实际实现上不需要再找最大值了。因为倍增到最后一定是最大值的位置。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long
template <typename T> void chmax(T &x, T y) { if(y > x) x = y; }
template <typename T> void chmin(T &x, T y) { if(y < x) x = y; }
#define fer(i, a, b, args...) for(int i = (a), ##args; i <= (b); i ++)
#define fel(i, a, b, args...) for(int i = (a), ##args; i >= (b); i --)
const int N = 5e5 + 10;
#define fi first
#define se second
int n; 
pair<int, LL> nxt[N][20], pre[N][20]; 
LL sum[N]; 
void init(vector <int> a) {
	n = a.size(); 
	vector <int> g; 
	fer(i, 1, n) sum[i] = sum[i - 1] + a[i - 1]; 
	fer(j, 0, 19) nxt[n + 1][j] = {n + 1, 0}; 
	fel(i, n, 1) {
		while(!g.empty() && a[g.back() - 1] < a[i - 1])
			g.pop_back(); 
		if(!g.empty()) {
			nxt[i][0].fi = g.back(); 
			nxt[i][0].se = -(sum[g.back() - 1] - sum[i]) + 1ll * (g.back() - i - 1) * a[i - 1]; 
		} else nxt[i][0] = {n + 1, 0}; 
		g.push_back(i); 	
	}
	g.clear(); 
	fer(i, 1, n) {
		while(!g.empty() && a[g.back() - 1] < a[i - 1])
			g.pop_back(); 
		if(!g.empty()) {
			pre[i][0].fi = g.back(); 
			pre[i][0].se = -(sum[i] - sum[g.back()]) + 1ll * (i - g.back()) * a[i - 1]; 
		} else pre[i][0] = {0, 0}; 
		g.push_back(i); 
	}
	fer(j, 1, 19) {
		fer(i, 1, n) {
			nxt[i][j].fi = nxt[nxt[i][j - 1].fi][j - 1].fi; 
			nxt[i][j].se = nxt[i][j - 1].se + nxt[nxt[i][j - 1].fi][j - 1].se; 
			pre[i][j].fi = pre[pre[i][j - 1].fi][j - 1].fi; 
			pre[i][j].se = pre[i][j - 1].se + pre[pre[i][j - 1].fi][j - 1].se; 
		}
	}
}
LL query(int l, int r) {
	LL ans = 0; 
	int x = l; 
	fel(i, 19, 0) {
		if(nxt[x][i].fi <= r) {
			ans += nxt[x][i].se; 
			x = nxt[x][i].fi; 
		}
	}
	l = x; 
	x = r; 
	fel(i, 19, 0) {
		if(pre[x][i].fi >= l) {
			ans += pre[x][i].se; 
			x = pre[x][i].fi; 
		}
	}
	return ans; 
}
```
