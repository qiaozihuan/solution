# Solution

CSP-S 2024 RP++！

对于问题 $1$，考虑边双缩点，只需要边 $(G_1,G_2)$ 不在 $(A,B)$ 路径上即可。

对于问题 $2$，考虑建立圆方树，只需要点 $D$ 不在 $(A,B)$ 路径上即可。

如何判定？树上距离即可。实际上可以直接求出 $\rm DFS$ 序做到线性，但是复习一下倍增求 LCA（？？？这你也复习）就写了个单 $\log$ 的做法。

注意缩点之后图可能有重边，要把他们删掉。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,m,q,op[MAXN*5],u[MAXN*5],v[MAXN*5],d1[MAXN*5],d2[MAXN*5],ans[MAXN*5];
vector<int> G[MAXN],T[MAXN*2];
int ff[MAXN],pre[MAXN],vis[MAXN],dep[MAXN];
void dfs1(int u,int f) {
	dep[u]=dep[f]+1,vis[u]=1;
	for(auto v:G[u]) {
		if(v==f) continue ;
		if(vis[v]) {
			if(dep[v]<dep[u]) pre[u]++,pre[v]--;
			continue ;	
		}
		T[u].push_back(v),dfs1(v,u);
	}
	return ;
}
int find(int k) {return (ff[k]==k)?k:(ff[k]=find(ff[k]));}
void merge(int u,int v) {return u=find(u),v=find(v),ff[v]=u,void();}
void DFS1(int u,int f) {
	for(auto v:T[u]) DFS1(v,u),pre[u]+=pre[v];
	if(pre[u]) merge(u,f);
	return ;
}
int fa[MAXN*2][22];
int lca(int u,int v) {
	if(dep[u]<dep[v]) swap(u,v);
	int dt=dep[u]-dep[v];
	ffor(i,0,19) if(dt&(1<<i)) u=fa[u][i];
	if(u==v) return u;
	roff(i,19,0) if(fa[u][i]!=fa[v][i]) u=fa[u][i],v=fa[v][i];
	return fa[u][0];	
}
int dis(int u,int v) {return dep[u]+dep[v]-2*dep[lca(u,v)];}
void dfs2(int u,int f) {
	fa[u][0]=f,dep[u]=dep[f]+1;
	ffor(i,1,19) fa[u][i]=fa[fa[u][i-1]][i-1];
	for(auto v:T[u]) if(v!=f) dfs2(v,u);
	return ;
}
int tot,dfn[MAXN*2],low[MAXN*2],cnt,in[MAXN*2];
stack<int> st;
void dfs(int u,int f) {
	dfn[u]=low[u]=++tot,st.push(u);	
	for(auto v:G[u]) {
		if(!dfn[v]) {
			dfs(v,u),low[u]=min(low[u],low[v]);
			if(dfn[u]==low[v]) {
				++cnt;
				while(st.top()!=v) T[cnt].push_back(st.top()),T[st.top()].push_back(cnt),st.pop();
				T[cnt].push_back(u),T[u].push_back(cnt);
				T[cnt].push_back(v),T[v].push_back(cnt),st.pop();
			}
		}
		else low[u]=min(low[u],dfn[v]);
	}
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n) ff[i]=i;
	ffor(i,1,m) {int u,v;cin>>u>>v,G[u].push_back(v),G[v].push_back(u);}
	cin>>q;
	ffor(i,1,q) {
		cin>>op[i]>>u[i]>>v[i];
		if(op[i]==1) cin>>d1[i]>>d2[i];
		else cin>>d1[i];	
	}
	
	dfs1(1,0),DFS1(1,0);
	ffor(i,1,n) T[i].clear();
	int rt=find(1);
	map<pair<int,int>,int> mp;
	ffor(u,1,n) for(auto v:G[u]) if(find(u)!=find(v)) {
		if(mp[{find(u),find(v)}]) continue ;
		mp[{find(u),find(v)}]=mp[{find(v),find(u)}]=1;
		T[find(u)].push_back(find(v)),T[find(v)].push_back(find(u));
	}
	dfs2(rt,0);
	ffor(i,1,q) if(op[i]==1) {
		int A=find(u[i]),B=find(v[i]);
		int X=find(d1[i]),Y=find(d2[i]);
		if(A==B||X==Y) {ans[i]=1;continue ;}
		if(dis(A,B)==dis(A,X)+dis(Y,B)+1||dis(A,B)==dis(A,Y)+dis(X,B)+1) ans[i]=0;
		else ans[i]=1;	
	}
	
	ffor(i,1,n) T[i].clear();
	cnt=n,dfs(1,0),dfs2(1,0);
	ffor(i,1,q) if(op[i]==2) {
		if(dis(u[i],d1[i])+dis(v[i],d1[i])==dis(u[i],v[i])) ans[i]=0;
		else ans[i]=1;
	}
	
	ffor(i,1,q) if(ans[i]==1) cout<<"yes\n";
	else cout<<"no\n";
	return 0;
}
```
