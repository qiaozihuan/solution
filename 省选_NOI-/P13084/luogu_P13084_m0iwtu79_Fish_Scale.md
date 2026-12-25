### 前言
蒟蒻的第一篇紫题题解。

模拟赛的题调了好久，一道~好芬~题。
### 正文
首先由最大权值限制 $L_{i,j}$ 可以想到对这个网格图建一个 kruskal 重构树，即在跑 kruscal 时将连接的边当作点分别对左右集合连边合成一个二叉树，重构树第一个包含节点 $(X_q,Y_q)$ 且权值（即边权,子树最大值）满足 $w\le L_q$ 的子树的叶子节点就是能打败的宝可梦训练家的集合，我们的修改操作用 dfn 序就可以拍成序列。此时我们的问题就变成带修改求区间颜色数。

考虑带修莫队，带修莫队是什么，其实就是将修改操作转化为时间轴的修改操作然后跑三维莫队，因为我们对端点的修改操作是简单的。
### code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+10;
int r,c,q,x,y,t,op;
int p[N],l[N],node_size;
int f[N],fa[N][30],depth[N],lg[N];
int find(int x){
	return x==f[x]?x:f[x]=find(f[x]);
}
inline int get(int x,int y){
	return (x-1)*c+(y-1)+1;
}
struct Edge{
	int u,v,w;
	const bool operator<(const Edge &x)const{return w<x.w;}
}e[N],edge[N];
int e_size,edge_size,head[N];
void add(int u,int v){
	edge[++edge_size]=Edge{head[u],v,0};
	head[u]=edge_size;
}
int dfn[N],dfn_size,rdfn[N],sz[N];
void dfs(int x){
	dfn[++dfn_size]=x;
	rdfn[x]=dfn_size;
	depth[x]=depth[fa[x][0]]+1;
	sz[x]=1;
	for(int i=1;i<=lg[depth[x]];i++)fa[x][i]=fa[fa[x][i-1]][i-1];
	for(int i=head[x];i;i=edge[i].u ){
		int y=edge[i].v ;
		if(y==fa[x][0])continue;
		dfs(y);
		sz[x]+=sz[y];
	}
}
int get_root(int x,int y){
	if(y<l[x])return -1;
	for(int i=lg[depth[x]];i>=0;i--){
		if(l[fa[x][i]]<=y&&fa[x][i]!=0)x=fa[x][i];
	}
	return x;
}
struct Q{
	int x,y,t,id;
}qq[N],qr[N];
int qq_size,qr_size;
int vis[N],ll=1,rr=0,tt=0,cnt[N],ans,B,ans_array[N];
bool cmp(Q x,Q y){
	return x.x/B!=y.x/B?x.x <y.x :x.y/B!=y.y/B?x.y <y.y :x.t!=y.t?x.t <y.t :x.id<y.id  ; 
}
void add(int x){
	if(p[dfn[x]]==0)return ;
	if(cnt[p[dfn[x]]]==0)ans++; 
	cnt[p[dfn[x]]]++;
}
void del(int x){
	if(p[dfn[x]]==0)return ;
	cnt[p[dfn[x]]]--;
	if(cnt[p[dfn[x]]]==0)ans--;
}
void upd(int x){
	if(ll<=rdfn[qr[x].x ]&&rdfn[qr[x].x]<=rr)del(rdfn[qr[x].x] );
	swap(p[qr[x].x ],qr[x].y );
	if(ll<=rdfn[qr[x].x] &&rdfn[qr[x].x]<=rr)add(rdfn[qr[x].x] );
}
signed  main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>r>>c>>q;
	for(int i=1;i<=r;i++){
		for(int j=1;j<=c;j++){
			cin>>l[get(i,j)];
		}
	}
	for(int i=1;i<=r;i++){
		for(int j=1;j<=c;j++){
			cin>>p[get(i,j)];
		}
	}
	for(int i=1;i<=r;i++){
		for(int j=1;j<=c;j++){
			node_size++;
			f[node_size]=node_size;
			if(i-1)e[++e_size]=Edge{get(i-1,j),get(i,j),max(l[get(i,j)],l[get(i-1,j)])};
			if(j-1)e[++e_size]=Edge{get(i,j-1),get(i,j),max(l[get(i,j)],l[get(i,j-1)])};
		}
	}
//	for(int i=1;i<=r;i++){
//		for(int j=1;j<=c;j++)cout<<get(i,j)<<' ' ;cout<<'\n';
//	}
//	cout<<"e_size"<<e_size<<'\n';
	sort(e+1,e+1+e_size);
	for(int i=1,e_cnt=0;i<=e_size;i++){
		int fu=find(e[i].u );
		int fv=find(e[i].v );
		if(fu==fv)continue;
		//cout<<e[i].u <<' '<<e[i].v <<' '<<e[i].w <<'\n';
		node_size++;
		l[node_size]=e[i].w ;
		f[node_size]=node_size;
		fa[fv][0]=f[fv]=fa[fu][0]=f[fu]=node_size;
		
		add(node_size,fu);
		add(node_size,fv);
		if((++e_cnt)==r*c-1)break;
	}
	for(int i=2;i<=node_size;i++)lg[i]=lg[i>>1]+1;
	dfs(node_size);
	for(int i=1;i<=q;i++){
		cin>>op>>y>>x>>t;
		if(op==1){
			qr[++qr_size]=Q{get(x,y),t}; 
		}else{
			int root=get_root(get(x,y),t);
			if(root==-1)qq[++qq_size]=Q{-1,-1,-1,qq_size};
			else qq[++qq_size]=Q{rdfn[root],rdfn[root]+sz[root]-1,qr_size,qq_size};
		}
	}
	B=pow(node_size,0.66666);
	sort(qq+1,qq+1+qq_size,cmp);
	for(int i=1;i<=qq_size;i++){
		if(qq[i].x ==-1&&qq[i].y==-1){
			ans_array[qq[i].id ]=0;
			continue;
		}
		while(ll<qq[i].x )del(ll++);
		while(ll>qq[i].x )add(--ll);
		while(rr>qq[i].y )del(rr--);
		while(rr<qq[i].y )add(++rr);
		while(tt<qq[i].t )upd(++tt);
		while(tt>qq[i].t )upd(tt--);
		ans_array[qq[i].id ]=ans;
	}
	for(int i=1;i<=qq_size;i++){
		cout<<ans_array[i]<<'\n';
	}
}
```
