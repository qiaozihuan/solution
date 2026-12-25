# 思路
这显然是一个最短路问题，考虑两种边的连法。

对于区间连边，线段树优化建图即可。不再赘述。

对于每个点的连边，不难发现是一个绝对值函数，考虑李超线段树维护。

这里以迪杰斯特拉算法为例，我们把通过线段树优化建图的边找到的可行节点存在堆里，而在李超线段树上维护全局最小节点，每次找当前最短节点时，只需要对比堆中的最小节点与李超线段树上最小点即可。

难点就在如何维护李超树最小值，我们考虑每个节点只能被访问一遍，并且有些节点已经操作过了。

考虑忽略第二个要求，因为这个可以在外部简单解决。

对于第一个，我们只要保证每个节点只被找到一次即可。对于每个节点，我们维护一个删除标记。对删除标记的维护是简单的。

此外，我们考虑维护最左侧未被删除的点和最右侧未被删除的点，从而计算出当前节点储存的直线能产生的最小值。将其与两子节点的最小值进行比较即可。

此外，因为要储存方案，因此李超树内对每一条线维护其来自哪一个节点。

不寻常的，插入和删除时，我们维护区间最小值会有困难。因此，我们考虑沿路把当前的线段 `pushdown` 下去，然后直接从子节点更新区间最小值即可。因为你需要考虑一个位置的最小值可能是其到根节点沿路的任何一条线段，一个区间内最小值也不一定是最两侧的点（考虑多条线段可以产生“波浪形”）。这么做是很方便的。

# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef unsigned long long ull;
typedef __int128 i128;
typedef double db;
typedef long double ld;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef pair<int,ll> pil;
typedef pair<ll,int> pli;
template <typename Type>
using vec=vector<Type>;
template <typename Type>
using grheap=priority_queue<Type>;
template <typename Type>
using lrheap=priority_queue<Type,vector<Type>,greater<Type> >;
#define fir first
#define sec second
#define pub push_back
#define pob pop_back
#define puf push_front
#define pof pop_front
#define chmax(a,b) a=max(a,b)
#define chmin(a,b) a=min(a,b)
#define rep(i,x,y) for(int i=(x);i<=(y);i++)
#define per(i,x,y) for(int i=(x);i>=(y);i--)
#define repl(i,x,y) for(int i=(x);i<(y);i++)
#define file(f) freopen(#f".in","r",stdin);freopen(#f".out","w",stdout);

const int inf=0x3f3f3f3f;
const ll INF=0x3f3f3f3f3f3f3f3f;
const int mod=1e9+7/*998244353*/;

const int N=5e4+5,M=5e4*4+5;

int n,m;
ll v[N];

int be;

int lcnt;
struct line{
	ll k,b;
	ll y(ll x){return k*x+b;}
}ls[N<<1];
struct lsegment{
	int dat[M];
	ll mn[M];
	bool del[M];
	int L[M],R[M];
	int from[M];
	void build(int x=1,int l=1,int r=n){
		mn[x]=INF;
		L[x]=l,R[x]=r;
		if(l==r)return;
		int m=l+r>>1;
		build(x<<1,l,m);
		build(x<<1|1,m+1,r);
	}
	void pushup(int x,int l,int r){
		if(del[x])return;
		if(l==r){
			if(dat[x])mn[x]=ls[dat[x]].y(l);
			else mn[x]=INF;
			return;
		}
		if(del[x<<1]&&del[x<<1|1]){
			del[x]=1;mn[x]=INF;
			return;
		}
		L[x]=(del[x<<1]?L[x<<1|1]:L[x<<1]);
		R[x]=(del[x<<1|1]?R[x<<1]:R[x<<1|1]);
		mn[x]=min(mn[x<<1],mn[x<<1|1]);
		if(dat[x])chmin(mn[x],min(ls[dat[x]].y(L[x]),ls[dat[x]].y(R[x])));
	}
	void update(int id,int fr,int x,int l,int r){
		if(del[x])return;
		if(!dat[x]){
			dat[x]=id;
			from[x]=fr;
			return pushup(x,l,r);
		}
		int m=l+r>>1;
		if(ls[id].y(m)<ls[dat[x]].y(m))swap(dat[x],id),swap(from[x],fr);
		if(ls[id].y(L[x])<ls[dat[x]].y(L[x]))update(id,fr,x<<1,l,m);
		if(ls[id].y(R[x])<ls[dat[x]].y(R[x]))update(id,fr,x<<1|1,m+1,r);
		pushup(x,l,r);
	}
	void pushdown(int x,int l,int r){
		if(del[x])return;
		if(!dat[x])return;
		int m=l+r>>1;
		update(dat[x],from[x],x<<1,l,m);
		update(dat[x],from[x],x<<1|1,m+1,r);
		dat[x]=from[x]=0;
		pushup(x,l,r);
	}
	void insert(int lq,int rq,int id,int fr,int x=1,int l=1,int r=n){
		if(del[x])return;
		if(lq<=l&&r<=rq)return update(id,fr,x,l,r);
		int m=l+r>>1;
		pushdown(x,l,r);
		if(lq<=m)insert(lq,rq,id,fr,x<<1,l,m);
		if(m<rq)insert(lq,rq,id,fr,x<<1|1,m+1,r);
		pushup(x,l,r);
	}
	int get(int x=1,int l=1,int r=n){
		if(l==r){
			del[x]=1;mn[x]=INF;
			return x;
		}
		int m=l+r>>1;
		pushdown(x,l,r);
		int res;
		if(del[x<<1|1])res=get(x<<1,l,m);
		else if(del[x<<1])res=get(x<<1|1,m+1,r);
		else{
			if(mn[x<<1]<mn[x<<1|1])res=get(x<<1,l,m);
			else res=get(x<<1|1,m+1,r);
		}
		pushup(x,l,r);
		return res;
	}
}lseg;

bool leaf[N*2*2];
int to[N*2*2],id[N];

int dcnt;
int lson[N*2*2],rson[N*2*2];

vec<pil> g[N*2*2];
void build(int &x,int l=1,int r=n){
	if(!x)x=++dcnt;
	if(l==r){
		g[x].pub({n*2+x,0});
		if(l==1)be=x;
		leaf[x]=1;
		to[x]=l;id[l]=x;
		return;
	}
	int m=l+r>>1;
	build(lson[x],l,m);
	build(rson[x],m+1,r);
	g[x].pub({lson[x],0});g[x].pub({rson[x],0});
	g[n*2+lson[x]].pub({n*2+x,0});g[n*2+rson[x]].pub({n*2+x,0});
}

void added(int s,int tl,int tr,ll w,int x=1,int l=1,int r=n){
	if(tl<=l&&r<=tr){
		g[s].pub({x,w});
		return;
	}
	int m=l+r>>1;
	if(tl<=m)added(s,tl,tr,w,lson[x],l,m);
	if(m<tr)added(s,tl,tr,w,rson[x],m+1,r);
}
void adde(int sl,int sr,int tl,int tr,ll w,int x=1,int l=1,int r=n){
	if(sl<=l&&r<=sr){
		added(n*2+x,tl,tr,w);
		return;
	}
	int m=l+r>>1;
	if(sl<=m)adde(sl,sr,tl,tr,w,lson[x],l,m);
	if(m<sr)adde(sl,sr,tl,tr,w,rson[x],m+1,r);
}

bool vis[N*2*2];

ll dis[M];int lst[M];
lrheap<pli> pq;
void dij(){
	memset(dis,0x3f,sizeof(dis));
	dis[be]=0;
	pq.push({dis[be],be});
	int now;
	while(!pq.empty()||lseg.mn[1]!=INF){
		if(pq.empty()||lseg.mn[1]<pq.top().fir){
			ll d=lseg.mn[1];
			int x=lseg.get();
			now=id[lseg.L[x]];
			if(vis[now])continue;
			dis[now]=d;
			lst[now]=lseg.from[x];
		}else{
			auto tp=pq.top();pq.pop();
			now=tp.sec;
			if(vis[now])continue;
		}
		vis[now]=1;
		for(auto p:g[now]){
			auto nxt=p.fir;auto val=p.sec;
			if(dis[nxt]>dis[now]+val){
				dis[nxt]=dis[now]+val;
				if(leaf[now])lst[nxt]=to[now];
				else lst[nxt]=lst[now];
				pq.push({dis[nxt],nxt});
			}
		}
		if(leaf[now]){
			if(!v[to[now]])continue;
			if(to[now]>1){
				++lcnt;
				ls[lcnt].k=-v[to[now]];
				ls[lcnt].b=to[now]*v[to[now]]+dis[now];
				lseg.insert(1,to[now]-1,lcnt,to[now]);
			}
			if(to[now]<n){
				++lcnt;
				ls[lcnt].k=v[to[now]];
				ls[lcnt].b=-to[now]*v[to[now]]+dis[now];
				lseg.insert(to[now]+1,n,lcnt,to[now]);
			}
		}
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	rep(i,1,n)cin>>v[i];
	int t=0;build(t);
	lseg.build();
	rep(i,1,m){
		int sl,sr,tl,tr;ll w;
		cin>>sl>>sr>>tl>>tr>>w;
		adde(sl,sr,tl,tr,w);
	}
	dij();
	if(dis[id[n]]==INF)cout<<-1,exit(0);
	stack<int> ans;
	for(int i=n;1;i=lst[id[i]]){
		ans.push(i);
		if(i==1)break;
	}
	cout<<dis[id[n]]<<"\n"<<ans.size()<<"\n";
	while(!ans.empty())cout<<ans.top()<<" ",ans.pop();
	return 0;
}
```
