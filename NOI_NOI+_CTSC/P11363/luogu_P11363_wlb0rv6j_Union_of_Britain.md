> upd：修改转移错误。附上代码。

考场做法，思路和代码比较简易。感觉题解区没有类似的做法？转移有误请指出。

省流：设子树关键边方案和子树关键边在上侧的交集入状态。

dfs 树的意思是没有横叉边，于是一个点连出去的边构成的团必定是一条链。整个的 dfs 树就是把这些团每个选链再合法地组合起来。这些团也是构成自然的树结构。

那么考虑选定出发边合法的条件：若把这个边提到根，对于每个团记链头尾为 $u,v$，则 $u,v$ 必有一个是来自父亲团遍历的边（或者就是出发边）。

因此，在原树上把每个边挂在他的深度较大的节点上；自然地记 $h_u$ 为 $u$ 点（带来的团）及其子树在出发边在 $u$ 上侧的时候的选链方案数；设 $f_u$ 为考虑在 $u$ 的子树的出发边时，这些在 $u$ 子树选链方案的并集。那么答案即为 $f_1$。$h$ 是容易预处理的：即为子树的 $(deg-1)!$ 积。

先写出不去重（即把链视为有向）的转移：设 $p_{1:c}$ 是 $u$ 的儿子；

$$\forall i,f_{u}\gets f_u+f_{p_i}(deg_u-1)!\prod_{j\neq i}h_{p_j}$$

如果 $u$ 上面挂了关键边，还有

$$f_u\gets f_u+(deg_u-1)!\prod_i h_{p_i}$$

观察转移形式，为了去重，设 $g_u$ 是 $f_u$ 和 $h_u$ 代表集合的交集大小。去重需要去掉被正反两次计算的链，可以利用 $g$ 转移，即：

$$\forall i,f_{u}\gets f_u+f_{p_i}(deg_u-1)!\prod_{j\neq i}h_{p_j}-g_{p_i}(deg_u-2)!\sum_{j<i}g_{p_j}\prod_{k\neq i,k\neq j}h_{p_k}\\
g_{u}\gets g_u+g_{p_i}(deg_u-2)!\prod_{j\neq i}h_{p_j}
$$

如果 $u$ 上面挂了关键边，还有转移

$$
f_u\gets f_u+(deg_u-1)!\prod_i h_{p_i}-(deg_u-2)!\sum _i g_{p_i} \prod_{j\neq i} h_{p_j}\\
g_u\gets g_u+(deg_u-1)!\prod_i h_{p_i}-(deg_u-2)!\sum _i g_{p_i} \prod_{j\neq i} h_{p_j}
$$

上述转移式显然可以前缀和优化，可以做到 $O(Tn\log n)$，逆元 $\log$ 也许可以去掉。

```cpp
// Problem: P11363 [NOIP2024] 树的遍历（民间数据）
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P11363
// Memory Limit: 512 MB
// Time Limit: 1000 ms
// UOB Koala
// 
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl "\n"
const int maxn=2e5+5,mod=1e9+7;
int qp(int a,int b){
	if(b==0)return 1;
	int T=qp(a,b>>1);T=T*T%mod;
	if(b&1)T=T*a%mod;
	return T;
}
int c,T;
int f[maxn],g[maxn],h[maxn],n,k,deg[maxn],fac[maxn];
vector<pair<int,int> > e[maxn];
void dfs1(int u,int fa){
	h[u]=fac[deg[u]-1];
	for(auto [v,id]:e[u]){
		if(v==fa)continue;
		dfs1(v,u);
		h[u]=h[u]*h[v]%mod;
	}
}
int S[maxn],H[maxn],cs[maxn],flg[maxn];
void dfs2(int u,int fa){
	vector<int> p={0};int ch=0,fid=0;
	for(auto [v,id]:e[u]){
		if(v==fa){fid=id;continue;}
		dfs2(v,u);p.push_back(v);++ch;
	}
	S[0]=1;for(int i=1;i<=ch;i++)S[i]=S[i-1]*h[p[i]]%mod;
	H[ch+1]=1;for(int i=ch;i>=1;i--)H[i]=H[i+1]*h[p[i]]%mod;
	for(int i=1;i<=ch;i++)cs[i]=(cs[i-1]+g[p[i]]*qp(h[p[i]],mod-2))%mod;
	for(int i=1;i<=ch;i++){
		// cerr<<p[i]<<" -> "<<u<<endl;
		(f[u]+=f[p[i]]*fac[deg[u]-1]%mod*S[i-1]%mod*H[i+1])%=mod;
		if(deg[u]>1){
			(g[u]+=g[p[i]]*fac[deg[u]-2]%mod*S[i-1]%mod*H[i+1])%=mod;
			(f[u]+=mod-g[p[i]]*fac[deg[u]-2]%mod*S[i-1]%mod*H[i+1]%mod*cs[i-1]%mod)%=mod;
		}
	}
	if(flg[fid]){
		(f[u]+=fac[deg[u]-1]*S[ch])%=mod;
		(g[u]+=fac[deg[u]-1]*S[ch])%=mod;
		for(int i=1;i<=ch;i++){
			(f[u]+=mod-fac[deg[u]-2]*S[i-1]%mod*H[i+1]%mod*g[p[i]]%mod)%=mod;
			(g[u]+=mod-fac[deg[u]-2]*S[i-1]%mod*H[i+1]%mod*g[p[i]]%mod)%=mod;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>c>>T;
	while(T--){
		cin>>n>>k;
		fac[0]=1;for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
		for(int i=1,u,v;i<n;i++)cin>>u>>v,e[u].push_back({v,i}),e[v].push_back({u,i}),deg[u]++,deg[v]++;
		for(int i=1,x;i<=k;i++)cin>>x,flg[x]=1;
		dfs1(1,0);
		dfs2(1,0);
		// cerr<<n<<" "<<deg[1]<<endl;
		cout<<f[1]<<endl;
		for(int i=1;i<=n;i++)e[i].clear(),flg[i]=f[i]=g[i]=h[i]=deg[i]=0;
	}
	return 0;
}
```

突然发现考场上好像 `fac[deg[u]-2]` 没判 $\deg=1$，消息了！
