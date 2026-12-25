想想我们将如何追忆。
#### 最优化
太过清楚则无法愉悦自己的幻想。

每次直接追忆一个点显然不是最优的，我们肯定要考虑从她的祖宗下来。因为这样可能方便「联想」别的节点，也可能方便完成沿途的其他点。
#### 合法化
过分模糊却又坠入虚无。

如果这条追忆链太长，而我们不想「遗忘」中间的点时，可能会超出“同时记起最多 $k$ 个事件”的限制，我们还要合理的拆成若干连通块。
#### 最优安排
恰到好处的朦胧。

我们将追忆连通块画出来：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ravxpx74.webp)

对于每个连通块，她的代价是根节点的「回想」代价 $r_i$ 与非根节点的「联想」代价 $t_i$。从合法性看，只要满足每个连通块内部合法，那么全局就合法，因为我们处理完一个连通块可以把她们全部「遗忘」了。

什么样的连通块合法呢？一个朴素的猜想是最长链的长度 $\le k$，因为我们回溯的时候可以把事件一个一个「遗忘」。但你发现在「联想」根的最后一个子树时，我们可以把根「遗忘」了。也就是说，对于一个连通块，她合法的充要条件是每个子树至多一条链长度 $>k$。

那么我们可以开始 dp 了。设 $g_u$ 表示 $u$ 子树内合法，不回想也不联想 $u$ 的最小代价，$f_{u,i}$ 表示 $u$ 子树内合法，$u$ 被回想或联想但先不算 $u$ 的代价，子树链长至多为 $i$ 的最小代价。

对于 $g$ 转移，讨论儿子的选中情况，我们有：
$$g_x\gets \min(g_y,f_{y,k}+r_y)$$
对于 $f$ 转移，讨论子树的链的传递，我们有
$$f_{x,i}\gets\min\{g_y,f_{y,k}+r_y,f_{y,i-1}+t_y,f_{y,i}+t_y\}$$
其中最后一项至多一个儿子能选。注意 $i=1$ 时最后两项都是不合法的。

贴代码：
::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010, inf = 2e18;
int T, n, m, k, r[N], t[N], f[N][11], g[N];
vector<int>p[N];
void clear() {
	for(int i = 0; i <= n; i++) {
		g[i] = 0, p[i].clear();
		for(int j = 1; j <= k; j++)
			f[i][j] = 0;
	}
}
void dfs(int x) {
	for(int y : p[x])  dfs(y), g[x] += min(g[y], f[y][k] + r[y]);
	for(int y : p[x]) f[x][1] += min(f[y][k] + r[y], g[y]);
	for(int i = 2; i <= k; i++) {
		int mn = 0;
		for(int y : p[x]) {
			int tmp = min({g[y], f[y][k] + r[y], f[y][i - 1] + t[y]});
			mn = min(mn, f[y][i] + t[y] - tmp);
			f[x][i] += tmp;
		}
		f[x][i] += mn;
		f[x][i] = min(f[x][i - 1], f[x][i]);
	}
}
signed main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> T;
	while(T--) {
		cin >> n >> m >> k;
		for(int i = 1, fa; i <= n; i++) 
			cin >> fa, p[fa].push_back(i);
		for(int i = 1; i <= n; i++) cin >> r[i];
		for(int i = 1; i <= n; i++) cin >> t[i];
		while(m--) {
			int x; cin >> x, g[x] = inf;
		}
		dfs(0);
		cout << g[0] << '\n';
		clear();
	}
	return 0;
}
```
::::
