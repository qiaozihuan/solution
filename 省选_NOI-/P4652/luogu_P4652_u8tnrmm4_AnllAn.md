## 大体思路
一个很显然的结论：如果形成了一个边双联通，那么在这里面的所有边都可以取任意方向。证明也很简单：在一个边双里，$a,b,c$ 相互连边，要使他们相互可达可以是 $a\rightarrow b$，$b\rightarrow c$，$c\rightarrow a$，当然也可以反过来，$a\leftarrow b$，$b \leftarrow c$，$c \leftarrow a$。于是你发现对于一条边而言方向是没有硬性要求的。

于是自然而然地想到了将边双联通分量缩成一个点，缩完后就会变成一棵树。我们考虑一对 $(x,y)$ 会将哪些树边确定。令 $lca$ 表示 $x$ 和 $y$ 的最近公共祖先，则 $x$ 到 $lca$ 的路径上的所有边都被确定从下往上，$y$ 到 $lca$ 的路径上的所有边都被确定从上往下。

容易想到树上差分。化边权为点权，定义 $up[i]$ 为 $i$ 到 $fas[i]$ 的那条边向上的权值，每轮操作显然是 $up[x]+1$，$up[lca]-1$。$down$ 数组同理可得。最后跑 dfs 统计即可。

需要注意本题不保证原图联通。

## 代码演示
```cpp
#include<map>
#include<cstring>
#include<iostream>
#define endl '\n'
using namespace std;
const int N=1e5+5;
struct Edge{
	int l,nxt;
}edges[N<<1];
int n,m,q,tt=1,head[N];
int tot,dfn[N],low[N];
int top,stk[N],instk[N];
int cnt,edcc[N],edcs[N];
int fas[N],dep[N],siz[N],son[N],topp[N];
int up[N],down[N],vu[N],vv[N];
char ans[N];
pair<int,int> po[N];
map<pair<int,int>,int> mo; 
void add_edge(int f,int l){
	edges[++tt]={l,head[f]};
	head[f]=tt;
}
void tarjan(int x,int las){
	dfn[x]=low[x]=++tot;
	stk[++top]=x;instk[x]=1;
	for(int i=head[x];i;i=edges[i].nxt){
		int l=edges[i].l;
		if(!low[l]){
			tarjan(l,i);
			low[x]=min(low[x],low[l]);
		}
		if(instk[l]&&(i^las)!=1)
			low[x]=min(low[x],dfn[l]);
	}
	if(low[x]==dfn[x]){
		int y;cnt++;
		do{
			y=stk[top--];instk[y]=0;
			edcc[y]=cnt,edcs[cnt]++;
		}while(y!=x);
	}
}
void dfs1(int x,int fa){
	fas[x]=fa,dep[x]=dep[fa]+1,siz[x]=vv[x]=1;
	for(int i=head[x];i;i=edges[i].nxt){
		int l=edges[i].l;if(l==fa) continue;
		dfs1(l,x);siz[x]+=siz[l];
		if(siz[l]>siz[son[x]]) son[x]=l;
	}
}
void dfs2(int x,int tot){
	topp[x]=tot;
	if(!son[x]) return;dfs2(son[x],tot);
	for(int i=head[x];i;i=edges[i].nxt){
		int l=edges[i].l;
		if(l!=fas[x]&&l!=son[x]) dfs2(l,l);
	}
}
int LCA(int x,int y){
	while(topp[x]!=topp[y]){
		if(dep[topp[x]]<dep[topp[y]]) swap(x,y);
		x=fas[topp[x]];
	}
	return dep[x]<dep[y]?x:y;
}
int dfsu(int x,int fa){
	vu[x]=1;int an=0;
	for(int i=head[x];i;i=edges[i].nxt){
		int l=edges[i].l;
		if(l!=fa) an+=dfsu(l,x);
	}
	an+=up[x];
	if(an){
		int a=mo[{x,fas[x]}];
		a>0?ans[a]='R':ans[-a]='L';
	}
	return an;
}
int dfsd(int x,int fa){
	vu[x]=1;int an=0;
	for(int i=head[x];i;i=edges[i].nxt){
		int l=edges[i].l;
		if(l!=fas[x]) an+=dfsd(l,x);
	}
	an+=down[x];
	if(an){
		int a=mo[{fas[x],x}];
		a>0?ans[a]='R':ans[-a]='L';
	}
	return an;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;int f,l;
	for(int i=1;i<=m;i++){
		cin>>f>>l;po[i]={f,l};
		add_edge(f,l);add_edge(l,f);
	}
	for(int i=1;i<=n;i++) if(!low[i]) tarjan(i,0);
	memset(edges,0,sizeof(edges));
	memset(head,0,sizeof(head));tt=1;
	for(int i=1;i<=m;i++){
		f=po[i].first,l=po[i].second;
		if(edcc[f]!=edcc[l]){
			add_edge(edcc[f],edcc[l]);
			add_edge(edcc[l],edcc[f]);
			mo[{edcc[f],edcc[l]}]=i;
			mo[{edcc[l],edcc[f]}]=-i;
		}
		else ans[i]='B';
	}
	for(int i=1;i<=m;i++) if(!vv[i]) dfs1(i,0),dfs2(i,i);
	cin>>q;
	for(int i=1;i<=q;i++){
		cin>>f>>l;f=edcc[f],l=edcc[l];
		int lca=LCA(f,l);
		up[f]++,up[lca]--;
		down[l]++,down[lca]--;
	}
	for(int i=1;i<=cnt;i++) if(!vu[i]) dfsu(i,0),dfsd(i,0);
	for(int i=1;i<=m;i++){
		if(!ans[i]) ans[i]='B';
		cout<<ans[i];
	}
	return 0;
}
```
