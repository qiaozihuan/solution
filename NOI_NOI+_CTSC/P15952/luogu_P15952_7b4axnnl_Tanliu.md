## [旋转齿轮](https://www.luogu.com.cn/problem/P15952)

[更好的阅读体验](https://www.cnblogs.com/Tanliu/p/22892436)

#### 题目描述

有一棵 $n$ 个节点的树，每个节点是一个齿轮，一条边描述两个齿轮的接触关系。

有 $q$ 个操作，每个操作有两种：

1. 不改变角度地取下/放回某个齿轮

2. 将齿轮 $u$ 转动 $x$ 度，相邻的齿轮会反方向跟着转相同的角度

每次操作 $2$ 输出这次操作转动的齿轮数量乘转动角度。所有操作完成后输出所有齿轮的角度之和，角度对 $360$ 取模。

$1\leq n,q\leq 10^5$

#### 做法

令 $u$ 为 $v$ 所在连通块的最高点，如何刻画这个连通块？发现这个连通块的点都满足在 $u$ 子树内，且到根的路径上被取下的点个数相同。操作 $1,2$ 都与子树有关，在 dfn 序上建立线段树。

记 $c_u$ 表示 $u$ 到根的路径上有几个被取下的点，这棵线段树需要实现的功能是：

1. 区间加 $c$ 数组，单点查询 $c_u$。

2. 区间内 $c_u=D$ 的 $u$ 的权值加上 $v$，查询区间内 $c_u=D$ 的个数，单点查询点 $u$ 的权值。

这需要每个节点维护三个变量：

令 $p$ 为某个线段树区间，记 $S_p$ 表示线段树的根到 $p$ 的 $ad$ 之和。

令齿轮 $u$ 满足 $dfn_u\in p$，$q$ 表示 $u$ 在线段树上对应的区间（其实是一个点）。

第一个变量是 $ad$ 表示这个区间 $c$ 数组整体加 $ad$，标记不下传。由于标记不下传，那么 $c_u$ 等于 $S_q$。\
第二个变量是 $tag$ 表示这个区间中 $c_u=S_p$ 的点各自被加了多少，标记下传。\
第三个变量是 $cnt$ 表示这个区间中 $c_u=S_p$ 的点的个数。

然后就是具体实现，加油自己想。

现在我们还要对某个 $v$ 快速找到 $u$，看到有关维护点到根的路径的信息的可以想到重链剖分，直接维护区间最深被取下的点是两只 $\log$。讲讲单 $\log$ 做法，发现只有最深的有取下节点的重链是有用的，需要加速判断一条重链是否含有被取下的点，每条重链记录 $minn$ 表示最浅的被取下节点的 dfn 序，跳重链的时候根据 $minn$ 是否小于等于 $dfn_v$ 就能判断这条重链是否含有被取下的点了。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<vector>
using namespace std;
typedef long long ll;
const int N=1e5+5,M=20,inf=1061109567;
int add(int a){return a>=360?a-360:a;}
int n,Q,ans[N];
int fa[N][M+1],dep[N],siz[N],hson[N];
int belong[N],dfn[N],Cnt,_dfn[N],tail[N];
int minn[N];
vector<int>h[N];
void dfs1(int u,int fat){
	siz[u]=1;
	for(int i=0;i<h[u].size();i++){
		int v=h[u][i];
		if(v==fat)continue;
		fa[v][0]=u;dep[v]=dep[u]+1;
		for(int j=1;j<=M;j++)fa[v][j]=fa[fa[v][j-1]][j-1];
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[hson[u]])hson[u]=v;
	}
	return ;
}
void dfs2(int u,int fat){
	dfn[u]=++Cnt;_dfn[Cnt]=u;
	tail[belong[u]]=max(tail[belong[u]],Cnt);
	minn[belong[u]]=inf;
	if(hson[u]){
		belong[hson[u]]=belong[u];
		dfs2(hson[u],u);
	}
	for(int i=0;i<h[u].size();i++){
		int v=h[u][i];
		if(v==fat||v==hson[u])continue;
		belong[v]=v;
		dfs2(v,u);
	}
	return;
}
struct tree1{
	int mi[N<<2],mx[N<<2];
	void build(int id,int l,int r){
		mi[id]=inf;mx[id]=-inf;
		if(l==r)return;
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		build(ls,l,mid);build(rs,mid+1,r);
		return ;
	}
	void update(int id,int l,int r,int x,int y){
		if(l==r){
			if(y==0)mi[id]=mx[id]=l;
			else mi[id]=inf,mx[id]=-inf;
			return ;
		}
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		if(x<=mid)update(ls,l,mid,x,y);
		else update(rs,mid+1,r,x,y);
		mi[id]=min(mi[ls],mi[rs]);
		mx[id]=max(mx[ls],mx[rs]);
		return;
	}
	pair<int,int> query(int id,int l,int r,int x,int y){
		if(l>=x&&r<=y)return make_pair(mi[id],mx[id]);
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		if(x<=mid&&y>=mid+1){
			pair<int,int> a=query(ls,l,mid,x,y),b=query(rs,mid+1,r,x,y);
			a.first=min(a.first,b.first);
			a.second=max(a.second,b.second);
			return a;
		}
		if(x<=mid)return query(ls,l,mid,x,y);
		return query(rs,mid+1,r,x,y);
	}
}F;
int work(int u,int v){
	if(!v)return 0;
	while(belong[u]!=belong[v]){
		if(dep[belong[u]]>dep[belong[v]])swap(u,v);
		if(minn[belong[v]]<=dfn[v])return F.query(1,1,n,dfn[belong[v]],dfn[v]).second;
		v=fa[belong[v]][0];
	}
	if(dfn[u]>dfn[v])swap(u,v);
	int w=F.query(1,1,n,dfn[u],dfn[v]).second;
	if(w!=-inf)return w;
	return 0;
}
struct tree2{
	int sum[N<<2],ad[N<<2],cnt[N<<2];
	void build(int id,int l,int r){
		sum[id]=0,ad[id]=0,cnt[id]=r-l+1;
		if(l==r)return ;
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		build(ls,l,mid);build(rs,mid+1,r);
		return ;
	}
	void pushdown(int id,int ls,int rs){
		if(sum[id]){
			if(!ad[ls])sum[ls]=add(sum[ls]+sum[id]);
			if(!ad[rs])sum[rs]=add(sum[rs]+sum[id]);
			sum[id]=0;
		}
		return ;
	}
	int update(int id,int l,int r,int x,int y,int cur,int v){
		if(l>=x&&r<=y){
			if(cur^ad[id])return 0;
			return sum[id]=add(sum[id]+v),cnt[id];
		}
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1,sum=0;
		pushdown(id,ls,rs);
		if(x<=mid)sum+=update(ls,l,mid,x,y,cur-ad[id],v);
		if(y>=mid+1)sum+=update(rs,mid+1,r,x,y,cur-ad[id],v);
		return sum;
	}
	void pushup(int id,int ls,int rs){
		cnt[id]=0;
		if(!ad[ls])cnt[id]+=cnt[ls];
		if(!ad[rs])cnt[id]+=cnt[rs];
		return ;
	}
	void modify(int id,int l,int r,int x,int y,int v){
		if(l>=x&&r<=y){
			ad[id]+=v;
			return ;
		}
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		pushdown(id,ls,rs);
		if(x<=mid)modify(ls,l,mid,x,y,v);
		if(y>=mid+1)modify(rs,mid+1,r,x,y,v);
		pushup(id,ls,rs);
		return;
	}
	int qry(int id,int l,int r,int x){
		if(l==r)return ad[id];
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		pushdown(id,ls,rs);
		if(x<=mid)return qry(ls,l,mid,x)+ad[id];
		return qry(rs,mid+1,r,x)+ad[id];
	}
	void query(int id,int l,int r){
		if(l==r){
			ans[++Cnt]=sum[id];
			return ;
		}
		int mid=(l+r)>>1,ls=id<<1,rs=ls|1;
		pushdown(id,ls,rs);
		query(ls,l,mid);query(rs,mid+1,r);
		return ;
	}
}f;
int limto(int u,int top){
	for(int i=M;i>=0;i--)if(dep[fa[u][i]]>dep[top])u=fa[u][i];
	return u;
}
int lst[N];
int main(){
	freopen("gears.in","r",stdin);
	freopen("gears.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		h[u].push_back(v);
		h[v].push_back(u);
	}
	dep[1]=belong[1]=1;
	dfs1(1,-1);dfs2(1,-1);
	F.build(1,1,n);f.build(1,1,n);
	cin>>Q;
	while(Q--){
		int op,u,x;
		cin>>op>>u;
		if(op==1){
			F.update(1,1,n,dfn[u],0);minn[belong[u]]=F.query(1,1,n,dfn[belong[u]],tail[belong[u]]).first;
			f.modify(1,1,n,dfn[u],dfn[u]+siz[u]-1,1);
		}
		if(op==2){
			F.update(1,1,n,dfn[u],1);minn[belong[u]]=F.query(1,1,n,dfn[belong[u]],tail[belong[u]]).first;
			f.modify(1,1,n,dfn[u],dfn[u]+siz[u]-1,-1);
		}
		if(op==3){
			cin>>x;
			int v=work(1,fa[u][0]);v=limto(u,_dfn[v]);
			cout<<x*f.update(1,1,n,dfn[v],dfn[v]+siz[v]-1,f.qry(1,1,n,dfn[v]),((dep[u]&1)?360-x:x))<<"\n";
		}
	}
	Cnt=0;
	f.query(1,1,n);
	for(int i=1;i<=n;i++){
		if(dep[i]&1)ans[dfn[i]]=add(360-ans[dfn[i]]);
		ans[0]+=ans[dfn[i]];
	}
	cout<<ans[0];
	return 0;
}
```
