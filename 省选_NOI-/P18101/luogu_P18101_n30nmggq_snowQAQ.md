应该很容易想到维护每个颜色出现的时间，因为一个颜色出现以前是没有影响的。也就是说只需要知道一个颜色第一次被覆盖的时间就可以知道这种颜色存在的时间。

容易想到有覆盖一种颜色有两种情况。

考虑颜色 $i$ 被颜色 $j$ 覆盖的情况。这里拿 $o_i=0$ 举例。

- $o_j=0,x_j>x_i$
- $o_j=1,\max_{k=i}^j x_k[o_k=1]\ge x_j$

应该很容易理解。一种是相同颜色覆盖，另一种是两种不同颜色交叉起来覆盖。这两种情况的最小值就是答案了。

第一种情况使用单调栈维护就行。

对于第二种情况，找后缀 $\max$ 和 $\min$。

对于 $o_i=0$ 的点，找最近的能在另一边右边覆盖的 $o_j=1$ 的点就可以，$o_i=1$ 相反。

处理完了之后，就变成了扫描线。答案是 $[l,r]$ 的所有颜色减去被覆盖的颜色。然后扫描线记录一下被删除颜色就行。

:::success[代码]
```c++
#include<bits/stdc++.h>
#define lowbit(x) (x&-x)
using namespace std;
typedef unsigned long long ll;
ll read();
const ll N=5e5+10,INF=1e18;

ll n,m,q;
struct Upd{ll o,x;}e[N];
struct seg{
	ll mn[N*4],mx[N*4];
	void build(ll p,ll l,ll r){
		if(l==r){
			if(e[l].o==1){mn[p]=e[l].x;mx[p]=0;}
			else{mn[p]=INF;mx[p]=e[l].x;}
			return;
		}
		ll mid=l+r>>1;
		build(p<<1,l,mid);build(p<<1|1,mid+1,r);
		mn[p]=min(mn[p<<1],mn[p<<1|1]);
		mx[p]=max(mx[p<<1],mx[p<<1|1]);
	}
	ll mnn(ll p,ll l,ll r,ll L,ll t){
		if(r<L||mn[p]>t)return m+1;
		if(l==r)return l;
		ll mid=l+r>>1,res=mnn(p<<1,l,mid,L,t);
		if(res<=m)return res;
		return mnn(p<<1|1,mid+1,r,L,t);
	}
	ll mxx(ll p,ll l,ll r,ll L,ll t){
		if(r<L||mx[p]<t)return m+1;
		if(l==r)return l;
		ll mid=l+r>>1,res=mxx(p<<1,l,mid,L,t);
		if(res<=m)return res;
		return mxx(p<<1|1,mid+1,r,L,t);
	}
}tr;

ll h[N],g[N],lst[N];
vector<ll>tong[N];
ll bit[N];
struct Query{ll l,r,id;}qs[N];
ll ans[N];

void add(ll i,ll v){for(;i<=m;i+=lowbit(i))bit[i]+=v;}
ll sum(ll i){ll r=0;for(;i>0;i-=lowbit(i))r+=bit[i];return r;}

bool cmp(Query x,Query y){return x.r<y.r;}

int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	n=read(),m=read(),q=read();
	for(ll i=1;i<=m;i++)e[i]={read(),read()};
	tr.build(1,1,m);
	
	for(ll i=1;i<=m;i++)h[i]=m+1;
	vector<ll>st0,st1;
	st0.reserve(m);st1.reserve(m);
	for(ll i=m;i>=1;i--){
		if(e[i].o==0){
			while(!st0.empty()&&e[st0.back()].x<e[i].x)st0.pop_back();
			if(!st0.empty())h[i]=st0.back();
			st0.push_back(i);
		}else{
			while(!st1.empty()&&e[st1.back()].x>e[i].x)st1.pop_back();
			if(!st1.empty())h[i]=st1.back();
			st1.push_back(i);
		}
	}
	
	ll nxt=m+1,mnb=INF;
	for(ll i=m;i>=1;i--){
		ll w=nxt;
		if((e[i].o==0&&e[i].x==n)||(e[i].o==1&&e[i].x==1))nxt=i;
		ll v;
		if(e[i].o==0)v=tr.mnn(1,1,m,i+1,e[i].x+1);
		else v=tr.mxx(1,1,m,i+1,max((ll)1,e[i].x-1));
		ll b=mnb;
		if(v<mnb)mnb=v;
		g[i]=min(w,b);
	}
	
	for(ll i=1;i<=m;i++){
		lst[i]=min(h[i],g[i]);
		if(lst[i]<=m)tong[lst[i]].push_back(i);
	}
	for(ll i=1;i<=q;i++)qs[i]={read(),read(),i};
	sort(qs+1,qs+1+q,cmp);
	
	ll cur=0;
	for(ll i=1;i<=q;i++){
		ll l=qs[i].l,r=qs[i].r;
		while(cur<r){
			cur++;
			for(auto p:tong[cur])add(p,1);
		}
		ll fail=sum(r)-sum(l-1);
		ans[qs[i].id]=(r-l+1)-fail;
	}
	
	for(ll i=1;i<=q;i++)cout<<ans[i]<<'\n';
	return !"ysNB";
}

ll read(){
	ll x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
```

:::
