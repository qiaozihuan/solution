官解怎么这么复杂啊。

最大值的限制是困难的我们直接枚举，题目转为每次加点，求直径。

并查集维护一下直径端点，合并的时候只用端点，经典结论。

```c++
#include<bits/stdc++.h>
#define int long long
#define eb emplace_back
using namespace std;

namespace Firefly{

	int n;
	const int N=3e5+10;
	vector<pair<int,int>>g[N];
	bool flag[N];
	int a[N],p[N];
	int C[N],L[N],dep[N],d[N];
	int f[N][21];
	int ans=-0x3f3f3f3f3f3f3f3f,maxx=-0x3f3f3f3f3f3f3f3f;
	
	void dfs(int u,int from){
		dep[u]=dep[from]+1;
		f[u][0]=from;
		for(int i=1;i<=19;i++)f[u][i]=f[f[u][i-1]][i-1];
		for(auto i:g[u]){
			int v=i.first,w=i.second;
			if(v==from)continue;
			d[v]=d[u]+w;
			dfs(v,u);
		}
	}
	int lca(int x,int y){
		if(dep[x]<dep[y])swap(x,y);
		for(int i=19;i>=0;i--)if(dep[f[x][i]]>=dep[y])x=f[x][i];
		if(x==y)return x;
		for(int i=19;i>=0;i--)if(f[x][i]!=f[y][i])x=f[x][i],y=f[y][i];
		return f[x][0];
	}
	int dis(int x,int y){
		if(x==-1||y==-1)return -0x3f3f3f3f3f3f3f3f;
		return d[x]+d[y]-2*d[lca(x,y)];
	}
	
	namespace dsu{
		int fa[N],u[N],v[N],now[N];
		void init(){for(int i=1;i<=n;i++)fa[i]=u[i]=i,v[i]=-1,now[i]=-0x3f3f3f3f3f3f3f3f;}
		int Find(int x){return x==fa[x]?x:fa[x]=Find(fa[x]);}
		int U=1,V=1;
		void Union(int x,int y){
			x=Find(x),y=Find(y);
			if(x==y)return;
			pair<int,pair<int,int>>tmp[6];
			tmp[0]={now[x],{u[x],v[x]}};
			tmp[1]={dis(u[y],v[x]),{u[y],v[x]}};
			tmp[2]={dis(u[x],v[y]),{u[x],v[y]}};
			tmp[3]={now[y],{u[y],v[y]}};
			tmp[4]={dis(u[x],u[y]),{u[x],u[y]}};
			tmp[5]={dis(v[x],v[y]),{v[x],v[y]}};
			sort(tmp,tmp+6);
			fa[y]=x;
			now[x]=tmp[5].first;
			u[x]=tmp[5].second.first;
			v[x]=tmp[5].second.second;
			if(now[x]>ans)U=u[x],V=v[x],ans=now[x];
		}
	}using namespace dsu;
	
	void main(){
		cin>>n;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<n;i++)cin>>C[i];
		for(int i=1;i<n;i++)cin>>L[i];
		for(int i=1;i<n;i++)g[i].eb(C[i],L[i]),g[C[i]].eb(i,L[i]);
		dfs(1,0);
		init();
		for(int i=1;i<=n;i++)p[i]=i;
		sort(p+1,p+n+1,[](int x,int y){return a[x]<a[y];});
		int uu=1,vv=1;
		for(int i=1;i<=n;i++){
			int x=p[i];
			for(auto i:g[x]){
				int y=i.first;
				if(!flag[y])continue;
				Union(x,y);
			}
			flag[x]=1;
			if(ans-a[x]>maxx){
				maxx=ans-a[x];
				uu=U,vv=V;
			}
		}
		cout<<min(uu,vv)<<' '<<max(uu,vv)<<'\n';
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}
```
