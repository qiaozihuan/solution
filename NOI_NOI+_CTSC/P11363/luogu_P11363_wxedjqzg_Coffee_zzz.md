对于原树中的某个原点 $u$ 和所有与其相邻的原边 $(u,v_1),\dots,(u,v_d)$，显然在新树中 $(u,v_1),\dots,(u,v_d)$ 之间的新边会形成一条链。

接下来分析新树的构建过程。不妨设遍历起始边为 $(x,y)$：

- 把树从 $(x,y)$ 处分成两部分，并让两部分分别以 $x$ 和 $y$ 为根；
- 对于每部分中的每个结点 $u$，设其父亲为 $f_u$，则所有与 $u$ 相邻的原边之间的新边形成的链一定满足 $(u,f_u)$ 为链的一个端点，而其他原边的顺序无所谓；其中 $f_x=y$，$f_y=x$。

有一个巧妙的想法是，当新树固定时，对于每个结点 $u$，设所有所有与 $u$ 相邻的原边之间的新边形成的链的另一个端点为 $(u,s_u)$，把 $s_u$ 看成 $u$ 的重儿子，则这棵树的两部分相当于各进行了一次树链剖分！设以 $x$ 为链顶的重链的链底为 $a$，以 $y$ 为链顶的重链的链底为 $b$，则根据树链剖分的性质可以得到，把两部分拼起来之后，原树中一定只有**恰好一条从叶子到叶子的重链 $\boldsymbol{\bold{path}(a,b)}$**。

然后我们反过来考虑，当 $\text{path}(a,b)$ 固定时，有多少种新树满足条件。显然，对于 $\text{path}(a,b)$ 上的点 $u$（不包括 $a$ 和 $b$），所有与 $u$ 相邻的原边之间的新边形成的链的两个端点已经固定，方案数为 $(deg_u-2)!$；而对于不在 $\text{path}(a,b)$ 上的点 $u$，所有与 $u$ 相邻的原边之间的新边形成的链的一个端点是固定的，方案数为 $(deg_u-1)!$；拼起来就能得到，当 $\text{path}(a,b)$ 固定时，满足条件的新树的数量为：

$$
\prod_{u\in\text{path}(a,b)} (deg_u-2)! \prod_{u \notin\text{path}(a,b)} (deg_u-1)!
$$

变形一下可得：

$$
\prod_{u=1}^n (deg_u-1)! \prod_{u \in\text{path}(a,b)} (deg_u-1)^{-1}
$$

这里认为 $0^{-1}=1$。

注意需要满足 $\text{path}(a,b)$ 上要有**至少一条给定的关键边**，因为我们要在 $\text{path}(a,b)$ 上选择一条边来构建新树。

于是我们可以任选一个 $deg$ 不小于 $2$ 的点为树的根进行 dp：设 $dp_{u,0/1}$ 表示在以结点 $u$ 为根的子树内，从叶子 $l$ 到结点 $u$ 的路径上没有 / 有关键边的所有叶子 $l$ 的 $\prod\limits_{v \in \text{path}(l,u)}(deg_v-1)^{-1}$ 之和。转移时枚举儿子并计算其对 dp 值和答案的贡献即可。

时间复杂度 $\mathcal O(n)$。

```cpp
const int N=1e5+5,mod=1e9+7;
vector <pii> ve[N];
int n,k,r,e[N];
ll dp[N][2],fac[N],infac[N],inv[N],ans,pro;
bool vis[N];
int ksm(ll a,int b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
void dfs(int u,int f){
	for(auto p:ve[u]){
		int v=p.fi;
		if(v==f) continue;
		dfs(v,u);
		if(vis[p.se]){
			(ans+=dp[v][0]*dp[u][0]+dp[v][0]*dp[u][1]+dp[v][1]*dp[u][0]+dp[v][1]*dp[u][1])%=mod;
			(dp[u][1]+=dp[v][0]*inv[ve[u].size()-1]+dp[v][1]*inv[ve[u].size()-1])%=mod;
		}
		else{
			(ans+=dp[v][0]*dp[u][1]+dp[v][1]*dp[u][0]+dp[v][1]*dp[u][1])%=mod;
			(dp[u][1]+=dp[v][1]*inv[ve[u].size()-1])%=mod;
			(dp[u][0]+=dp[v][0]*inv[ve[u].size()-1])%=mod;
		}
	}
//	cout<<inv[ve[u].size()-1]<<' '<<u<<' '<<dp[u][0]<<' '<<dp[u][1]<<endl;
	if(ve[u].size()==1) dp[u][0]=1;
}
void solve(){
	cin>>n>>k;
	fac[0]=1,infac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	infac[n]=ksm(fac[n],mod-2);
	for(int i=n-1;i>=1;i--) infac[i]=infac[i+1]*(i+1)%mod;
	for(int i=n-1;i>=1;i--) inv[i]=fac[i-1]*infac[i]%mod;
	for(int i=1;i<=n;i++) ve[i].clear(),vis[i]=0,dp[i][0]=dp[i][1]=0;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		ve[u].pb({v,i});
		ve[v].pb({u,i});
	}
	for(int i=1;i<=k;i++) cin>>e[i],vis[e[i]]=1;
	if(n==2) return cout<<1<<endl,void();
	for(int i=1;i<=n;i++) if(ve[i].size()>=2) r=i;
	pro=1,ans=0;
	dfs(r,0);
	for(int i=1;i<=n;i++) pro=pro*fac[ve[i].size()-1]%mod;
	cout<<ans*pro%mod<<endl;
}
```
