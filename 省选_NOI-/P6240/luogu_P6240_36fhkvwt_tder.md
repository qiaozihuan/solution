> You can view the [English version](https://www.luogu.com/article/1dp37kj5/) of this solution.

> 图片托管于 Github，若加载失败请使用加速器。

猫树板子题。

考虑已知 $f_i$ 表示区间 $[l,\text{mid}]$ 中容量为 $i$ 的答案，以及 $g_i$ 表示区间 $[\text{mid}+1,r]$ 中容量为 $i$ 的答案，如何计算出区间 $[l,r]$ 中容量为 $v$ 的答案。不难有直接计算 $\text{merge}(f,g)=\max\{f_i+g_{v-i}\}$ 即可。复杂度 $\mathcal{O}(n)$。

令询问区间为 $[a,b]$。若区间 $[l,r]$ 满足 $l\le a\le\text{mid}\le b\le r$，则答案即为 $\text{merge}(f,g)$。于是问题转化为如何找到这样满足条件的区间。

对于满足 $l\le a\le b\le r$ 的区间 $[l,r]$，我们讨论以下三种情况：

1. 当 $a\le\text{mid}<b$ 时，直接计算答案即可；
2. 当 $a\le b\le\text{mid}$ 时，向下递归区间 $[l,\text{mid}]$；
3. 当 $\text{mid}<a\le b$ 时，向下递归区间 $[\text{mid}+1,r]$。

![type 1](https://raw.githubusercontent.com/tder6/Img/refs/heads/main/Sol/P6240/type%201.png)

![type 2](https://raw.githubusercontent.com/tder6/Img/refs/heads/main/Sol/P6240/type%202.png)

![type 3](https://raw.githubusercontent.com/tder6/Img/refs/heads/main/Sol/P6240/type%203.png)

由于是离线，可以将所有递归到同一个区间的询问一起考虑，需要用的时候再计算 $f,g$ 即可，可以节省空间。复杂度 $\mathcal{O}(v\cdot n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
// #define int long long
#define endl '\n'
const int N = 4e4 + 5, M = 2e2 + 5, Q = 2e5 + 5, V = 2e2;
int n, q, v[N], w[N], ans[Q], f[N][M], g[N][M]; 
struct Node {
	int l, r, t, i;
};
void solve(vector<Node> &p, int l, int r) {
	int m = (l + r) / 2;
	vector<Node> nl, nm, nr;
	for(auto [xl, xr, t, i] : p) 
		if(xl <= m && xr <= m) nl.push_back({xl, xr, t, i}); 
		else if(xl <= m && xr > m) nm.push_back({xl, xr, t, i});
		else if(xl > m && xr > m) nr.push_back({xl, xr, t, i});
		else assert(0);
	if(!nl.empty()) solve(nl, l, m);
	if(!nr.empty()) solve(nr, m + 1, r);
	if(!nm.empty()) {
		for(int j = 0; j <= V; j++) f[m + 1][j] = 0;
		for(int i = m; i >= l; i--) for(int j = 0; j <= V; j++)
			if(j >= v[i]) f[i][j] = max(f[i + 1][j], f[i + 1][j - v[i]] + w[i]);
			else f[i][j] = f[i + 1][j];
		for(int j = 0; j <= V; j++) g[m][j] = 0;
		for(int i = m + 1; i <= r; i++) for(int j = 0; j <= V; j++)
			if(j >= v[i]) g[i][j] = max(g[i - 1][j], g[i - 1][j - v[i]] + w[i]);
			else g[i][j] = g[i - 1][j];
		for(auto [xl, xr, t, i] : nm)
			for(int a = 0, b = t; a <= t; a++, b--)
				ans[i] = max(ans[i], f[xl][a] + g[xr][b]);
	}
}
signed main() {
	cin>>n>>q;
	for(int i = 1; i <= n; i++) cin>>v[i];
	for(int i = 1; i <= n; i++) cin>>w[i];
	vector<Node> p;
	for(int i = 1; i <= q; i++) {
		int l, r, t; cin>>l>>r>>t;
		if(l == r) ans[i] = (t >= v[l] ? w[l] : 0);
		else p.push_back({l, r, t, i});
	}
	solve(p, 1, n);
	for(int i = 1; i <= q; i++) cout<<ans[i]<<endl;
}
```
