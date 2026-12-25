### [$\texttt{P9527 [JOISC 2022] 洒水器}$](https://www.luogu.com.cn/problem/P9527)

首先，直接思考正解比较困难，那我们不妨从特殊性质开始考虑。我们发现，对于 $d\le1$ 的情况是好做的，可以直接把他的父节点，和它的儿子们以及自己打上标记。但是如果是个菊花图的话，时间复杂度可能达到 $\mathcal{O(nq)}$，直接 TLE。

我们不妨继续思考一下，发现 $d\le40$。容易发现一个点只有一个父节点，而它的儿子可能有很多个，那么我们是否可以将标记打给父亲。定义 $tag_{u,d}$ 表示在以 $u$ 为根的子树中距离 $\le d$ 的标记，我们每次往祖先打标记，查询时直接暴力查询你的祖先们的标记，最后累乘即可得到答案。

接下来考虑打标记，对于一次操作 $u,d,w$，我们令 $fat$ 表示 $u$ 的祖先，如何将 $tag_{u,d}$ 传递给 $fat$ 呢？容易得到：$tag_{fat,d-dis(u,fat)}$ 是需要打标记的，其中 $dis(u,fat)$ 表示 $u\to fat$ 的距离。

然而，直接打标记会有重复的标记，那我们是否可以消除标记？形式化的说，令 $fat$ 有一个儿子 $v$ 且 $u$ 在 $v$ 的子树中，对于 $tag_{v,d-dis(u,fat)-1}$ 除以 $w$ 即可。**因为 $v\in fat.son$，而且 $v$ 肯定也是 $u$ 的一个祖先，所以 $v$ 会被算两次。** 而 $tag_{v,d-dis(u,fat)-1}$ 也就是 $tag_{v,d-dis(u,v)-2}$。

但是问题来了，学过数论的都知道，一个数在模意义下可能没有逆元。对于一次操作，对 $v$ 的影响为 $tag_{v,d-dis(u,v)}$ 乘 $w$，$tag_{v,d-dis(u,v)-2}$ 除以 $w$。那我们就**换个定义**，改 $tag_{u,d}$ 为以 $u$ 为根的子树中距离 $=d$ 的标记，于是上文操作的 $tag_{v,d-dis(u,v)-2}$ 除以 $w$ 会与 $tag_{v,d-dis(u,v)}$ 的乘 $w$ 抵消，只剩下 $tag_{v,d-dis(u,v)}$ 和 $tag_{v,d-dis(u,v)-1}$ 乘 $w$ 的操作。这样的时间复杂度为 $\mathcal{O(qd+n)}$。

**注意：** 不开 $\texttt{long long}$ 见祖宗。

```cpp
#include <iostream>
#include <vector>
#define ll long long
#define pb push_back
#define ull unsigned long long
#define rep(i, j, k) for(int i = j; i <= k; i++)
#define rop(i, j, k) for(int i = j; i >= k; i--)
using namespace std;
const int N = 2e5 + 5;
int n, m, l, h[N], fa[N];
ll tag[N][45];
vector<int> g[N];
inline void dfs(int u, int fat)
{
	fa[u] = fat;
	rep(i, 0, g[u].size() - 1){
		int v = g[u][i];
		if(v == fat) continue;
		dfs(v, u);
	}
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> l;
	rep(i, 1, n - 1){
		int u, v;
		cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	rep(i, 1, n) cin >> h[i];
	rep(i, 1, n) rep(j, 0, 40) tag[i][j] = 1;
	dfs(1, 0);
	cin >> m;
	rep(i, 1, m){
		int t, x, d, w;
		cin >> t >> x;
		if(t == 1){
			cin >> d >> w;
			while(d >= 0 && x){
				if(x > 1) tag[x][d] = tag[x][d] * w % l, tag[x][d - 1] = tag[x][d - 1] * w % l;
				else{
					rep(j, 0, d) tag[x][j] = tag[x][j] * w % l;
					break;
				} 
				d--;
				x = fa[x];
			}
		}
		else{
			ll res = h[x];
			rep(j, 0, 40){
				if(!x) break;
				res *= tag[x][j];
				res %= l;
				x = fa[x];
			}
			cout << res << "\n";
		}
	}
	return 0;
}
```
