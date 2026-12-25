我们把这个森林看做一棵树，因为题目说了，每两个点不存在节点数超过 $10$ 的简单路径，这么小，我们就直接考虑状压 dp + 生成树 dp，把 $i$ 向根节点压起来，设 $f_{i,j}$ 表示遍历到了 $i$， 且与根节点路径情况是 $j$，且除了这条路径上的点以外，已经被遍历过点都被覆盖的最小花费。

这里补充一下 dp 的状态怎么用 3 进制来表示，对于一个节点，我们用一个数（0,1,2）表示这个节点的状态：

用 0 表示在这个节点上没有建立站点且所有已经访问过的且跟这个节点相邻的节点都没有建立站点。

用 1 表示在这个节点没有建立站点但是存在一个已经访问过的且跟这个节点相邻的节点建立了站点。

用 2 表示在这个节点上有建立站点。

状态转移太长了，详见代码。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e4 + 10;

int n, m;
int ans;
int qmi[13], ds[N], c[N], f[13][59049];
vector<int> g[N];
bool st[N];

void dfs(int u, int d)
{
	st[u] = true;
	ds[u] = d;
	if(d == 0)
	{
		f[0][0] = 0;
		f[0][1] = 1e9;
		f[0][2] = c[u];
	}else{
		for(int i = 0 ; i < qmi[d + 1] ; i ++ ) f[d][i] = 1e9;
		for(int i = 0 ; i < qmi[d] ; i ++ )
		{
			int t = 0, s = i;
			for(int j : g[u])
			    if(st[j] == true)
			    {
    				if(i / qmi[ds[j]] % 3 == 2) t = 1;
    				else if(i / qmi[ds[j]] % 3 == 0) s += qmi[ds[j]];
			    }
			f[d][i + t * qmi[d]] = min(f[d][i + t * qmi[d]], f[d - 1][i]);
			f[d][s + 2 * qmi[d]] = min(f[d][s + 2 * qmi[d]], f[d - 1][i] + c[u]);
		}
	}
	for(auto i : g[u])
	    if(st[i] == false)
	    {
	        dfs(i, d + 1);
	        for(int j = 0 ; j < qmi[d + 1] ; j ++ ) f[d][j] = min(f[d + 1][j + qmi[d + 1]], f[d + 1][j + qmi[d + 1] * 2]);
	    }
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    for(int i = 1 ; i <= n ; i ++ ) cin >> c[i];
    for(int i = 1 ; i <= m ; i ++ )
    {
        int x, y;
        cin >> x >> y;
        g[x].emplace_back(y);
        g[y].emplace_back(x);
    }
	qmi[0] = 1;
	for(int i = 1 ; i <= 11 ; i ++ ) qmi[i] = qmi[i - 1] * 3;
    for(int i = 1 ; i <= n ; i ++ )
        if(st[i] == false)
        {
            dfs(i, 0);
            ans += min(f[0][2], f[0][1]);
        }
    cout << ans;
    return 0;
}
```
