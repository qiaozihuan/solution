### [P14380 【MX-S9-T3】「LAOI-16」天外来物](https://www.luogu.com.cn/problem/P14380)

**标签：扫描线，线段树，dfs 序**

### Solution

先考虑这个本质不同的 $[l,r]$ 意味着什么，很难不发现对于一个固定的 $r$，与每个 $l$ 构成的区间是否能够构成贡献是单调的。

换言之，对于每个 $r$ 都存在一个 $lt_r$ 使得任意 $lt_r\le l\le r$ 的 $[l,r]$ 构成贡献，与此同时任意 $1\le l<lt_r$ 的 $[l,r]$ 无法构成贡献。

同理每个 $l$ 也存在这样一个 $rt_l$。考虑预处理 $lt,rt$，以 $lt$ 为例，一个点无效当且仅当它在比它下标小的两点构成的路径上，可以考虑按下标从小到大把点加入树，每次查询所有子树中的 $\max$ 的次大值即可。

然后就可以转化成这样一个偏序问题：

- $L\le l\le r\le R$

- $l\ge lt_r$

- $r\le rt_l$

这个把询问挂 $R$ 上，按 $r$ 扫描线一下就好了。

具体来讲，可以考虑把 $l$ 挂在 $rt_l+1$ 上，表示由合法变为不合法，显然每个 $l$ 最多变化一次。每次扫到一个 $r$ 相当于把 $l$ 是否合法这个 $0/1$ 值累加到 $[lt_r,r]$ 区间上，这个可以线段树轻松维护。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
using namespace std;
const int INF=1e18;
struct star{
	int next,to;
}e[N];
struct node{
	int l,id;
};
struct tree{
	int v;
}t[N<<1];
struct tree2{
	int v,lz,s;
}t2[N<<1];
priority_queue<int>q;
vector<node>vt[N];
vector<int>vl[N];
int n,m,a[N],head[N],cnt,tp[N],lt[N],rt[N];
int fa[N],dep[N],dfn[N],siz[N],son[N],tot,ans[N];
void add(int u,int v){
	e[++cnt].next=head[u];
	head[u]=cnt;
	e[cnt].to=v;
}
void dfs1(int x,int f){
	fa[x]=f,dep[x]=dep[f]+1,siz[x]=1;
	for(int i=head[x];i;i=e[i].next){
		int y=e[i].to;
		if(y==f) continue;
		dfs1(y,x),siz[x]+=siz[y];
		if(siz[y]>siz[son[x]]) son[x]=y;
	}
}
void dfs2(int x,int f){
	tp[x]=f,dfn[x]=++tot;
	if(son[x]) dfs2(son[x],f);
	for(int i=head[x];i;i=e[i].next){
		int y=e[i].to;
		if(y==fa[x]||y==son[x]) continue;
		dfs2(y,y);
	}
}
void push_up(int p){
	t[p].v=max(t[p<<1].v,t[p<<1|1].v);
}
void modify(int p,int l,int r,int x,int v){
	if(l==r){t[p].v=v;return;}
	int mid=l+r>>1;
	if(x<=mid) modify(p<<1,l,mid,x,v);
	else modify(p<<1|1,mid+1,r,x,v);
	push_up(p);
}
int query(int p,int l,int r,int L,int R,int op){
	if(L>R) return (op?-INF:0);
	if(L<=l&&r<=R) return t[p].v;
	int mid=l+r>>1,res=-INF;
	if(L<=mid) res=max(res,query(p<<1,l,mid,L,R,op));
	if(R>mid) res=max(res,query(p<<1|1,mid+1,r,L,R,op));
	return res;
}
void clr(int p,int l,int r){
	t[p].v=-INF;
	if(l==r) return;
	int mid=l+r>>1;
	clr(p<<1,l,mid);
	clr(p<<1|1,mid+1,r);
}
void build(int p,int l,int r){
	t2[p].s=r-l+1;
	if(l==r) return;
	int mid=l+r>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
}
void push_up2(int p){
	t2[p].s=t2[p<<1].s+t2[p<<1|1].s;
	t2[p].v=t2[p<<1].v+t2[p<<1|1].v;
}
void push_down(int p){
	t2[p<<1].lz+=t2[p].lz;
	t2[p<<1].v+=t2[p<<1].s*t2[p].lz;
	t2[p<<1|1].lz+=t2[p].lz;
	t2[p<<1|1].v+=t2[p<<1|1].s*t2[p].lz;
	t2[p].lz=0;
}
void change(int p,int l,int r,int x){
	if(l==r){t2[p].s=0;return;}
	int mid=l+r>>1; push_down(p);
	if(x<=mid) change(p<<1,l,mid,x);
	else change(p<<1|1,mid+1,r,x);
	push_up2(p);
}
void modify2(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R){t2[p].lz++,t2[p].v+=t2[p].s;return;}
	int mid=l+r>>1; push_down(p);
	if(L<=mid) modify2(p<<1,l,mid,L,R);
	if(R>mid) modify2(p<<1|1,mid+1,r,L,R);
	push_up2(p);
}
int query2(int p,int l,int r,int L,int R){
	if(L<=l&&r<=R) return t2[p].v;
	int mid=l+r>>1,res=0; push_down(p);
	if(L<=mid) res+=query2(p<<1,l,mid,L,R);
	if(R>mid) res+=query2(p<<1|1,mid+1,r,L,R);
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		add(u,v),add(v,u);
	}
	dfs1(1,0),dfs2(1,1);
	for(int i=1;i<=n;i++){
		for(int j=head[i];j;j=e[j].next){
			int y=e[j].to;
			if(y==fa[i]) continue;
			q.push(query(1,1,n,dfn[y],dfn[y]+siz[y]-1,0));
		}
		q.push(max(query(1,1,n,1,dfn[i]-1,0),query(1,1,n,dfn[i]+siz[i],n,0)));
		q.push(0),q.pop(),lt[i]=q.top();
		while(!q.empty()) q.pop();
		modify(1,1,n,dfn[i],i);
	}
	clr(1,1,n);
	for(int i=n;i;i--){
		for(int j=head[i];j;j=e[j].next){
			int y=e[j].to;
			if(y==fa[i]) continue;
			q.push(query(1,1,n,dfn[y],dfn[y]+siz[y]-1,1));
		}
		q.push(max(query(1,1,n,1,dfn[i]-1,1),query(1,1,n,dfn[i]+siz[i],n,1)));
		q.push(-INF),q.pop(),rt[i]=-q.top();
		while(!q.empty()) q.pop();
		modify(1,1,n,dfn[i],-i);
	}
	for(int i=1,l,r;i<=m;i++){
		cin>>l>>r;
		vt[r].push_back(node{l,i});
	}
	for(int i=1;i<=n;i++){
		if(rt[i]!=INF) vl[rt[i]].push_back(i);
	}
	build(1,1,n);
	for(int i=1;i<=n;i++){
		for(int v:vl[i]) change(1,1,n,v);
		modify2(1,1,n,lt[i]+1,i);
		for(node v:vt[i]) ans[v.id]=query2(1,1,n,v.l,i);
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
	return 0;
}
```
