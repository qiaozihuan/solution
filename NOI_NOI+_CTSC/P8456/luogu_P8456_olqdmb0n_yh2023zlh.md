很好的一道图论题。

---

首先，看到题目的“同时存在”，我们就能想到应该容斥一下，统计所有路径只存在 d 和只存在 D 的点对，因为“同时存在”的性质实在太差了。

但是这也不好统计，于是我们尝试为边做一个划分：分到点双联通分量内。

我们猜测，一个点双连通分量内，若是有两种边，则其中所有的点都不造成贡献，若只有一种边，贡献就为 $sz×(sz-1)/2$，即所有点对都造成贡献。

后者显然正确，但前者不是。

![](https://cdn.luogu.com.cn/upload/image_hosting/1h7ua53h.png)

若是这样的图，我们发现其贡献为 $1$，不符合猜想。

深入探究一下，发现这样的图本质上，边是要被分成两个部分：所有 d 和所有 D。这两个部分如果仅仅被两个点连接，那这两个点一定不造成贡献。

因为点双的性质，它们不可能被一个点连接。而如果有三个及以上的点连接，就总能构造出路径来进出两个集合：
![](https://cdn.luogu.com.cn/upload/image_hosting/0mf9aw8d.png)

于是就有结论：含混合边的点双至多只有 $1$ 的贡献，当且仅当两种边集的交点数量为 $2$。

而跨点双的点对情况是平凡的，路径上必须是纯且同色的点双，这个用圆方树与并查集维护即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=4e5+7,S=1e6+7;
int m,c,head[N],to[S*2],last[S*2],u,v,idx,op[N*2],tot,tmp[N*2];
int dfn[N],low[N],pos,dep[N*2],cnt[N*2],f[N*2],pre[N*2];
ll n,sz[N*2],ans;
vector<int> g[N*2],d;
bool edge[S*2];
char ch;
stack<int> s;
int find(int x){
	if(f[x]==x) return x;
	return f[x]=find(f[x]);
}
void merge(int u,int v){
	u=find(u),v=find(v);
	if(u==v) return;
	f[u]=v,ans+=(sz[v]-1)*(sz[u]-1),sz[v]+=sz[u]-1;
}
void add(int u,int v,bool op){
	++idx;
	to[idx]=v,last[idx]=head[u],head[u]=idx,edge[idx]=op;
}
void add(int u,int v){
	g[u].push_back(v),g[v].push_back(u);
}
void tarjan(int u,int fa){
	low[u]=dfn[u]=++tot,s.push(u);
	for(int i=head[u];i;i=last[i]){
		if(!dfn[to[i]]){
			tarjan(to[i],u),low[u]=min(low[u],low[to[i]]);
			if(low[to[i]]>=dfn[u]){
				++pos,sz[pos]=1,tmp[pos]=op[pos]=2;
				v=0,add(u,pos);
				while(v!=to[i]){
					v=s.top(),s.pop(),sz[pos]++;
					add(v,pos);
				}
			}
		}
		else if(to[i]!=fa) low[u]=min(low[u],dfn[to[i]]);
	}
}
void dfs(int u,int fa){
	dep[u]=dep[fa]+1,pre[u]=fa;
	for(int i=0;i<g[u].size();i++){
		if(g[u][i]!=fa) dfs(g[u][i],u);
	}
}
int lca(int u,int v){
	if(dep[u]==dep[v]) return pre[u];
	else if(dep[u]+2==dep[v]) return pre[v];
	else return pre[u];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>c>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>u>>v>>ch,add(u,v,(ch=='D')),add(v,u,(ch=='D'));
	}
	pos=n,tarjan(1,0);
	dfs(1,0);
	for(int i=1;i<=n;i++){
		sz[i]=1;
		for(int j=head[i];j;j=last[j]){
			int pos=lca(i,to[j]);
			if(op[pos]==2) op[pos]=edge[j];
			else if(op[pos]!=edge[j]) op[pos]=-1;
			if(tmp[pos]==2) tmp[pos]=edge[j];
			else if(tmp[pos]!=edge[j]) tmp[pos]=-1;
		}
		for(int j=head[i];j;j=last[j]){
			int pos=lca(i,to[j]);
			if(tmp[pos]==-1) cnt[pos]++;
			tmp[pos]=2;
		}
		f[i]=i;
	}
	for(int i=n+1;i<=pos;i++){
		if(op[i]==-1){
			if(cnt[i]<=2) ans++;
			continue;
		}
		ans+=sz[i]*(sz[i]-1)/2;
		f[i]=i;
		if(op[i]) continue;
		for(int j=0;j<g[i].size();j++){
			merge(find(g[i][j]),i);
		}
	}
	for(int i=1;i<=n;i++) sz[i]=1,f[i]=i;
	for(int i=n+1;i<=pos;i++){
		if(op[i]!=1) continue;
		for(int j=0;j<g[i].size();j++){
			merge(find(g[i][j]),i);
		}
	}
	cout<<n*(n-1)/2-ans;
	return 0;
}
```
