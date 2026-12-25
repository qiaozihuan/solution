[题目传送门](https://www.luogu.com.cn/problem/P4082)

发现箱子会挡住路，于是主要的任务变成了判断割掉某个点后，某两个点是否连通。

对网格图建点双圆方树，然后直接判断某个点是否在另外两个点的路径上即可。具体来讲 $L$ 在 $u$ 到 $v$ 的路径上等价于 $L$ 在 $\operatorname{lca}(u,v)$ 的子树中，并且为 $u$ 或 $v$ 的祖先。

这题主要是代码实现恶心，注意几个细节：

- 可以使用 [这道题](https://www.luogu.com.cn/problem/P1979) 的搜索方式
- 注意判 Bessie 和箱子不连通
- 注意圆方树数组开二倍
- 注意要使用空间线性性感树剖
- 注意现在位置和目标位置的区别

```cpp
#include"bits/stdc++.h"
using namespace std;
const int maxn = 1510;
const int maxN = maxn*maxn*2;
int n,m,q,Ic;
char b[maxn][maxn];
bool c[maxn][maxn];
int mv[4]={0,1,0,-1};
struct Pt{int x,y;}A,B;
inline Pt Mv(Pt x,int o){return {x.x+mv[o],x.y+mv[3-o]};}
inline bool cm(Pt x,int o){return c[x.x+mv[o]][x.y+mv[3-o]]^1;}
inline int Gd(Pt x){return (x.x-1)*m+x.y;}
vector<int>e[maxN],E[maxN];
int dfn[maxN],low[maxN],Ts;
stack<int>st;
void Tarjan(int x,int Fa){
    dfn[x]=low[x]=++Ts;st.push(x);
    for(int i=0;i<E[x].size();i++){
        int v=E[x][i],y;
        if(!dfn[v]){
        	Tarjan(v,x);
	        low[x]=min(low[x],low[v]);
			if(dfn[x]<=low[v]){
		        ++Ic;
		        do{
		        	y=st.top();st.pop();
		        	//cout<<y<<' '<<Ic<<endl;
		            e[y].push_back(Ic);
					e[Ic].push_back(y);
		        }while(y!=v);
		        //cout<<x<<' '<<Ic<<endl;
				e[x].push_back(Ic);
				e[Ic].push_back(x);
		    }
		}else if(v!=Fa)low[x]=min(low[x],dfn[v]);
    }
}
int sz[maxN],son[maxN],Top[maxN],fa[maxN],dep[maxN],Dfn[maxN],TIDX;
void dfs1(int p,int Fa){
	sz[p]=1,dep[p]=dep[Fa]+1,fa[p]=Fa;
	for(int i=0;i<e[p].size();i++){
		int to=e[p][i];
		if(to==Fa)continue;
		dfs1(to,p);
		sz[p]+=sz[to];
		if(sz[son[p]]<sz[to])son[p]=to;
	}
}
void dfs2(int p,int Fa){
	Dfn[p]=++TIDX;
	if(son[Fa]==p)Top[p]=Top[Fa];
	else Top[p]=p;
	if(son[p])dfs2(son[p],p);
	for(int i=0;i<e[p].size();i++){
		int to=e[p][i];
		if(to==Fa||to==son[p])continue;
		dfs2(to,p);
	}
}
int Lca(int u,int v){
	while(Top[u]!=Top[v]){
		if(dep[Top[u]]<dep[Top[v]])swap(u,v);
		u=fa[Top[u]];
	}
	if(dep[u]>dep[v])swap(u,v);
	return u;
}
inline bool Chk(int u,int v){//判断 u 是否在 v 的子树中
	return Dfn[v]<=Dfn[u]&&Dfn[u]<Dfn[v]+sz[v];
}
inline bool Check(int u,int v,int Cut){//切掉 Cut 后，u 和 v 是否不连通
	int Lc=Lca(u,v);//cout<<u<<' '<<v<<' '<<Cut<<' '<<(Chk(Cut,Lc)&&(Chk(u,Cut)||Chk(v,Cut)))<<endl;
	return Chk(Cut,Lc)&&(Chk(u,Cut)||Chk(v,Cut));
}
#define p first
#define dir second
bool vis[maxN][4];
void bfs(){
	queue<pair<Pt,int>>q;
	for(int i=0;i<4;i++)
		if(cm(B,i^2)&&!Check(Gd(A),Gd(Mv(B,i^2)),Gd(B)))
			q.push({B,i});
	while(q.size()){
		auto it=q.front();q.pop();
		if(vis[Gd(it.p)][it.dir])continue;
		//cout<<it.p.x<<' '<<it.p.y<<' '<<Mv(it.p,it.dir).x<<' '<<Mv(it.p,it.dir).y<<endl;
		vis[Gd(it.p)][it.dir]=1;
		if(cm(it.p,it.dir))
			q.push({Mv(it.p,it.dir),it.dir});
		for(int i=0;i<4;i++)if(i!=it.dir)
			if(cm(it.p,i)&&cm(it.p,it.dir^2)&&cm(it.p,i^2)
				&&!Check(Gd(Mv(it.p,i^2)),Gd(Mv(it.p,it.dir^2)),Gd(it.p)))
					q.push({Mv(it.p,i),i});
	}
}
int main(){
	cin>>n>>m>>q;Ic=n*m;
	memset(c,1,sizeof(c));
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			cin>>b[i][j],c[i][j]=(b[i][j]=='#');
			if(b[i][j]=='A')A={i,j};
			else if(b[i][j]=='B')B={i,j};
		}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			if(c[i][j]==0)
			for(int k=0;k<4;k++)
				if(cm({i,j},k))
					E[Gd({i,j})].push_back(Gd(Mv({i,j},k)));
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			if(c[i][j]==0&&!dfn[Gd({i,j})])
				Tarjan(Gd({i,j}),0);
	dfs1(Gd(A),0),dfs2(Gd(A),0);
	//cout<<Check(12,13,27)<<endl;
	//cout<<Check(11,14,33)<<endl;
	//cout<<Check(11,14,29)<<endl;
	if(Dfn[Gd(B)])bfs();
	for(int i=1,R,C;i<=q;i++){
		cin>>R>>C;
		if(R==B.x&&C==B.y)puts("YES");
		else {
			bool flag=0;
			for(int j=0;j<4;j++)
				flag|=vis[Gd({R,C})][j];
			puts(flag?"YES":"NO");
		}
	}
}
```
