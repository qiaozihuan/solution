设 $p_u$ 表示结点 $u$ 的父亲，$son_{u}$ 表示所有结点 $u$ 的儿子组成的集合，$f_{u,i}$ 表示结点 $u$ 位于 dfs 序的第 $i$ 位的方案数，$g_{u,i}$ 表示在**只考虑结点 $\boldsymbol{p_u}$ 的儿子的顺序**的情况下，结点 $u$ 在 dfs 序中的位置比 $p_u$ 在 dfs 序中的位置大 $i$ 的方案数，则有：

$$
f_{u,i}=\sum_{j=1}^{i-1} f_{p_u,j} \times \frac{g_{u,i-j}}{|son_{p_u}|!}
$$

接下来考虑怎么求 $g_{u,i}$。此时相当于要对集合 $S=son_{p_u} \setminus \{u\}$ 做一个 01 背包。设 $m=|S|$，$siz_u$ 表示以结点 $u$ 为根的子树大小，$h_{S,i,j,k}$ 表示考虑到 $S$ 中的第 $i$ 个数，目前一共选了 $j$ 个数，选了的数的 $siz_u$ 之和为 $k$ 的方案数，则有：

$$
g_{u,k}=\sum_{j=0}^{m} h_{u,m,j,k-1} \times j! \times (m-j)!
$$

不过直接计算 $h_{S,i,j,k}$ 的时间复杂度是 $\mathcal O(n^4)$ 的，需要使用回退背包优化。具体地，考虑对每个 $S=son_u$ 计算 $h_{S,i,j,k}$，在求 $g_{v,i}$ 时把结点 $v$ 的贡献回退掉即可。这样每个结点只会位于最多一个背包中，时间复杂度 $\mathcal O(n^3)$。

```c++
const int N=505,mod=998244353;
int n,fac[N],infac[N],p[N],son[N],siz[N],f[N][N],g[N][N],h[N][N];
vector <int> ve[N];
void add(int &a,int b){
	a+=b;
	if(a>=mod) a-=mod;
}
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=1ll*res*a%mod;
		b>>=1,a=1ll*a*a%mod;
	}
	return res;
}
void init(int u){
	siz[u]=1;
	for(auto v:ve[u]) if(v!=p[u]) p[v]=u,init(v),siz[u]+=siz[v],son[u]++;
}
void dfs(int u){
	memset(h,0,sizeof h);
	h[0][0]=1;
	for(auto v:ve[u]){
		if(v==p[u]) continue;
		for(int j=son[u]-1;j>=0;j--) for(int k=siz[u]-siz[v];k>=0;k--) add(h[j+1][k+siz[v]],h[j][k]);
	}
	for(auto v:ve[u]){
		if(v==p[u]) continue;
		for(int j=0;j<=son[u]-1;j++) for(int k=0;k<=siz[u]-siz[v];k++) add(h[j+1][k+siz[v]],mod-h[j][k]);
		for(int k=1;k<=siz[u];k++) for(int j=0;j<son[u];j++) add(g[v][k],1ll*h[j][k-1]*fac[j]%mod*fac[son[u]-1-j]%mod);
		for(int j=son[u]-1;j>=0;j--) for(int k=siz[u]-siz[v];k>=0;k--) add(h[j+1][k+siz[v]],h[j][k]);
		for(int i=1;i<=n;i++) for(int j=1;j<i;j++) add(f[v][i],1ll*f[u][j]*g[v][i-j]%mod*infac[son[u]]%mod);
	}
	for(auto v:ve[u]) if(v!=p[u]) dfs(v);
}
void solve(){
	cin>>n,fac[0]=infac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod;
	infac[n]=ksm(fac[n],mod-2);
	for(int i=n-1;i>=1;i--) infac[i]=1ll*infac[i+1]*(i+1)%mod;
	for(int i=1,u,v;i<n;i++) cin>>u>>v,ve[u].pb(v),ve[v].pb(u);
	init(1),f[1][1]=1;
	for(int u=1;u<=n;u++) f[1][1]=1ll*f[1][1]*fac[son[u]]%mod;
	dfs(1);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++) cout<<f[i][j]<<' ';
		cout<<endl;
	}
}
```
