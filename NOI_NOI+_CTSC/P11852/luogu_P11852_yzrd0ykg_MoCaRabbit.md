自己做出来的一道紫题。

把这一道纯数据结构题来做，你就无敌了。

但是我确实把这道题当成一道纯数据结构题做了，没用边双连通分量。

首先，看到这题会想着在最小生成树上进行一些操作，于是先将最小生成树建出。

接着尝试考虑所有非树边，可以将一条非树边看作一条路径 $(a,b)$。

设覆盖一条边 $(u,v)$ 的最小的非树边的权值为 $t(u,v)$。

发现对于一条路径 $(u,v)$，答案为路径上所有边的 $t(u,v)$ 的最大值，这个其实手模一下很好证明。

然后就直接暴力乱用 `multiset` 与启发式合并再搞个倍增就完了。

注意卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
struct node{
	int u,v,w;
}e[500010];
inline bool operator < (node x,node y){return x.w<y.w;}
int fa[1010];
inline int find(int x){
	if(x==fa[x]) return x;
	return fa[x]=find(fa[x]);
}
int head[1010],to[1000010],val[1000010],nxt[1000010],tot;
inline void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
} 
bool vis[1010];
int f[1010][12],vl[1010][20],dep[1010];
inline void dfs(int x,int fa){
	vis[x]=1,f[x][0]=fa;
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==fa) continue;
		vl[to[i]][0]=val[i],dep[to[i]]=dep[x]+1;
		dfs(to[i],x);
	}
}
inline int ask_lca(int u,int v){
	int ans=0;
	if(dep[u]<dep[v]) swap(u,v);
	int d=dep[u]-dep[v];
	for(int k=11;k>=0;k--) if(d&(1<<k)) ans=max(ans,vl[u][k]),u=f[u][k];
	if(u==v) return u;
	for(int k=11;k>=0;k--) if(f[u][k]!=f[v][k]) ans=max(ans,max(vl[u][k],vl[v][k])),u=f[u][k],v=f[v][k];
	ans=max(ans,max(vl[u][0],vl[v][0]));
	return f[u][0];
}
inline int ask_val(int u,int v){
	int ans=0;
	if(dep[u]<dep[v]) swap(u,v);
	int d=dep[u]-dep[v];
	for(int k=11;k>=0;k--) if(d&(1<<k)) ans=max(ans,vl[u][k]),u=f[u][k];
	if(u==v) return ans;
	for(int k=11;k>=0;k--) if(f[u][k]!=f[v][k]) ans=max(ans,max(vl[u][k],vl[v][k])),u=f[u][k],v=f[v][k];
	ans=max(ans,max(vl[u][0],vl[v][0]));
	return ans;
}
vector<int>ins[1010],del[1010];
vector<int>bn;
inline void MERGE(multiset<int> &x,multiset<int>y){
	if(x.size()<y.size()) swap(x,y);
	for(multiset<int>::iterator it=y.begin();it!=y.end();++it) x.insert(*it);
}
inline multiset<int> dfs2(int x,int fa){
	multiset<int>S;
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==fa) continue;
		MERGE(S,dfs2(to[i],x));
	}
	for(int i=0;i<ins[x].size();i++) S.insert(ins[x][i]);
	for(int i=0;i<del[x].size();i++) S.erase(S.lower_bound(del[x][i])),S.erase(S.lower_bound(del[x][i]));
	vl[x][0]=(S.empty() ? 2e9 : *S.begin());
	return S;
}
#define getchar getchar_unlocked
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
	return x*f;
}
inline void write(int x){
	if(x<0){
		putchar('-');
		write(-x);
		return;
	}
	if(x<10){
		putchar(x%10+'0');
		return;
	}
	write(x/10);
	putchar((x%10)^48);
}
signed main() {
    n=read(),m=read();
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++) e[i].u=read(),e[i].v=read(),e[i].w=read();
	sort(e+1,e+m+1);
	for(int i=1;i<=m;i++){
		if(find(e[i].u)!=find(e[i].v)) fa[find(e[i].u)]=find(e[i].v),add(e[i].u,e[i].v,e[i].w),add(e[i].v,e[i].u,e[i].w);
		else bn.push_back(i);
	}
	dfs(1,0);
	for(int k=1;k<12;k++) for(int i=1;i<=n;i++) f[i][k]=f[f[i][k-1]][k-1];
	for(int i=0;i<bn.size();i++){
		ins[e[bn[i]].u].push_back(e[bn[i]].w),ins[e[bn[i]].v].push_back(e[bn[i]].w);
		del[ask_lca(e[bn[i]].u,e[bn[i]].v)].push_back(e[bn[i]].w);
	}
	dfs2(1,0);
	for(int k=1;k<12;k++) for(int i=1;i<=n;i++) vl[i][k]=max(vl[i][k-1],vl[f[i][k-1]][k-1]);
	int q;
	cin>>q;
	while(q--){
		int u=read(),v=read();
		int t=ask_val(u,v);
		if(t==2e9) putchar('-'),putchar('1'),putchar('\n');
		else write(t),putchar('\n');
	}
	return 0;
}
//大金龙助阵！！！
```
