只讲过程，不谈证明。

> 结论：
>
> - $G(V,E)$，点集 $A$ 初始为空，定义点集外点 $X$ 到 $A$ 的距离 $dis(X,A)=\sum _{v\in A} d(X,v)$，其中 $d(X,v)$ 为两点**边权**（不连边则为 $0$）。
> - 对 $V$ 中所有点，每次加入 $dis(X,A)$ 最大的点 $X$（$dis$ 随 $A$ 动态变化），则以当前最后加入两个点为源汇的，在以 $A$ 为点集的诱导子图中的最小割，即为最后一个点加入时的 $dis$。

1. 每次对当前图做上述过程，用最后加入的两个点在当前整张图的最小割更新答案。
2. 将这两个点 $s$ 和 $t$ 合并，具体地，删除其中一个点 $s$，并对所有还存在的点 $u$，更新 $w(t,u)\stackrel +\longleftarrow w(s,u)$，其中 $w$ 为两点间双向边权。
3. 重复第一步，直到所有点被合并到一个点，这整个过程是 $O(n^2\log n+nm)$ 的，实现中注意重边边权叠加。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=605;
int n,m,g[N][N],dis[N];
bool inA[N],alive[N];
int cal(int &s,int &t){
	for(int i=1;i<=n;++i)inA[i]=0,dis[i]=0;
	int k,maxd; int lstd=0;
	for(int i=1;i<=n;++i){
		k=maxd=-1;
		for(int j=1;j<=n;++j){
			if(alive[j]&&!inA[j]&&dis[j]>maxd)maxd=dis[j],k=j;
		}
		if(k==-1)return lstd;	// 所有点已经加入
		inA[k]=1;
		s=t,t=k; lstd=maxd;
		for(int j=1;j<=n;++j){
			if(alive[j]&&!inA[j])dis[j]+=g[k][j];
		}
	}
	return maxd;
}
int fa[N];
int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin>>n>>m;
	while(m--){
		int u,v,w;cin>>u>>v>>w;
		g[u][v]+=w,g[v][u]+=w;
		int x=find(u),y=find(v);
		if(x!=y)fa[x]=y;
	}
	int rt=find(1);
	for(int i=2;i<=n;++i){
		if(find(i)!=rt){cout<<0<<'\n';return 0;}
	}
	int s=0,t=0,res=1e9;
	for(int i=1;i<=n;++i)alive[i]=1;
	for(int i=1;i<n;++i){
		res=min(res,cal(s,t));
		alive[s]=0;
		for(int j=1;j<=n;++j){
			if(alive[j])g[t][j]=(g[j][t]+=g[s][j]);
		}
	}
	cout<<res<<'\n';
	return 0;
}
```
