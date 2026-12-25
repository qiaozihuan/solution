考虑将这道题题意转化：共有 $n$ 个点，每个点的坐标为 $(x_{i},y_{i})$，点权 $t_{i}$。给了你 $m$ 次询问，每次询问给出 $a,b$，请最小化 $\mid a-x_{i} \mid+\mid b-y_{i}\mid+t_{i}$。

于是，这道题就转化到了平面上，分类讨论 $a$ 和 $x_{i}$、$b$ 和 $y_{i}$ 的四种数量关系，将询问和点的坐标从大到小排序，然后用线段树解决询问。

要注意的一点，线段树要动态开点或者离散化坐标。

下面是我的 AC 代码。


```cpp
#include<bits/stdc++.h>
#define ll long long 
#define maxn 400005 
#define mid ((l+r)>>1) 
#define ls (now<<1) 
#define rs (now<<1|1) 
using namespace std;
struct node {ll x,y,t;} a[maxn];
struct Qst {ll x,y,id;} Q[maxn];
ll n,m,sum[maxn<<2],ans[maxn];
vector<ll> q;
priority_queue<ll> tt[maxn];
set<ll> vis[maxn];
bool cmp1(Qst x,Qst y)
{
	if(x.x!=y.x) return x.x<y.x;
	return x.y<y.y;
}
bool cmp2(node x,node y)
{
	if(x.x!=y.x) return x.x<y.x;
	return x.y<y.y;
}
void push_up(ll now) {sum[now]=max(sum[ls],sum[rs]);}
void modify(ll now,ll l,ll r,ll pos,ll v)
{
	if(l==r) {sum[now]=v; return;}
	if(mid>=pos) modify(ls,l,mid,pos,v);
	else modify(rs,mid+1,r,pos,v);
	push_up(now);
}
ll query(ll now,ll l,ll r,ll L,ll R)
{
	if(l>=L&&r<=R) return sum[now];
	ll ret=-1e18;
	if(mid>=L) ret=max(ret,query(ls,l,mid,L,R));
	if(R>=mid+1) ret=max(ret,query(rs,mid+1,r,L,R));
	return ret;
}
void init()
{
	for(int i=1;i<=m;i++) q.push_back(Q[i].x),q.push_back(Q[i].y);
	for(int i=1;i<=n;i++) q.push_back(a[i].x),q.push_back(a[i].y);
	sort(q.begin(),q.end()); q.erase(unique(q.begin(),q.end()),q.end());
}
void build(ll now,ll l,ll r)
{
	if(l==r) {sum[now]=-1e18; return;}
	build(ls,l,mid); build(rs,mid+1,r);
	push_up(now);
}
ll find(ll now) {return lower_bound(q.begin(),q.end(),now)-q.begin()+1;}
ll del(ll now,ll v)
{
	ll ID=find(a[now].y);
	vis[ID].insert(v);
	while(!tt[ID].empty())
	{
		ll x=tt[ID].top();
		if(vis[ID].count(x)) tt[ID].pop();
		else break;
	}
	if(tt[ID].empty()) return -1e18;
	return tt[ID].top();
}
int main()
{
	ios::sync_with_stdio(false); cin.tie(0);
	cin>>n>>m; for(int i=1;i<=n;i++) cin>>a[i].x>>a[i].y>>a[i].t;
	for(int i=1;i<=m;i++) cin>>Q[i].x>>Q[i].y,Q[i].id=i,ans[i]=abs(Q[i].x-Q[i].y);
	sort(Q+1,Q+m+1,cmp1); sort(a+1,a+n+1,cmp2);
	init(); ll last=0,mx=q.size(); build(1,1,mx);
	for(int i=1;i<=m;i++)
	{
		while(last+1<=n&&a[last+1].x<=Q[i].x)
		{
			last++; ll ID=find(a[last].y);
			tt[ID].push(a[last].x+a[last].y-a[last].t),
			modify(1,1,mx,ID,tt[ID].top());
		}
		ans[Q[i].id]=min(ans[Q[i].id],Q[i].x+Q[i].y-query(1,1,mx,1,find(Q[i].y)));
	}
	build(1,1,mx); last=0; for(int i=1;i<=mx;i++) while(!tt[i].empty()) tt[i].pop();
	for(int i=1;i<=m;i++)
	{
		while(last+1<=n&&a[last+1].x<=Q[i].x)
		{
			last++; ll ID=find(a[last].y);
			tt[ID].push(a[last].x-a[last].y-a[last].t),
			modify(1,1,mx,ID,tt[ID].top());
		}
		ans[Q[i].id]=min(ans[Q[i].id],Q[i].x-Q[i].y-query(1,1,mx,find(Q[i].y),mx));
	}
	build(1,1,mx); last=0; for(int i=1;i<=mx;i++) {vis[i].clear(); while(!tt[i].empty()) tt[i].pop();}
	for(int i=1;i<=n;i++) tt[find(a[i].y)].push(-a[i].x-a[i].y-a[i].t),modify(1,1,mx,find(a[i].y),tt[find(a[i].y)].top());
	for(int i=1;i<=m;i++)
	{
		while(last+1<=n&&a[last+1].x<Q[i].x)
		{
			last++; ll ID=find(a[last].y);
			modify(1,1,mx,ID,del(last,-a[last].x-a[last].y-a[last].t));
		}
		ans[Q[i].id]=min(ans[Q[i].id],-Q[i].x-Q[i].y-query(1,1,mx,find(Q[i].y),mx));
	}
	build(1,1,mx); last=0; for(int i=1;i<=mx;i++) {vis[i].clear(); while(!tt[i].empty()) tt[i].pop();}
	for(int i=1;i<=n;i++) tt[find(a[i].y)].push(-a[i].x+a[i].y-a[i].t),modify(1,1,mx,find(a[i].y),tt[find(a[i].y)].top());
	for(int i=1;i<=m;i++)
	{
		while(last+1<=n&&a[last+1].x<Q[i].x)
		{
			last++; ll ID=find(a[last].y);
			modify(1,1,mx,ID,del(last,-a[last].x+a[last].y-a[last].t));
		}
		ans[Q[i].id]=min(ans[Q[i].id],-Q[i].x+Q[i].y-query(1,1,mx,1,find(Q[i].y)));
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
