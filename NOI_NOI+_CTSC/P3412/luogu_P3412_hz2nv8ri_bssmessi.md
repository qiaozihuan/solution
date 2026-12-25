我们不妨枚举每个节点，以它为根与终点，求所有节点走到根的期望步数，我们设 $f_{u}$ 为 $u$ 节点走到自己父亲的期望步数。 $d_{u}$ 为当前节点的度数。所以到父节点必定要向上走一步，我们考虑到子节点又回来的的情况，这种情况步数又需要累加一个 $f_{son}$，所以我们有：$f_{u}=1+\frac{1}{d_{u}}\sum{f_{u}+f_{son}}$。整理可得：$f_{u}=d_{u}+\sum{f_{son}}$。所以我们发现每个节点的 $f$ 值其实是它以及它的子孙节点的度数和。而每个节点的所有子孙走到根都要经过它，所以它对答案的贡献为 $f_{u}s_{u}$。其中 $s_{u}$ 为每个节点的子树大小。

我们考虑优化这个过程，我们固定一个根节点先 dfs，算当前情况的 $f$ 值，分类讨论当前节点与所有根节点的关系：

当当前节点就是根节点时，它的 $f$ 值为 $0$，所以是没有贡献的。

当根节点在它的子树时，设它在子树 $v$ 中，则当前节点的 $f$ 值为总节点的度数减去子树 $v$ 的度数，$s$ 值为总节点数减去子树 $v$ 的节点数，这种情况会出现 $s_{v}$ 次。所以此时它对答案的总贡献为：$(2n-2-f_{v})(n-s_{v})s_{v}$。

当根节点不在它的子树时，则 $f$ 值与 $s$ 值都不变，这种情况会出现 $n-s_{u}$ 次。它对答案的总贡献为：$f_{u}s_{u}(n-s_{u})$。

考虑到我们计算的时所有情况的期望步数的总和，所以需要除以方案数 $n^{2}$。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353,N=1e5+10;
int n,ans,sz[N],f[N],d[N];
vector<int>g[N];
int fpow(int x,int k){
	int ret=1;
	while(k){
		if(k&1) ret=ret*x%mod;
		x=x*x%mod;
		k>>=1; 
	}
	return ret;
}
void dfs(int u,int fa){
	sz[u]=1;f[u]=d[u];
	for(int v:g[u]){
		if(v==fa) continue;
		dfs(v,u);
		ans=(ans+(n-sz[v])*sz[v]%mod*(2*n-2-f[v]))%mod;
		sz[u]+=sz[v];f[u]+=f[v];
	}
	ans=(ans+sz[u]*(n-sz[u])%mod*f[u]%mod)%mod;
}
signed main(){
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;d[u]++;d[v]++;
		g[u].push_back(v);g[v].push_back(u);
	}
	dfs(1,0);
	cout<<ans*fpow(n*n%mod,mod-2)%mod;
	return 0;
} 
```
