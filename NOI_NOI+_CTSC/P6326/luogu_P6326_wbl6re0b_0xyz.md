- 给出一棵树，求所有连通块里的节点的多重背包。

首先，由于多重背包单次合并是 $O(m^2)$ 的，所以考虑每次只加入一种物品，对于连通块的要求，可以按照 DFS 序从大到小 DP，令 $g_{i}$ 表示解决 DFS 序为 $[i,n]$ 的物品的状态，我们可以选择 DFS 序为 $i$ 个物品，也可以不选择，从而我们不能选择 $i$ 的子树，所以有 $g_i=\max(g_{i+1}+item_i,g_{i+s_{i}})$，其中 $s_i$ 是这个节点的子树大小。那么这样单次转移就是 $O(m)$ 的了。注意到这样求出的 $g_1$ 要求必须选择物品 $1$，所以我们点分治，对于选择每一个重心的连通块 DP 一次即可。多重背包可以是用二进制优化，时间复杂度 $O(nm\log n\log d)$，可以通过此题。

代码很短。注意 $g_i$ 从 $g_{i+1}$ 转移时必须要至少买一个。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int _=505;
int T,n,m,c,r,s[_],p[_],a[_],o[_],g[_][_*8],w[_],v[_],d[_],ans;
vector<int>e[_];
void get(int x,int f,int t,int l){
	s[x]=1;p[x]=0;if(!l)o[++c]=x;
	for(auto y:e[x])
		if(!a[y]&&y!=f)get(y,x,t,l),s[x]+=s[y],p[x]=max(p[x],s[y]);
	if((p[x]=max(p[x],t-s[x]))<p[r])r=x;
}
void sol(int x,int f){
	for(int i=c,y,l;i>=1;i--){
		l=d[y=o[i]]-1;memcpy(g[i],g[i+s[y]],_<<5);
		for(int j=v[y];j<=m;j++)g[i][j]=max(g[i][j],g[i+1][j-v[y]]+w[y]);
		for(int j=1;j<=l;l-=j,j<<=1)
			for(int k=m;k>=v[y]*j;k--)g[i][k]=max(g[i][k],g[i][k-v[y]*j]+w[y]*j);
		for(int j=m;j>=v[y]*l;j--)g[i][j]=max(g[i][j],g[i][j-v[y]*l]+w[y]*l);
	}
	ans=max(ans,g[1][m]);a[x]=1;
	for(int i=1;i<=c;i++)memset(g[i],0,_<<5);
	for(auto y:e[x])
		if(!a[y]&&y!=f)p[r=0]=1e9,get(y,x,s[y],1),get(r,0,s[y],c=0),sol(r,x);
}
int main(){
	cin>>T;
	while(T--){
		cin>>n>>m;ans=0;
		for(int i=1;i<=n;i++)cin>>w[i],e[i].clear(),a[i]=0;
		for(int i=1;i<=n;i++)cin>>v[i];
		for(int i=1;i<=n;i++)cin>>d[i];
		for(int i=1,x,y;i<n;i++)cin>>x>>y,e[x].push_back(y),e[y].push_back(x);
		p[r=0]=1e9;get(1,0,n,1);get(r,0,n,c=0);sol(r,0);
		cout<<ans<<'\n';
	}
	return 0;
}
```
