先考虑只有 $t_i=1$ 怎么做。对每个小时 $i$ 进行一次 bfs，如果第一次到达某个点就将其答案设为 $i$，每次扩展就直接枚举通道进行扩展。对于 $c_i$ 的限制，在 bfs 的同时记录一下在这个小时经过了多少条通道即可。

为什么这样在存在 $t_i=2$ 时不对？因为上述算法的点集是 $[0,m]$，但是路径可能是先加若干个 $x_i$ 使得到一个 $>m$ 的点然后再经过第 $2$ 类通道。那么考虑拓展上述算法，新建虚点 $(i,j)$，表示在这个小时能否到达一个点，满足这个点 $v \bmod x_j=i$，这样就能保证 $i\le m$ 了，那么扩展还是也是类似的，注意虚点在通过第 $2$ 类通道后就变成了实点，在新加一个实点 $i$ 的同时也要加上若干个虚点 $(i,*)$，直接 bfs 即可。时间复杂度 $\mathcal O(n^2m)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,c[25],f[100005],g[25][100005],ans[100005],vis[100005][25],t[25],x[25],d[25];
struct nd2{int u,c,op;};
vector<int>ve[25];
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>c[i];
	for(int i=1;i<=n;i++)cin>>t[i]>>x[i]>>d[i],ve[d[i]].push_back(i);
	memset(ans,-1,sizeof ans),ans[0]=0,f[0]=1;
	for(int i=1;i<=n;i++){
		queue<nd2>q;
		for(int j=0;j<=m;j++)for(int k=0;k<=n;k++)vis[j][k]=0;
		for(int j=0;j<=m;j++)if(f[j]){
			q.push({j,0,0});
			for(int k=1;k<=n;k++)if(t[k]==2)g[k][j]=1;
		}
		for(int k=1;k<=n;k++)for(int j=0;j<=m;j++)if(g[k][j])q.push({j,0,k});
		while(!q.empty()){
			auto u=q.front();q.pop();
			if(vis[u.u][u.op])continue;vis[u.u][u.op]=1;
			if(u.op==0)if(!f[u.u]){
				f[u.u]=1,ans[u.u]=i;
				for(int j=1;j<=n;j++)if(t[j]==2)q.push({u.u,u.c,j});
			}
			if(!g[u.op][u.u])g[u.op][u.u]=1;
			if(u.c>=c[i])continue;
			for(int v:ve[i]){
				if(t[v]==1){
					if(!u.op&&u.u+x[v]<=m)q.push({u.u+x[v],u.c+1,0});
					if(u.op)q.push({(u.u+x[v])%x[u.op],u.c+1,u.op});
				}
				if(t[v]==2&&v==u.op)q.push({u.u*2%x[v],u.c+1,0});
				if(t[v]==2&&u.op==0)q.push({u.u*2%x[v],u.c+1,0});
			}
		}
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<"\n";
}
```
