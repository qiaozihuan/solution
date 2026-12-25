## 题目描述

给定一棵无根树，树上每个结点都有一个颜色，问最少可以使用多少次形如“将所有颜色为 $a$ 的结点变为颜色为 $b$ 的结点”这样的操作之后使得至少存在一种颜色的所有结点形成一颗连通子树。

## Solution
可以考虑一种颜色 $c$，将它作为目标颜色，将它的所有结点从树中取出来。

这样可以确定最小的一棵连通子树使得所有颜色为 $c$ 的结点都在这棵连通子树上。

但是连通子树上会存在许多其他颜色的结点。这样可以确定很多形如“必须将颜色 $d$ 归为颜色 $c$ 才能达成目标”的颜色之间的关系。然而只将所有 $d$ 变成 $c$ 是不够的。

将这样的颜色关系进行连边。$c$ 连向 $d$ 表示 “必须将颜色 $d$ 归为颜色 $c$ 才能达成所有颜色为 $c$ 的结点组成一棵连通子树”。

根据这样的依赖关系，对所有颜色都去尝试连边，然后将图建立出来。

可以发现，想要满足“所有颜色为 $c$ 的结点组成一棵连通子树”，必须要将点 $c$ 可以到达的所有颜色都变成 $c$。答案等价于点数最少的缩点之后出度为 $0$ 的强连通分量的点数。

而连边可以使用重链剖分+线段树优化建图，建立同色结点形成的连通子树可以使用类似虚树的建立方法。

~~这种方法太丑了不推荐~~，这种方法的时间复杂度是 $O(n\log^2_2n)$，瓶颈在于线段树优化建图和确定连通子树上，这些的常数是低于点分治的，效率良好。

## Code
```
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
using namespace std;
const int N=2e5+10,L=N*4,M=1e7+10;
char buf[1<<20],*p1=buf,*p2=buf;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
inline int read(){int x=0;char ch=gc();while(ch>'9'||ch<'0'){ch=gc();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48),ch=gc();}return x;}
int n,m;
int h[N],h2[L],e[M],ne[M],ct=1;
void add(int h[],int x,int y){
	e[ct]=y,ne[ct]=h[x],h[x]=ct++;
}
int depth[N],dfn[N],fa[N],top[N],son[N],sz[N],ts;
void dfs1(int u,int v){
	depth[u]=depth[v]+1,fa[u]=v;
	sz[u]=1;
	for(int i=h[u];i;i=ne[i])if(e[i]!=v){
		dfs1(e[i],u);
		sz[u]+=sz[e[i]];
		if(sz[e[i]]>sz[son[u]])son[u]=e[i];
	}
}
int idf[N];
void dfs2(int u,int t){
	top[u]=t,dfn[u]=++ts;
	idf[ts]=u;
	if(!son[u])return;
	dfs2(son[u],t);
	for(int i=h[u];i;i=ne[i]){
		if(e[i]!=fa[u]&&e[i]!=son[u])
			dfs2(e[i],e[i]);
	}
}
int mark,root;
int idx;
struct tree{
	int l,r;
}tr[L];
void query(int s,int u,int l,int r,int L,int R){
	if(l>=L&&r<=R){
		add(h2,s,u);
		return;
	}
	int mid=l+r>>1;
	if(mid>=L)query(s,tr[u].l,l,mid,L,R);
	if(mid<R)query(s,tr[u].r,mid+1,r,L,R);
}
int c[N];
void build(int &u,int l,int r){
	u=++idx;
	if(l==r){
		add(h2,u,c[idf[l]]);
		return;
	}
	int mid=l+r>>1;
	build(tr[u].l,l,mid);
	build(tr[u].r,mid+1,r);
	add(h2,u,tr[u].l);
	add(h2,u,tr[u].r);
}
void update(int x,int y){
	int res=0,t=c[x];
	while(top[x]!=top[y]){
		if(depth[top[x]]<depth[top[y]])swap(x,y);
		query(t,root,1,n,dfn[top[x]],dfn[x]);
		x=fa[top[x]];
	}
	if(dfn[x]>dfn[y])swap(x,y);
	query(t,root,1,n,dfn[x],dfn[y]);
}
vector<int>v[N];
int cnt[L],scc,bel[L],ind[L];
int Dfn[L],Low[L],timestamp;
int stk[L],tt;
bool ins[L];
void tarjan(int u){
	Dfn[u]=Low[u]=++ts;
	stk[++tt]=u,ins[u]=true;
	for(int i=h2[u];i;i=ne[i]){
		int j=e[i];
		if(!Dfn[j]){
			tarjan(j);
			Low[u]=min(Low[u],Low[j]);
		}
		else if(ins[j])
			Low[u]=min(Low[u],Dfn[j]);
	}
	if(Dfn[u]==Low[u]){
		int j;
		++scc;
		do{
			ins[j=stk[tt--]]=false,cnt[scc]+=(j<=m),bel[j]=scc;
		}while(j!=u);
	}
}
bool dead[L];
int main(){
	n=read(),m=read();
	for(int i=1,x,y;i<n;++i){
		x=read(),y=read();
		add(h,x,y),add(h,y,x);
	}
	for(int i=1;i<=n;++i){
		c[i]=read();
		v[c[i]].emplace_back(i);
	}
	dfs1(1,0),dfs2(1,1);
	idx=m;
	build(root,1,n);
	for(int c=1;c<=m;++c){
		sort(v[c].begin(),v[c].end(),[](const int x,const int y){return dfn[x]<dfn[y];});
		++mark;
		if(v[c].size()==1){
			puts("0");
			return 0;
		}
		for(int i=0;i<v[c].size()-1;++i){
			update(v[c][i],v[c][i+1]);
		}
	}
	for(int i=1;i<=idx;++i)
		if(!Dfn[i])tarjan(i);
	for(int i=1;i<=idx;++i)if(!dead[bel[i]]){
		for(int j=h2[i];j;j=ne[j]){
			if(bel[e[j]]!=bel[i]){
				dead[bel[i]]=true;
				break;
			}
		}
	}
	int ans=1e9;
	for(int i=1;i<=scc;++i)if(!dead[i])
		ans=min(ans,cnt[i]-1);
	printf("%d\n",ans);
	return 0;
}
```
