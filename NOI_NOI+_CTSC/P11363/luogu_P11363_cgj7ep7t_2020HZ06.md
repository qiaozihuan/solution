一点题外话：场下胡出来的，通过了民间数据。

首先把每条边建虚点，称为**方点**。原图中的点称为**圆点**。方点和圆点连边，最后形成一棵 $2n-1$ 个点的新树 $T$。关键边对应的方点称为**关键点**。

考虑 $k=1$ 怎么做。注意对于一个度数 $\ge 2$ 的**圆点** $u$，它周围连了一圈方点，称为**邻接方点**。假设**邻接方点** $v$ 是最先被遍历到的，称为**起始点**。那么根据遍历顺序的不同，共有 $(deg_u-1)!$ 种方案排列方点被遍历的顺序，也就是连边情况。因为遍历顺序中相邻的两个方点会连边。每个**圆点**的方案数乘起来就是答案了。

再考虑 $k=2$，假设 $u,v$ 是关键点。那么注意到除了 $u\to v$ 路径上的圆点，其他圆点的**起始点**在 $u,v$ 的方案中都相同。如果 $u\to v$ 路径上的方点排列也**完全**相同，那么要去掉这种**重复**的方案。

换个角度，指定起始点相当于指定了一条链的链头。如果 $u\to v$ 路径上的每个圆点的方点顺序是 $(u...p_1),(p_1...p_2),...,(p_m...v)$，那么它在 $u,v$ 的方案中都会被计算到。这里总共有 $\prod (deg_i-2)!$ 种方案，再乘上不在 $u\to v$ 路径上的圆点的 $\prod (deg_i-1)!$ 就是要去掉的部分了。

接下来如果不限制 $k$，给每个关键点编号，表示加入顺序。每次加入一个关键点 $u$ 时，它的每棵子树里都有一些关键点。$u$ 的方案**不可能**同时和两个同子树且**没有祖先-后代关系**的关键点 $v_1,v_2$ 算重。每棵子树 $i$ 的方案数就是 $w_i-w_i\sum_v\prod (deg_j-2)!w_{u,v}^{-1}=w_i(1-\sum_v\prod (deg_j-1))$。其中 $j$ 是 $v$ 到 $u$ 路径上的圆点，$w_i$ 是 $i$ 子树内 $\prod (deg_i-1)$，$w_{u,v}$ 则是 $u\to v$ 上的 $\prod (deg_i-1)$ 。这是可以做到 $O(kn)$ 的。

加点的思路似乎难以优化，不妨一起处理，树形 DP。随便找一个点作为根。令每个关键点的 DFS 序为编号。这样每个点不可能被子树内关键点贡献。

当 $u$ 本身为关键点时，直接贡献到每棵子树。否则，每棵子树会贡献到它后面的子树，递归处理即可。时间复杂度 $O(n\log \bmod)$，因为要计算逆元。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define pb push_back
#define mid (l+r)/2
#define ll long long
const int N=200005;
const ll mod=1e9+7;
vector<int>v[N];
ll fac[N],s[N],f[N],c[N],w[N];
int C,t,n,k,e[N],b[N],deg[N];
ll inv(ll x){
	ll r=1,y=mod-2;
	while(y){
		if(y&1) r=r*x%mod;
		x=x*x%mod,y>>=1;
	}
	return r;
}
void dfs1(int u,int fa){
	ll mul; 
	if(u<=n&&deg[u]>=2) f[u]=fac[deg[u]-1],mul=inv(deg[u]-1);
	else f[u]=mul=1;
	ll sum=0;
	for(int i:v[u]){
		if(i==fa) continue;
		dfs1(i,u);f[u]=f[u]*f[i]%mod;
		(sum+=w[i])%=mod;
	}
	if(b[u]) w[u]=1;
	else w[u]=sum*mul%mod;
}
void dfs2(int u,int fa,ll s){
	c[u]=s;
	ll sum=0,mul;
	if(u<=n&&deg[u]>=2) mul=inv(deg[u]-1);
	else mul=1;
	for(int i:v[u]){
		if(i==fa) continue;
		dfs2(i,u,b[u]?1:(s+sum)*mul%mod);
		(sum+=w[i])%=mod;
	}
}
inline int read(){
	int x=0;
	char c;
	while((c=getchar())&&(c<'0'||c>'9'));
	x=c-'0';
	while((c=getchar())&&c>='0'&&c<='9') x=x*10+c-'0';
	return x;
}
int main(){
	int x,y;
	C=read(),t=read();
	while(t--){ 
		n=read(),k=read();
		fac[0]=1;
		for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
		for(int i=1;i<=2*n;i++) v[i].clear(),b[i]=c[i]=0;
		for(int i=1;i<n;i++){
			x=read(),y=read();
			v[i+n].pb(x),v[i+n].pb(y);
			v[x].pb(i+n),v[y].pb(i+n);
		}
		for(int i=1;i<=2*n;i++) deg[i]=v[i].size(); 
		for(int i=1;i<=k;i++){
			e[i]=read();
			b[e[i]+n]=i;
		}
		dfs1(1,0);
		dfs2(1,0,0);
		ll ans=0;
		for(int i=1;i<=2*n;i++){
			if(b[i]){
				ll res=f[i]*((f[1]*inv(f[i])%mod*(mod+1-c[i])%mod)%mod)%mod;
				(ans+=res)%=mod;
			}
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
