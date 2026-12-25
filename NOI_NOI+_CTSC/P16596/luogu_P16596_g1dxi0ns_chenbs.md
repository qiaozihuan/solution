考虑 $u \rightarrow v$ 的所有路径，相当于之间每个环可以有两种选择。

建出圆方树，设方点的权值为环上所有边的权值异或和，那么答案就是 $u \rightarrow v$ **任意一条路径**的权值异或上中间**若干个方点**（可以没有）的权值。

使用前缀线性基，维护每个点到根的前缀线性基。那么查询 $u \rightarrow v$ 就是 $u \rightarrow \operatorname{LCA}(u,v)$ 和 $v \rightarrow \operatorname{LCA}(u,v)$ 两个线性基拼起来。时间复杂度 $O(n \log V + q \log^2 V)$，轻微卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,n2;
// 原图
int dfn[500005],T,fa2[500005],fw[500005],vis[500005];
struct edge {
	int v,w,nex;
} e[2000005];
int h[500005],idx=1;
void add(int u, int v, int w) {
	e[++idx].v=v, e[idx].w=w, e[idx].nex=h[u], h[u]=idx;
}
vector<int> G[500005];
int tmp[500005],cnt;
// 新图
edge e2[1000005];
int h2[1000005],idx2=1;
void add2(int u, int v, int w) {
	e2[++idx2].v=v, e2[idx2].w=w, e2[idx2].nex=h2[u], h2[u]=idx2;
}
int f[1000005],dep[1000005],dis[1000005],sz[1000005],fa[1000005],hson[1000005],top[1000005];
void tarjan(int x, int fe) {
	dfn[x]=++T;
	for(int i=h[x]; i; i=e[i].nex) {
		if(i==(fe^1)) continue;
		int y=e[i].v;
		if(!dfn[y]) {
			fa2[y]=x, fw[y]=e[i].w, tarjan(y,i);
			if(!vis[y]) add2(x,y,e[i].w);
		} else if(dfn[y]<dfn[x]) {
			++n2, cnt=0;
			for(int j=x; j!=y; j=fa2[j]) tmp[++cnt]=j;
			tmp[++cnt]=y;
			int val=0;
			for(int j=cnt-1; j>=1; j--) {
				val^=fw[tmp[j]], vis[tmp[j]]=1;
				add2(n2,tmp[j],val);
			}
			add2(tmp[cnt],n2,0);
			f[n2]=val^e[i].w;
		}
	}
}
struct base {
	int b[30],bt[30];
	void insert(int x, int t) {
		for(int i=29; i>=0; i--) {
			if(x&(1<<i)) {
				if(t>bt[i]) swap(t,bt[i]), swap(x,b[i]);
				x^=b[i];
			}
		}
	}
} b[1000005];
struct base2 {
	int b[30];
	void insert(int x) {
		for(int i=29; i>=0; i--) {
			if(x&(1<<i)) {
				if(b[i]) x^=b[i];
				else {
					b[i]=x;
					return;
				}
			}
		}
	}
	int query(int x) {
		for(int i=29; i>=0; i--)
			if((x&(1<<i)) && b[i])
				x^=b[i];
		return x;
	}
	void clr() {
		memset(b,0,sizeof b);
	}
} ans;
void dfs(int x) {
	sz[x]=1;
	for(int i=h2[x]; i; i=e2[i].nex) {
		int y=e2[i].v, w=e2[i].w;
		b[y]=b[x];
		dep[y]=dep[x]+1;
		if(y>n) b[y].insert(f[y],dep[y]);
		dis[y]=dis[x]^w, fa[y]=x, dfs(y), sz[x]+=sz[y];
		if(sz[y]>sz[hson[x]]) hson[x]=y;
	}
}
void dfs2(int x, int t) {
	top[x]=t;
	if(!hson[x]) return;
	dfs2(hson[x],t);
	for(int i=h2[x]; i; i=e2[i].nex) {
		int y=e2[i].v, w=e2[i].w;
		if(y==hson[x]) continue;
		dfs2(y,y);
	}
}
int lca(int x, int y) {
	while(top[x]!=top[y]) {
		if(dep[top[x]]>dep[top[y]]) x=fa[top[x]];
		else y=fa[top[y]];
	}
	return dep[x]<dep[y]?x:y;
}
char buf[(1<<20)+5],*p1,*p2;
int getc() {
	if(p1==p2) p1=buf, p2=buf+fread(buf,1,1<<20,stdin);
	return *p1++;
}
int read() {
	int x=0, z=getc();
	while(z<48) z=getc();
	while(z>47) x=x*10+(z^48), z=getc();
	return x;
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	n=read(), m=read(), q=read();
	n2=n;
	for(int i=1; i<=m; i++) {
		int u,v,w;
		u=read(), v=read(), w=read();
		add(u,v,w), add(v,u,w);
	}
	tarjan(1,0);
	dep[1]=1, dfs(1);
	dfs2(1,1);
	for(int i=1; i<=q; i++) {
		int x,y,z;
		x=read(), y=read(), z=lca(x,y);
		ans.clr();
		for(int j=0; j<=29; j++) if(b[x].bt[j]>=dep[z]) ans.b[j]=b[x].b[j];
		for(int j=0; j<=29; j++) if(b[y].bt[j]>=dep[z]) ans.insert(b[y].b[j]);
		cout<<ans.query(dis[x]^dis[y])<<'\n';
	}
	return 0;
}
```
