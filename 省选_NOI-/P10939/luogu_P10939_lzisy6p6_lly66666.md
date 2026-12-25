这是一道二分图最大独立集的问题。

我们可以先把所有地方的马能到达的地方连边，这时候就构成了一个二分图，因为我们要让所有马互不吃掉，那么每条边的两个点最多只能放一匹马，所以只能在图里相连的两个点中选一个，求最多能选几个点。

这时候问题就被转换成求二分图最大独立集的问题了。

然后跑一遍匈牙利算法就可以了。

附上代码：


```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> g[100005];
bool vis[105][105], col[100005];
int cp[100005], n, m, k, xnum, ynum, ans;
int dx[] = {-1, -2, -2, -1, 1, 2, 2, 1};
int dy[] = {-2, -1, 1, 2, -2, -1, 1, 2};
int id(int x, int y) {return (x - 1) * m + y;}
bool dfs(int x) {
	for(int i = 0; i < g[x].size(); i ++) {
		int v = g[x][i];
		if(!col[v]) {
			col[v] = true;
			if(!cp[v] || dfs(cp[v])) {
				cp[v] = x;
				return true;
			} 
		}
	}
	return false;
}
int main() {
	memset(vis, false, sizeof(vis));
	cin >> n >> m >> k;
	for(int i = 1; i <= k; i ++) cin >> xnum >> ynum, vis[xnum][ynum] = true;
	for(int i = 1; i <= n; i ++) {
		for(int j = 1; j <= m; j ++) {
			if(vis[i][j] || ((i & 1) != (j & 1))) continue;
			for(int kk = 0; kk < 8; kk ++) {
				int tx = i + dx[kk], ty = j + dy[kk];
				if(tx < 1 || tx > n || ty < 1 || ty > m) continue;
                if(vis[tx][ty]) continue;
				g[id(i, j)].push_back(id(tx, ty));
			}
		}
	}
	for(int i = 1; i <= n; i ++) {
		for(int j = 1; j <= m; j ++) {
			memset(col, false, sizeof(col));
			if(vis[i][j] || ((i & 1) != (j & 1))) continue;
			if(dfs(id(i, j))) ans ++;
		}
	}
	cout << n * m - k - ans;
	return 0;
}
```

完结撒花！

管理员大大大大大大大大大大大大大大大大大大求过。
