题意已经够简洁了不再赘述。

思路：

很容易想到二分升级后的最低速度 $mid$。

考虑什么情况下可以满足条件，显然我们需要把速度小于 $mid$ 的道路升级，且这些道路升级后的速度都不小于 $mid$，花费的价钱不超过 $e$。

考虑两个条件怎么判断，我们可以先将速度离散化，套路的树链剖分，然后以速度为下标建主席树，以 dfn 序建线段树。版本 $x$ 表示将速度小于 $x$ 的道路都升级，升级后的道路速度改为  $s$，价钱为 $c$，否则速度仍为 $v$，花费价钱为 $0$。维护路径上的花费之和以及最小的道路速度，判断是否都满足条件即可。

时间复杂度 $\mathcal{O}(q \log ^ 3 n)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1e5+5;
#define ll long long
inline int max(int lty,int yzl){return lty>yzl?lty:yzl;}
inline int min(int lty,int yzl){return lty<yzl?lty:yzl;}
inline ll max(ll lty,ll yzl){return lty>yzl?lty:yzl;}
inline ll min(ll lty,ll yzl){return lty<yzl?lty:yzl;}
const int INF=0x3f3f3f3f;
int n;
struct edges{
	int to;
	int v,c,s;
};
vector<edges>g[N];
vector<int>pos[N<<1];
int px[N<<1],len;
int dep[N],fa[N],siz[N],son[N];
int dfn[N],rnk[N],dcnt,top[N];
int v[N],c[N],s[N];
void dfs1(int x,int f){
	dep[x]=dep[f]+1;fa[x]=f;siz[x]=1;
	for(edges i:g[x]){
		int y=i.to;
		if(y==f)continue;
		v[y]=i.v;c[y]=i.c;s[y]=i.s;
		pos[v[y]].push_back(y);
		dfs1(y,x);
		siz[x]+=siz[y];
		siz[son[x]]<siz[y]&&(son[x]=y);
	}
	return;
}
void dfs2(int x,int t){
	dfn[x]=++dcnt;rnk[dcnt]=x;top[x]=t;
	if(!son[x])return;
	dfs2(son[x],t);
	for(edges i:g[x]){
		int y=i.to;
		if(y==fa[x]||y==son[x])continue;
		dfs2(y,y);
	}
	return;
}
ll sum[N<<5];
int mi[N<<5],ls[N<<5],rs[N<<5];
int rt[N],rtid[N<<1],cnt;
inline void push_up(int x){
	mi[x]=min(mi[ls[x]],mi[rs[x]]);
	sum[x]=sum[ls[x]]+sum[rs[x]];
	return;
}
void build(int &x,int l,int r){
	x=++cnt;
	if(l==r)return void(mi[x]=v[rnk[l]]);
	int mid=l+r>>1;
	build(ls[x],l,mid);
	build(rs[x],mid+1,r);
	push_up(x);
	return;
}
void add(int &x,int lx,int l,int r,int k){
	x=++cnt;
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(l==r)return (void)(mi[x]=s[rnk[l]],sum[x]=c[rnk[l]]);
	int mid=l+r>>1;
	if(k<=mid)add(ls[x],ls[lx],l,mid,k);
	else add(rs[x],rs[lx],mid+1,r,k);
	push_up(x);
	return;
}
pair<int,ll> operator^(pair<int,ll> x,pair<int,ll> y){
	return {min(x.first,y.first),x.second+y.second};
}
pair<int,ll> queryMi_Sum(int x,int nowl,int nowr,int l,int r){
	if(l>r)return {INF,0};
	if(l<=nowl&&nowr<=r)return {mi[x],sum[x]};
	int mid=nowl+nowr>>1;
	if(l>mid)return queryMi_Sum(rs[x],mid+1,nowr,l,r);
	if(mid>=r)return queryMi_Sum(ls[x],nowl,mid,l,r);
	return queryMi_Sum(ls[x],nowl,mid,l,r)^queryMi_Sum(rs[x],mid+1,nowr,l,r);
}
inline bool check(int x,int y,ll e,int mid){
	ll res=0;int mi=INF;
	pair<int,ll>cnt;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		cnt=queryMi_Sum(rt[rtid[mid]],1,n,dfn[top[x]],dfn[x]);
		res+=cnt.second;
		mi=min(mi,cnt.first);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	cnt=queryMi_Sum(rt[rtid[mid]],1,n,dfn[x]+1,dfn[y]);
	res+=cnt.second;
	mi=min(mi,cnt.first);
	return mi>=mid&&res<=e;
}
inline int query(int x,int y,ll e){
	int l=1,r=len+1,mid;
	while(l<r){
		mid=l+r>>1;
		check(x,y,e,mid)?l=mid+1:r=mid;
	}
	return px[r-1];
}
int main(){
	IOS;
	cin>>n;
	for(int i=1;i<n;++i){
		int x,y,v,c,s;
		cin>>x>>y>>v>>c>>s;
		g[x].push_back(edges{y,v,c,s});
		g[y].push_back(edges{x,v,c,s});
		px[++len]=v;px[++len]=s;
	}
	sort(px+1,px+len+1);
	len=unique(px+1,px+len+1)-px-1;
	for(int i=1;i<=n;++i){
		int gnum=g[i].size();
		for(int j=0;j<gnum;++j)
			g[i][j].v=lower_bound(px+1,px+len+1,g[i][j].v)-px,
			g[i][j].s=lower_bound(px+1,px+len+1,g[i][j].s)-px;
	}
	dfs1(1,0);
	dfs2(1,1);
	build(rt[0],1,n);
	int now=0;
	for(int i=1;i<=len;++i){
		rtid[i]=now;
		for(int j:pos[i])
			++now,add(rt[now],rt[now-1],1,n,dfn[j]);
	}
	int _;cin>>_;
	while(_--){
		int x,y;ll e;
		cin>>x>>y>>e;
		cout<<query(x,y,e)<<endl;
	}
	return 0;
}
```

[记录](https://www.luogu.com.cn/record/264934562)。
