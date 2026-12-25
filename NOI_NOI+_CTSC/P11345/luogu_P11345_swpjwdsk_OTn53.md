考虑拆贡献，对于一个边 $(u,v,w)$ 要有贡献，当且仅当点的区间 $[l,r]$ 在边的左右两侧。

这样似乎还是很难做，考虑正难则反，考虑计数点的区间 $[l,r]$ 在区间 $[l,r]$ 的左侧或右侧。

考虑利用 set 维护值域以 $u$ 为根的子树的连续段，然后启发式合并所有儿子，然后统计答案即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<ll,ll>
using namespace std;
inline ll read(){
	char c=getchar();
	ll ans=0,f=1;
	while(c<48||c>57) (c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
const ll N=2.5e5+10,mod=1000000007;
ll n;
vector<pii>g[N];
struct node{
	ll l,r,ans1,ans2;
	bool operator <(const node &x) const{return l<x.l;}
};
set<node>s[N];
ll ans1[N],ans2[N],ans,faw[N];
inline ll get(ll x){return 1ll*x*(x+1)/2%mod;}
inline ll get(ll l,ll r){if (l==0) l++;if (r==n+1) r--;return get(r-l+1);}
inline void add(ll &x,ll y){x=(x+y)%mod;}
void dfs(ll u,ll fa){
	s[u].insert({u,u,get(u-1),1});
	if (u>1) s[u].insert({0,0,0,0});
	if (u<n) s[u].insert({n+1,n+1,get(n-u),0});
	ll ans1=1,ans2=(get(u-1)+get(n-u))%mod;
	for (auto i:g[u]) if (i.first^fa){
		ll v=i.first,w=i.second;
		faw[v]=w,dfs(v,u);
		if (s[u].size()<s[v].size()) swap(s[v],s[u]),ans1=::ans1[v],ans2=::ans2[v];
		for (auto i:s[v]) if (i.l!=0&&i.l!=n+1){
			#define s s[u]
			ll l=i.l,r=i.r;
			node x=*--s.lower_bound(i),y=*s.upper_bound(i);
			if (x.r+1==l&&r+1==y.l){
				s.erase(x),s.erase(y);
				node z={x.l,y.r,x.ans1,get(x.l,y.r)};
				add(ans1,2*mod+z.ans2-x.ans2-y.ans2);
				add(ans2,mod-y.ans1);
				s.insert(z);
			}
			else if (x.r+1==l){
				s.erase(x),s.erase(y);
				node z={x.l,r,x.ans1,get(x.l,r)};
				add(ans1,mod+z.ans2-x.ans2);
				add(ans2,mod-y.ans1+get(r+1,y.l-1));
				y.ans1=get(r+1,y.l-1);
				s.insert(z),s.insert(y);
			}
			else if (r+1==y.l){
				s.erase(y);
				node z={l,y.r,get(x.r+1,l-1),get(l,y.r)};
				add(ans1,mod-y.ans2+z.ans2);
				add(ans2,mod-y.ans1+z.ans1);
				s.insert(z);
			}
			else{
				s.erase(y);
				node z={l,r,get(x.r+1,l-1),get(l,r)};
				add(ans1,z.ans2);
				add(ans2,mod-y.ans1+z.ans1+get(r+1,y.l-1));
				y.ans1=get(r+1,y.l-1);
				s.insert(z),s.insert(y);
			}
			#undef s
		}
	}
	::ans1[u]=ans1,::ans2[u]=ans2;
	ll tmp=((get(n)-ans1-ans2)%mod+mod)%mod;
	add(ans,1ll*faw[u]*tmp%mod);
}
int maintenance_costs_sum(vector<int>U,vector<int>V,vector<int>W){
	n=U.size()+1;
	for (ll i=1,u,v,w;i<n;i++) u=U[i-1]+1,v=V[i-1]+1,w=W[i-1],g[u].push_back({v,w}),g[v].push_back({u,w});
	dfs(1,0);
	return (int)ans;
}
```
