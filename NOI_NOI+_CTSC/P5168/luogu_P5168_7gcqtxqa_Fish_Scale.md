### 大意
给定一个无向图，每个节点有一个颜色（即宝石），xtq 可以在权值（即怪物血量）小于血量的边上移动。

$opt = 1$ 时颜色修改。

$opt = 2$ 时求 $(x,y)$ 间最小边权最大值路径。

$opt = 3$ 时求合法连通块颜色数。
## 解析
首先由最大权值限制 $y$ 可以想到对这个图建一个 kruskal 重构树，即在跑 kruscal 时将连接的边当作点分别对左右集合连边合成一个二叉树，重构树第一个包含节点 $x$ 且权值（即边权，子树最大值）满足 $w\le y$ 的子树的叶子节点就是合法点集，我们的修改操作用 dfn 序就可以拍成序列。此时我们的问题就变成带修改求区间颜色数。

考虑带修莫队，带修莫队是什么，其实就是将修改操作转化为时间轴的修改操作然后跑三维莫队，因为我们对端点的修改操作是简单的。

求最小边权最大值路径，就是找 LCA，LCA 位置的节点代表的边权就是答案。

```cpp
#include<bits/stdc++.h>
//#define int long long 
using namespace std;
const int N=2e6+10;
int n,m,q,a[N],w[N],ans_ar[N],mp_size;
unordered_map<int,int>mp; 
int opt,x,y;
struct Edge{
	int u,v,w;
	bool operator <(const Edge &x)const{return w<x.w ;}
}e[N],edge[N];
int head[N],edge_size;
void add(int u,int v,int w){
	edge[++edge_size]=Edge{head[u],v,w};
	head[u]=edge_size;
}
int f[N];
int find(int x){
	return x==f[x]?x:f[x]=find(f[x]);
}
int son[N],fa[N][20],sz[N],top[N],dfn[N],depth[N],dfn_size,rdfn[N],lg[N];
void dfs1(int x,int f){
	fa[x][0]=f;
	depth[x]=depth[f]+1;
	sz[x]=1;
    for(int i=1;i<=lg[depth[x]];i++)fa[x][i]=fa[fa[x][i-1]][i-1];
	for(int i=head[x];i;i=edge[i].u ){
		int y=edge[i].v ;
		if(y==f)continue;
		dfs1(y,x);
		sz[x]+=sz[y];
		if(sz[y]>sz[son[x]])son[x]=y;
	}
} 
void dfs2(int x,int f){
	top[x]=f;
	dfn[x]=++dfn_size;
	rdfn[dfn_size]=x;
	if(!son[x])return ;
	dfs2(son[x],f);
	for(int i=head[x];i;i=edge[i].u ){
		int y=edge[i].v ;
		if(y==fa[x][0]||y==son[x])continue;
		dfs2(y,y);
	}
}
int LCA(int x,int y){
	while(top[x]!=top[y]){
		if(depth[top[x]]<depth[top[y]])swap(x,y);
		x=fa[top[x]][0];
	}
	if(depth[x]>depth[y])swap(x,y);
	return x; 
}
int LCW(int x,int y){
  //  cout<<x<<'\n';
	for(int i=lg[depth[x]]+1;i>=0;i--){
		if(fa[x][i]!=0&&w[fa[x][i]]<=y)x=fa[x][i];
	}
	return x;
}
struct Q{
	int l,r,t,id;
}qr[N],qq[N];
int qr_size,qq_size;
int cnt[N],ans,ll=1,rr,tt;
void ins(int x){
	if(a[rdfn[x]]==0)return ;
	if(!cnt[a[rdfn[x]]])ans++;
	cnt[a[rdfn[x]]]++;
}
void del(int x){
	if(a[rdfn[x]]==0)return ;
	cnt[a[rdfn[x]]]--;
	if(!cnt[a[rdfn[x]]])ans--;
}
void upd(int x){
	if(ll<=qr[x].l &&qr[x].l <=rr)del(qr[x].l );
	swap(a[rdfn[qr[x].l ]],qr[x].r );
	if(ll<=qr[x].l&&qr[x].l <=rr)ins(qr[x].l );
}
int B;
bool cmp(Q x,Q y){
	return x.l /B!=y.l/B?x.l <y.l :x.r/B!=y.r /B ?x.r <y.r :x.t!=y.t?x.t<y.t :x.id<y.id  ;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	B=pow(q,0.6666);
	for(int i=1;i<=n;i++){
		cin>>a[i],f[i]=i;
		if(!mp[a[i]])mp[a[i]]=++mp_size;
		a[i]=mp[a[i]];
	}
	for(int i=1;i<=m;i++)cin>>e[i].u >>e[i].v >>e[i].w ;
	sort(e+1,e+1+m);
	int cnt=n-1;
	for(int i=1;i<=m;i++){
		int fu=find(e[i].u ),fv=find(e[i].v );
		if(fu==fv)continue;
		n++;
		f[fu]=f[fv]=f[n]=n;
		w[n]=e[i].w ;
		add(n,fu,e[i].w );
		add(n,fv,e[i].w );
		if(!(--cnt))break; 
	}
	for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
	dfs1(n,0);
	dfs2(n,n);
    // for(int i=1;i<=n;i++)cout<<w[i]<<' ';cout<<'\n';
    // for(int i=1;i<=n;i++)cout<<fa[i][0]<<' ';cout<<'\n';
    // for(int i=1;i<=n;i++)cout<<sz[i]<<' ';cout<<'\n';
    // for(int i=1;i<=n;i++)cout<<depth[i]<<' ';cout<<'\n';
	for(int i=1;i<=q;i++){
		cin>>opt>>x>>y;
		ans_ar[i]=-1;
		switch(opt){
			case 1:{
				if(!mp[y])mp[y]=++mp_size;
				y=mp[y];
				qr[++qr_size]=Q{dfn[x],y,qr_size,i};
				break;
			}
			case 2:{
                int lca=LCA(x,y);
				ans_ar[i]=w[lca];
				break;
			}
			case 3:{
				int lcw=LCW(x,y);
				qq[++qq_size]=Q{dfn[lcw],dfn[lcw]+sz[lcw]-1,qr_size,i};
				break;
			}
		}
	}
	sort(qq+1,qq+1+qq_size,cmp);
	for(int i=1;i<=qq_size;i++){
		while(ll<qq[i].l )del(ll++);
		while(ll>qq[i].l )ins(--ll);
		while(rr>qq[i].r )del(rr--);
		while(rr<qq[i].r )ins(++rr);
		while(tt<qq[i].t )upd(++tt);
		while(tt>qq[i].t )upd(tt--);
		ans_ar[qq[i].id ]=ans;
	}
	for(int i=1;i<=q;i++){
		if(ans_ar[i]!=-1)cout<<ans_ar[i]<<'\n';
	}
} 

```
