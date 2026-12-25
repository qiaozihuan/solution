# Solution

数据太唐了。

首先，显然有一个 $O(n2^n)$ 的做法，过不了。

取出重心。如果不选重心，那么暴力枚举剩下每个连通块的子集，复杂度 $O(n 2^{\frac{n}{2}})$。

如果包含重心，可以证明——能将子树分为两个子集，使得每个子集的大小 $\le \dfrac{2}{3} n$。

再暴力枚举子集并且 Meet In The Middle，就可以做到 $O(2^{\frac{2}{3}n} \text{poly}(n))$。

听说有 $O(2^{\frac{n}{2}} \text{poly}(n))$ 做法，但是不太会。。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100;
int n,M,ans,fa[MAXN],sze[MAXN],a[MAXN],occ[MAXN],fafa[MAXN],flg[MAXN];
vector<int> G[MAXN];
void dfs(int u,int f) {sze[u]=1,occ[u]|=(1ll<<u-1);for(auto v:G[u]) dfs(v,u),occ[u]|=occ[v],sze[u]+=sze[v];return ;}
vector<int> vc[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
int check(int s) {
	ffor(i,1,n) fa[i]=i;
	vector<int> p;
	ffor(i,1,n) if(s&(1ll<<i-1)) p.push_back(i);
	for(auto u:p) {
		for(auto v:G[u]) if(s&(1ll<<v-1)) fa[find(u)]=find(v);
		if(u!=1) {int v=fafa[u];if(s&(1ll<<v-1)) fa[find(u)]=find(v);}
	}
	int cnt=0;
	ffor(i,1,n) if(s&(1ll<<i-1)) cnt+=(find(i)==i);
	return cnt==1;
}
set<int> st;
void calc(int s) {
	for(int S=s;S;S=(S-1)&s) if(check(S)) {
		int sum=0;
		ffor(i,1,n) if(S&(1ll<<i-1)) sum+=a[i];
		ans=max(ans,sum%M);
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>M;
	ffor(i,2,n) {int u;cin>>u,fafa[i]=u,G[u].push_back(i);}
	ffor(i,1,n) cin>>a[i];
	dfs(1,0);
	pair<int,pair<int,vector<int>>> mn={n+1,{-1,{}}};
	ffor(u,1,n) {
		vector<pair<int,int>> s;
		for(auto v:G[u]) s.push_back({sze[v],v});
		if(u!=1) s.push_back({n-sze[u],-1});
		ffor(j,0,n) vc[j].clear(),flg[j]=0;
		flg[0]=1;
		for(auto pr:s) {
			int v=pr.first,id=pr.second;
			roff(j,n,v) if(flg[j-v]) flg[j]=1,vc[j]=vc[j-v],vc[j].push_back(id);	
		}
		ffor(j,0,n) if(flg[j]) mn=min(mn,{max(j,n-j),{u,vc[j]}});
	}
	int u=mn.second.first;
	auto div=mn.second.second;
	for(auto v:G[u]) calc(occ[v]);
	calc((1ll<<n)-1-occ[u]);
	set<int> v;
	int s1=(1ll<<u-1),s2=(1ll<<u-1);
	for(auto v:div) {
		if(v==-1) s1|=((1ll<<n)-1)-occ[u];
		else s1|=occ[v];
	}
	s2|=(1ll<<n)-1-s1;
	for(int S=s2;S;S=(S-1)&s2) if(S&(1ll<<u-1)) {
		if(check(S)) {
			int sum=0;
			ffor(i,1,n) if(S&(1ll<<i-1)) sum+=a[i];
			v.insert(sum%M);
			ans=max(ans,sum%M);
		}
	}
	for(int S=s1;S;S=(S-1)&s1) if(S&(1ll<<u-1)) {
		if(check(S)) {
			int sum=-a[u];
			ffor(i,1,n) if(S&(1ll<<i-1)) sum+=a[i];
			ans=max(ans,(sum+*(--v.end()))%M);
			auto it=v.lower_bound(M-(sum%M));
			if(it!=v.begin()) ans=max(ans,(sum+*prev(it))%M);
			ans=max(ans,(sum+a[u])%M);
		}
	}
	cout<<ans;
	return 0;
}
```
