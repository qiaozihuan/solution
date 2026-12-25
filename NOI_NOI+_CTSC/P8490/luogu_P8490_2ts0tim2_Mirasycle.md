简单题，代码写起来有点细节，不过很短。

首先贪心一下，其实每列大坝在不多覆盖某条鱼的情况下肯定尽可能多覆盖一些。所以每一列可能的覆盖为 $[1,x]$，其中 $x=y_i-1$ 或者 $n$。

因此有用的覆盖位置只有 $O(n+m)$ 个点。

直接 dp，问题是如果某条鱼左右都被覆盖了怎么办？我们直接给 dp 加一个维度 0/1 钦定一侧进行贡献即可，因为左右肯定有更高的一侧，选那一侧肯定是不劣的。

直接设 $dp_{i,j,0/1}$ 表示考虑了前 $i$ 列，其中第 $j$ 列覆盖了 $[1,j]$ 的位置可以得到的最大权值，给第二维度离散化一下，然后转移就是前后缀 $\max$。



为了方便算前缀和贡献，我除了离散化 $y_i-1$ 和 $n$，还附加离散化了 $y_i$。

时间复杂度 $O(n+m\log m)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
using namespace std;
typedef long long ll;
typedef vector<int> vi;
const int maxn=1e5+10;
void cmax(ll &x,ll y){ x=x>y?x:y; }
int n,sz[maxn]; vector<int> s[maxn];
vector<ll> f[maxn][2],val[maxn];
vector<pair<int,int> > vec[maxn];
ll max_weights(int N,int M,vi X,vi Y,vi W){
	for(int i=0;i<M;i++) vec[X[i]+1].pb(Y[i]+1,W[i]);
	n=N; sz[0]=1;
	f[0][0].pb(0); f[0][1].pb(0);
	s[0].pb(0); val[0].pb(0);
	for(int i=1;i<=n;i++){
		sort(vec[i].begin(),vec[i].end());
		ll sum=0;
		if(vec[i].empty()||vec[i][0].fi>1) s[i].pb(0),val[i].pb(0);
		for(auto z:vec[i]){
			if(s[i].empty()||s[i].back()!=z.fi-1) s[i].pb(z.fi-1),val[i].pb(sum);
			sum+=z.se; s[i].pb(z.fi); val[i].pb(sum);
		}
		if(s[i].empty()||s[i].back()<n) s[i].pb(n),val[i].pb(sum); 
		sz[i]=s[i].size();
		f[i][0].resize(sz[i]+2,0); f[i][1].resize(sz[i]+2,0); ll mx=0;
		mx=0; 
		for(auto z:f[i-1][0]) cmax(mx,z);
		for(auto &z:f[i][1]) cmax(z,mx);
		mx=0;
		for(int j=sz[i-1]-1,r=sz[i]-1;j>=0;j--){ //0->0
			while(s[i][r]>s[i-1][j]&&r>=0) cmax(f[i][0][r],mx-val[i][r]),--r;
			cmax(mx,f[i-1][0][j]+val[i][r]);
		}
		cmax(f[i][0][0],mx); mx=0;
		for(int j=0,l=0;j<sz[i];j++){
			while(s[i-1][l]<=s[i][j]&&l<sz[i-1]) cmax(mx,f[i-1][1][l]-val[i-1][l]),l++;
			cmax(f[i][1][j],mx+val[i-1][l-1]); cmax(f[i][0][j],f[i][1][j]); 
		}
	}
	ll ans=0;
	for(auto z:f[n][0]) cmax(ans,z);
	for(auto z:f[n][1]) cmax(ans,z);
	return ans;
}
```
