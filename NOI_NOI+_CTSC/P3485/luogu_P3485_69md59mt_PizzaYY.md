## 前言

Upd：修改了一处笔误，往管理通过。

模拟赛遇到了这道题，写篇题解纪念一下。

## 思路

先讲暴力。

设 $f_{i,j}$ 表示从 $i$ 到 $j$ 的最短回文路径。很明显，如果存在一对 $x\to i$ 的边和 $j\to y$ 的边满足边上的字母相同，$f_{x,y}$ 就可以从 $f_{i,j}$ 转移过来。这样暴力做的时间复杂度是 $O(n^2+m^2)$，显然不能通过。

考虑优化上述暴力，设 $g_{i,j,k}$ 表示从 $i$ 到 $j$ 的路径除了最后一条字母为 $k$ 的边是回文路径的最短路径长度。如果存在一条 $y\to j$ 且字母为 $k$ 的边，$g_{i,j,k}$ 就可以从 $f_{i,y}$ 转移过来。而如果存在一条 $x\to i$ 且字母为 $k$ 的边，$g_{i,j,k}$ 就可以转移到 $f_{x,j}$。

至于输出回文串，对于每一个状态记录一个前驱即可。

用广搜实现上述过程，先处理出当前这一层的 $g$，再处理出这一层的 $f$。时间复杂度就做到了 $O(n^2+nm)$，大约带 26 倍的常数。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e3+5;
int n,m;
vector<int> g[N][26],_g[N][26];
int dis[N][N],d[N][N][26],p[N][N][26],val[N][N];
pair<int,int> pre[N][N];
void bfs()
{
	queue<pair<int,int> > q;
	queue<pair<int,pair<int,int>>> _q; 
	for(int i = 1;i<=n;i++)
		for(int j = 1;j<=n;j++)
		{
			dis[i][j] = -1;
			for(int k = 0;k<26;k++) d[i][j][k] = -1;
		}
	for(int i = 1;i<=n;i++) dis[i][i] = 0,q.push({i,i});
	for(int i = 1;i<=n;i++)	for(int j = 0;j<26;j++) for(auto k:g[i][j]) q.push({i,k}),dis[i][k] = 1,val[i][k] = j;
	while(!q.empty())
	{
		while(!q.empty())
		{
			int u1 = q.front().first,u2 = q.front().second;q.pop();
			for(int i = 0;i<26;i++)	
				for(auto v:g[u2][i])
					if(d[u1][v][i]==-1) d[u1][v][i] = dis[u1][u2]+1,p[u1][v][i] = u2,_q.push({i,{u1,v}});
		}
		while(!_q.empty())
		{
			int c = _q.front().first,u1 = _q.front().second.first,u2 = _q.front().second.second;_q.pop();
			for(auto v:_g[u1][c]) 
				if(dis[v][u2]==-1) dis[v][u2] = d[u1][u2][c]+1,pre[v][u2] = {u1,p[u1][u2][c]},val[v][u2] = c,q.push({v,u2});
		}
	}
}
int qq[N];
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	char ch;
	for(int i = 1,u,v;i<=m;i++)
		cin>>u>>v>>ch,g[u][ch-'a'].push_back(v),_g[v][ch-'a'].push_back(u);
	bfs();
	int q;cin>>q;
	for(int i = 1;i<=q;i++) cin>>qq[i];
    for(int i = 1;i<q;i++)
    {
        int x = qq[i],y = qq[i+1],_x,_y;
        _x = x,_y = y;
        cout<<dis[x][y]<<' ';
        if(dis[x][y]!=-1)
        {
            string s = "";
            char c;
            while(x&&y)
            {
                if(x==y) break;
                if(dis[x][y]==1)
                {
                    c = 'a'+val[x][y];
                    break;
                }
                auto p = pre[x][y];
                s+='a'+val[x][y];
                x = p.first,y = p.second;
            }
            cout<<s;
            if(dis[_x][_y]&1) cout<<c;
            reverse(s.begin(),s.end());
            cout<<s;
        }
        cout<<'\n';
    }
	return 0;
}
```
