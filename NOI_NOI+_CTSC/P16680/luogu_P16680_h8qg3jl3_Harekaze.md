形式化是个什么东西。

题目的转移是玩具装箱，但是要求 $i$ 只能从 $m_j<m_i$ 的这些 $j$ 转移过来。

所以我们想到对每一个 $m_i$ 都开一棵李超线段树，然后这个东西就相当于一个 $m$ 前缀查和单点加线段，用树状数组或者是线段树维护应该都很好维护。

发现值域上只会查 $s_i$，因此可以直接对 $s$ 离散化。这样时空就是 $O(n\log^2 n)$ 了。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+5,INF=1e18;
vector<ll>Q;ll n,l,mx,cnt,pos,s[N],b[N],f[N],m[N],RT[N];
struct line
{
	ll k,b,id;
	line(ll a=0,ll b=INF,ll c=0):k(a),b(b),id(c){}
	inline ll F(ll x){return k*x+b;}
}ln[N];
inline bool check(ll id1,ll id2,ll x)
{
	ll f1=ln[id1].F(x),f2=ln[id2].F(x);
	return f1==f2?id1<id2:f1<f2;
}
struct node{ll ls,rs,w;}t[289*N];
inline ll New(ll x){cnt=cnt+1;return cnt;}
ll insert(ll x,ll l,ll r,ll id)
{
	if(!x)x=New(x);
	ll mid=(l+r)>>1;
	if(check(id,t[x].w,Q[mid]))swap(t[x].w,id);
	if(l==r)return x;
	if(check(id,t[x].w,Q[l]))t[x].ls=insert(t[x].ls,l,mid,id);
	else if(check(id,t[x].w,Q[r]))t[x].rs=insert(t[x].rs,mid+1,r,id);
	return x;
}
ll query(ll x,ll l,ll r,ll d)
{
	if(!x)return 0;
	if(l==r)return t[x].w;
	ll ans=t[x].w,mid=(l+r)>>1;
	if(d<=mid){ll ls=query(t[x].ls,l,mid,d);if(check(ls,ans,Q[d]))ans=ls;}
	else {ll rs=query(t[x].rs,mid+1,r,d);if(check(rs,ans,Q[d]))ans=rs;}
	return ans;
}
inline ll lowbit(ll x){return x&(-x);}
inline void add(ll x,ll id){for(ll i=x;i<=n+1;i+=lowbit(i))RT[i]=insert(RT[i],0,mx-1,id);}
inline ll query(ll x,ll d){ll res=INF;for(ll i=x;i>0;i-=lowbit(i))res=min(res,ln[query(RT[i],0,mx-1,d)].F(Q[d]));return res;}
int main()
{
	scanf("%lld%lld",&n,&l);
	for(ll i=1;i<=n;i++)scanf("%lld",&s[i]),s[i]+=s[i-1],Q.emplace_back(s[i]);
	sort(begin(Q),end(Q)),Q.erase(unique(begin(Q),end(Q)),end(Q));
	for(ll i=1;i<=n;i++)scanf("%lld",&m[i]),b[i]=lower_bound(begin(Q),end(Q),s[i])-begin(Q);
	mx=Q.size(),memset(f,63,sizeof(f)),f[0]=0,ln[++pos]={0,0,1},add(1,1);
	for(ll i=1;i<=n;i++)
	{
		f[i]=query(m[i],b[i])+s[i]*s[i]-2*s[i]*l+l*l;
		ln[++pos]={-2*s[i],f[i]+s[i]*s[i]+2*s[i]*l},add(m[i]+1,pos);
	}
	printf("%lld\n",f[n]);
	return 0;
}
```

::::
