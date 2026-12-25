### Solution

考虑以 $t$ 为根。拆贡献，每条边有一个贡献系数，显然可以贪心将大边权分给系数大的边。

考虑一下这个系数是怎么回事。有两种贡献，一种是 ${\rm lca}(u,v)\to t$ 上的边，贡献为 $2$；另一种是 $u\to v$ 上的边，贡献为 $1$。那么一条边 $(x,fa_x)$ 的贡献系数就是 $2\times siz_x^2+2\times siz_x\times(n-siz_x)=2\times n\times siz_x$。

那就是说看谁 $siz_x$ 大给谁多，现在考虑维护。假设我们已经维护了以 $p$ 为根的信息并希望通过边 $(p,q)$ 转移到 $q$，不难发现只有 $siz_p$ 与 $siz_q$ 会发生改变。那么一遍 dfs 再随便上个什么数据结构做就好了。

### Code

```cpp
bool Mst;
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=1e5+5,mod=998244353;
int n;vector<pii> Gr[N];
ll ans;
struct BIT{
	ll c[N];
	inline void upd(int x,ll v){
		for(;x<=n;x+=x&-x)c[x]+=v;
	}
	inline ll ask(int x){
		ll res=0;
		for(;x;x-=x&-x)res+=c[x];
		return res;
	}
};
BIT d0,d1;
inline void modify(int u,int v){
	if(u==v)return;
	ans-=1ll*u*d0.ask(u);
	d0.upd(u,-1);
	d1.upd(u,-u);
	ans+=d1.ask(u)-d1.ask(v);
	d0.upd(v,1);
	d1.upd(v,v);
	ans+=1ll*v*d0.ask(v);
}
int siz[N],w[N];pii tmp[N];
void dfs1(int x,int fa){
	siz[x]=1;
	for(auto &o:Gr[x])
		if(o.fi!=fa)
			w[o.fi]=o.se,dfs1(o.fi,x),siz[x]+=siz[o.fi];
}
pair<ll,int> Ans;
void dfs2(int x,int fa){
	Ans=max(Ans,make_pair(ans,-x));
	for(auto &o:Gr[x])
		if(o.fi!=fa){
			modify(siz[o.fi],n-siz[o.fi]);
			dfs2(o.fi,x);
			modify(n-siz[o.fi],siz[o.fi]);
		}
}
int val[N];
bool Med;
int main(){
	cerr<<abs(&Mst-&Med)/1048576.0<<endl;
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		Gr[u].emplace_back(v,i);
		Gr[v].emplace_back(u,i);
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++)tmp[i]=make_pair(siz[i],w[i]);
	sort(tmp+1,tmp+n+1);
	for(int i=1;i<n;i++){
		ans+=1ll*tmp[i].fi*i;
		d0.upd(tmp[i].fi,1);
		d1.upd(tmp[i].fi,tmp[i].fi);
	}
	dfs2(1,0);
	cout<<Ans.fi%mod*2*n%mod<<'\n'<<-Ans.se<<'\n';
	dfs1(-Ans.se,0);
	for(int i=1;i<=n;i++)tmp[i]=make_pair(siz[i],w[i]);
	sort(tmp+1,tmp+n+1);
	for(int i=1;i<n;i++)val[tmp[i].se]=i;
	for(int i=1;i<n;i++)cout<<val[i]<<" \n"[i==n-1];
	return 0;
}
```
