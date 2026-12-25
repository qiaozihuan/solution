> *迷い星のうた……*

看到平方肯定拆贡献啊，变成算两条长度为 $l$ 的链，设这两条链的并集为 $S$，那么贡献为 $k^{n-|S|}$。

并集这个限制太难处理了，容斥搞成交集。发现你这个贡献跟集合的大小有关，所以需要搞一个二项式反演。

先搞个预处理 $g_{u,v,i}$ 表示从 $u$ 走到 $v$ 走 $i$ 步的方案数。再搞个 DAG 拓扑序 DP 设 $f_{u,x,y,k}$ 表示当前在 $u$ 且钦定了这个点，第一条链长度为 $x$，第二条长度为 $y$，一共钦定了 $k$ 个点。转移枚举一个点 $v$，对 $x,y$ 这两维是一个卷积。直接转移复杂度 $O(n^2l^5)$

注意这两维卷积卷的是同一个多项式，所以可以分开来卷，优化到 $O(l^3)$（其实就算不是一个多项式也可以在不用 FFT 的情况下做到 $O(l^3)$）。考虑再优化，注意到我们只关心所有方案的 $k^{|S|}$ 之和，并不用必须求出每个长度的具体是多少。先推推式子，设 $f_i$ 表示最终钦定 $i$ 个点的方案数，根据二项式反演，答案为：

$$
\begin{aligned}
&\quad\sum_{i=0}^nk^{n-2l+i+1}\sum_{j=i}^n(-1)^{j-i}\binom{j}{i}f_j\\
&=k^{n-2l+1}\sum_{i=0}^n(-k)^{i}\sum_{j=i}^n(-1)^j\binom{j}{i}f_j\\
&=k^n\sum_{j=0}^nf_j(-1)^j\sum_{i=0}^j\binom{j}{i}(-k)^{i}\\
&=k^n\sum_{j=0}^nf_j(-1)^j(1-k)^j\\
&=k^n\sum_{j=0}^nf_j(k-1)^j
\end{aligned}
$$

于是可以把贡献拆到每次转移上，乘上一个 $(k-1)$，这样就省掉了最后一维。

复杂度 $O(n^2l^3)$。

代码实现时注意常数。可以调换循环顺序和特判。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
typedef pair<int,int> pii;
#define fi first
#define se second
#define pb push_back
#define mp make_pair
const int N=310,L=22,mod=998244353;
int id,n,k,l,m;
vector<pii> G[N];
int f[N][L][L],t[L][L],g[N][N][L],st[N][L],ed[N][L];
int tops[N],deg[N];
int qpow(ll a,int k=mod-2){
	ll res=1;
	while(k){
		if(k&1)res=res*a%mod;
		a=a*a%mod;
		k>>=1;
	}
	return res;
}
signed main(){
//	freopen("party7.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>id>>n>>k>>l>>m;
	for(int i=1;i<=m;i++){
		int u,v,c;
		cin>>u>>v>>c;
		G[u].pb(mp(v,c));
		deg[v]++;
	}
	queue<int> q;
	for(int i=1;i<=n;i++)
		if(!deg[i])q.push(i);
	int tp=0;
	while(q.size()){
		int u=q.front();q.pop();
		tops[++tp]=u;
		for(pii p:G[u]){
			int v=p.fi;
			deg[v]--;
			if(!deg[v])q.push(v);
		}
	}
	for(int si=1;si<=n;si++){
		int s=tops[si];
		g[s][s][1]=1;
		for(int ui=si;ui<=n;ui++){
			int u=tops[ui];
			for(pii p:G[u]){
				int v=p.fi,w=p.se;
				for(int i=1;i<=l;i++){
					g[s][v][i]=(g[s][v][i]+1ll*g[s][u][i-1]*w%mod)%mod;
				}
			}
		}
	}
	for(int i=1;i<=l;i++)
		for(int u=1;u<=n;u++)
			for(int v=1;v<=n;v++)
				ed[v][i]=(ed[v][i]+g[u][v][i])%mod,
				st[u][i]=(st[u][i]+g[u][v][i])%mod;
	for(int ui=n;ui>=1;ui--){
		int u=tops[ui];
		for(int vi=ui;vi<=n;vi++){
			int v=tops[vi];
			memset(t,0,sizeof(t));
			for(int x=1;x<=l;x++){
				if(!g[u][v][x+1])continue;
				for(int i=x+1;i<=l;i++)
					for(int j=1;j<=l;j++)
						t[i][j]=(t[i][j]+1ll*f[v][i-x][j]*g[u][v][x+1]%mod)%mod;
			}
			for(int x=1;x<=n;x++){
				if(!g[u][v][x+1])continue;
				for(int i=1;i<=l;i++)
					for(int j=x+1;j<=l;j++)
						f[u][i][j]=(f[u][i][j]+1ll*t[i][j-x]*g[u][v][x+1]%mod)%mod;
			}
		}
		for(int i=1;i<=l;i++)
			for(int j=1;j<=l;j++)
				f[u][i][j]=(1ll*f[u][i][j]*(k-1)%mod+1ll*st[u][i]*st[u][j]%mod*(k-1)%mod)%mod;
	}
	ll ans=0;
	for(int u=1;u<=n;u++)
		ans=(ans+ed[u][l])%mod;
	ans=ans*ans%mod;
	for(int u=1;u<=n;u++)
		for(int i=1;i<=l;i++)
			for(int j=1;j<=l;j++)
				ans=(ans+1ll*f[u][i][j]*ed[u][l-i+1]%mod*ed[u][l-j+1]%mod)%mod;
	if(n-2*l+1<0)ans=ans*qpow(qpow(k),2*l-n-1)%mod;
	else ans=ans*qpow(k,n-2*l+1)%mod;
	cout<<ans<<endl;
	return 0;
}
```
