更简单的分讨？

将 $x,y$ 两点合为一点，问题为求基环树最短哈密尔顿路径。以下将环上的点作为根，将基环树划分为森林。端点即最终路径起止点。

对最终走过的路径形态分讨：

- 树

  答案为 $2(n-2)-D$，$D$ 为删除一条边后最大直径。

  若两端点在同一棵树，则取树直径即可；否则取两棵树树高之和加上两根环上最大距离。
- 图

  答案为 $2(n-1)-d-D'$，$d$ 为环长，$D'$ 为最多能省下的距离。

  若两端点在同一棵树，依旧取树直径即可（最终路径形如绕环一圈，在每个根处 dfs）；否则取两树树高减两根环上最小距离（最终路径形如自叶子 dfs，到根后开始绕环，除了另一个叶子所在树均 dfs 一遍，再绕到另一个叶子所在树 dfs）。

::::success[Code]
```cpp
constexpr int maxn = 5e5 + 5;
int T, ans, n, x, y, idx, id[maxn], f[maxn], h[maxn];
bool vis[maxn];
vector<int> g[maxn];
int main()
{
	read(T);
	while(T--)
	{
		read(n, x, y);
		fill(vis + 1, vis + 1 + n, 0);
		for(int i = 1; i <= n; i++) g[i].clear();
		for(int i = 1, u, v; i < n; i++) read(u, v),
			g[u].push_back(v), g[v].push_back(u);
		f[id[idx = 1] = x] = 0;
		for(int i = 1; i <= n; i++)
		{
			int now = id[i];
			for(int j : g[now]) if(j != f[now])
				f[id[++idx] = j] = now;
		}
		vector<int> path;
		for(int i = y; i != x; i = f[i]) path.push_back(i), vis[i] = 1;
		vis[x] = 1;
		int D = 0;
		for(int i = n; i; i--)
		{
			int now = id[i];
			int mx = 0, nmx = 0;
			for(int j : g[now]) if(j != f[now] && !vis[j])
			{
				int H = h[j] + 1;
				if(H >= mx) nmx = mx, mx = H;
				else if(H > nmx) nmx = H;
			}
			h[now] = mx;
			D = max(D, mx + nmx);
		}
		chmax(D, h[x] + h[y]);// 断了一条边，s,t 在环上同一点
		vector<int> nh;
		for(int i : path) nh.push_back(h[i]);
		chmax(nh[0], h[x]);
		int mx = -1e9, mxx = -1e9, D0 = D;
		for(int i = 0; i < nh.size(); i++)// 断了一条边，s,t 在环上不同点
		{
			// nh[j]+nh[i]+max(i-j,j+n-i)
			chmax(D, nh[i] + i + mx);
			chmax(D, nh[i] + (int) nh.size() - i + mxx);
			chmax(D0, nh[i] - i + mxx);
			chmax(D0, nh[i] + i + mx - (int) nh.size());
			chmax(mx, nh[i] - i);
			chmax(mxx, nh[i] + i);
		}
		// printf("%d %d\n", D, D0);
		// n'=n-1 !!!
		ans = min(2 * (n - 2) - D, 2 * (n - 1) - (int) nh.size() - D0);
		printf("%d\n", ans);
	}
	return 0;
}
```
::::
