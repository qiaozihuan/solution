这种树上联通块为基准的计数好像还不太会，赶紧来补一下。

先考虑链部分分以此来引导至正解。这就是一个序列上的问题了。

设 $f_i$ 为前 $i$ 个数的答案，$s_i= \bigotimes_{i=1}^n a_i$。显然 $f_{i}=\sum\limits_{j=0}^{i-1}(s_{i}\bigotimes s_{j}) \times f_{j}$，此时计算复杂度为 $(n^2)$。

发现这是一个类似前缀和的东西，但是因为要异或所以不可直接前缀和统计。于是我们可以对二进制的每一位进行前缀和。设 $g_{i,j,k}$ 为前 $i$ 位中，满足 $s$ 的第 $j$ 位为 $k$ 的 $f$ 的前缀和。时间复杂度 $O(n\log V)$。

链部分分代码如下

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
using namespace std;
const int maxn=5e5+10;
const int maxlog=64;
const int mod=998244353;
long long g[maxn][maxlog][2],f[maxn];
long long a[maxn],s[maxn],pow[maxlog];
int main(){
	int n; cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) s[i]=s[i-1]^a[i];
	for(int i=1;i<=n;i++) f[i]=s[i];
	pow[0]=1;
	for(int i=1;i<maxlog;i++) pow[i]=(pow[i-1]*2)%mod;
	for(int i=1;i<=n;i++){
		for(int j=0;j<maxlog;j++){
			int x=(s[i]>>j)&1; x^=1;
			f[i]=(f[i]+g[i-1][j][x]*pow[j]%mod)%mod;
		}
		for(int j=0;j<maxlog;j++){
			int x=(s[i]>>j)&1;
			g[i][j][x]=(g[i-1][j][x]+f[i])%mod;
			g[i][j][x^1]=g[i-1][j][x^1];
		}
	}
	cout<<f[n];
	return 0;
}
```

现在考虑正解，设 $f_u$ 表示 $u$ 子树内的答案。由于贡献是联通块，需要在子树内部断边算向下的贡献，我们不要强行去算，需要再开一个辅助数组 $g_u$ 表示 $u$ 子树内除去 $u$ 所在联通块，其他所有联通块的贡献。这样子每次转移 $v\to u$ 就可以很方便地把 $v$ 并入 $u$ 联通块来快速算贡献。

* 直接断开 $v\to u$，

$$g_{u,i,0}\gets g_{u,i,0}\times f_v$$

* 将 $v$ 所在联通块并入 $u$，这样子与 $v$ 之前接壤的联通块就变成与 $u$ 接壤了。

$$g_{u,i,0}\gets g_{u,i,0}\times g_{v,i,0}+g_{u,i,1}\times g_{v,i,1}$$

对于 $g_{u,i,1}$ 的转移同理。

时间复杂度 $O(n\log V)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
using namespace std;
typedef long long ll;
const int maxn=5e5+10;
const int maxlog=64;
const int mod=998244353;
int g[maxn][maxlog][2],n;
int pw[maxlog],f[maxn];
vector<int> G[maxn]; ll a[maxn];
void add(int &x,int y){ x=x+y>=mod?x+y-mod:x+y; }
void dfs(int u,int fa){
	for(int i=0;i<maxlog;i++) g[u][i][(a[u]>>i)&1]=1;
	for(auto v:G[u]){
		dfs(v,u);
		for(int i=0;i<maxlog;i++){
			int g0=g[u][i][0],g1=g[u][i][1];
			g[u][i][0]=1ll*g0*f[v]%mod;
			add(g[u][i][0],1ll*g1*g[v][i][1]%mod);
			add(g[u][i][0],1ll*g0*g[v][i][0]%mod);
			g[u][i][1]=1ll*g1*f[v]%mod;
			add(g[u][i][1],1ll*g1*g[v][i][0]%mod);
			add(g[u][i][1],1ll*g0*g[v][i][1]%mod);
		}
	}
	for(int i=0;i<maxlog;i++) add(f[u],1ll*pw[i]*g[u][i][1]%mod);
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=2;i<=n;i++){
		int fa; cin>>fa;
		G[fa].pb(i);  
	}
	pw[0]=1; for(int i=1;i<maxlog;i++) pw[i]=(pw[i-1]<<1)%mod;
	dfs(1,0); cout<<f[1];
	return 0;
}
```
