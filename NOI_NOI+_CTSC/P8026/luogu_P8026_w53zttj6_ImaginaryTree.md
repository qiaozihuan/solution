注意到本题只考虑连通性，我们可以维护 $d$ 个并查集。

对于每一个点，将它在 $d$ 张图中 $fa_u$ 的哈希值维护在一张表里。给所有点在所有图中都随机一个权值。则哈希值即为所有图中 $fa_u$ 的权值和。

每次更新的时候，用树上启发式合并的想法，把 $u$ 所在的并查集大小和 $v$ 所在并查集大小较小的那一堆合并到较大的那一堆里面。

每次更新的时候动态修改表格（表格维护哈希值及其出现次数），交叉算一下动态更新答案即可。

时间复杂度 $O(n\log n+nd)$。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,l,r) for(register ll i=(l);i<=(r);++i)
#define Rep(i,l,r) for(register ll i=(r);i>=(l);--i)
#define all(x) x.begin(),x.end()
#define Set(x,y) memset(x,y,sizeof(x))
#define Cpy(x,y) memcpy(x,y,sizeof(x))
#define cll const long long
using namespace std;
template<class T>
void death(T s){cout<<s<<endl;exit(0);} 
cll N=5009,D=209;
ull hsh[N],val[D][N];
ll n,m,d,k;
ll sz[D][N],fa[D][N];
vector<ll> nodes[D][N];
ll root(ll x,ll y){
	return fa[x][y]==y?y:fa[x][y]=root(x,fa[x][y]);
}
int main(){
	scanf("%lld%lld%lld",&d,&n,&k), d--;
	ll ans=0;
	random_device rd;
	mt19937 gen(rd());
	rep(iG,1,d+1)rep(u,1,n)val[iG][u]=gen();
	rep(iG,1,d+1)rep(u,1,n){
		fa[iG][u]=u;
		sz[iG][u]=1;
		hsh[u]+=val[iG][u];
		nodes[iG][u].push_back(u);
	}
	unordered_map<ull,ll> cntH;
	rep(u,1,n)cntH[hsh[u]]++;
	rep(i,1,k){
		ll u,v,iG;scanf("%lld%lld%lld",&u,&v,&iG);
		ll ru=root(iG,u);
		ll rv=root(iG,v);
		if(ru==rv){
		    printf("%lld\n",ans*2+n);
			continue;
		}
		if(sz[iG][ru]<sz[iG][rv])swap(ru,rv);
		unordered_map<ull,ll> new_cntH;
		for(auto x:nodes[iG][rv]){
			nodes[iG][ru].push_back(x);
			cntH[hsh[x]]--;
			hsh[x]-=val[iG][rv];
			hsh[x]+=val[iG][ru];
			new_cntH[hsh[x]]++;
		}
		sz[iG][ru]+=sz[iG][rv];
		fa[iG][rv]=ru;
		nodes[iG][rv].clear();
		nodes[iG][rv].shrink_to_fit();
		for(auto info:new_cntH){
			ull h=info.first; ll c=info.second;
			ans+=c*cntH[h];
			cntH[h]+=c;
		}
		printf("%lld\n",ans*2+n);
	}
	return 0;
}
```
