### 思路

对于一个点，我们想让 $p_u=u$，要满足 $p_{fa_u}<u$，考虑设 $dp_{u,i}$ 表示不考虑 $u$ 子树内的点且 $p_u=i$ 的方案数。

转移考虑把新加进来的点插到旧的拓扑序内 $dp_{v,y}=dp_{u,x}\cdot\frac{(siz_u-siz_v)!}{cnt_u}\cdot\frac{siz_u}{siz_u-siz_v}\cdot{n-x-siz_v\choose siz_u-siz_v-1}$，其中 $cnt_u=\prod\limits_{v\in subtree(u)}siz_v$，注意到转移跟 $y$ 没有关系，差分可做到 $O(n)$。

对于点 $u$，答案为 $dp_{u,u}\cdot\frac{siz_i!}{cnt_i}\cdot{n-i\choose siz_i-1}$。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod=998244353;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,siz[5010],fac[5010],inv[5010],cnt[5010],icnt[5010],dp[5010][5010],invi[5010];vector<int>e[5010];
int qpow(int x,int y){int ans=1;for(;y;y>>=1,x=x*x%mod) if(y&1) ans=ans*x%mod;return ans;}
int c(int n,int m){if(n<m) return 0;return fac[n]*inv[m]%mod*inv[n-m]%mod;}
signed main(){
	n=read();for(int i=2;i<=n;i++) e[read()].push_back(i);
	for(int i=fac[0]=1;i<=n;i++) fac[i]=fac[i-1]*i%mod,invi[i]=qpow(i,mod-2);inv[n]=qpow(fac[n],mod-2);for(int i=n-1;~i;i--) inv[i]=inv[i+1]*(i+1)%mod;
	function<void(int)>dfs=[&](int u){siz[u]=cnt[u]=1;for(auto v:e[u]){dfs(v);siz[u]+=siz[v];(cnt[u]*=cnt[v])%=mod;}(cnt[u]*=siz[u])%=mod;icnt[u]=qpow(cnt[u],mod-2);};dfs(1);
	function<void(int)>DP=[&](int u){
		for(auto v:e[u]){
			for(int i=1;i<=n;i++) (dp[v][i+1]+=dp[u][i]*fac[siz[u]-siz[v]]%mod*icnt[u]%mod*cnt[v]%mod*siz[u]%mod*invi[siz[u]-siz[v]]%mod*c(n-i-siz[v],siz[u]-siz[v]-1)%mod)%=mod;
			for(int i=1;i<=n;i++) (dp[v][i]+=dp[v][i-1])%=mod;DP(v);
		}
	};dp[1][1]=1;DP(1);for(int i=1;i<=n;i++) cout<<dp[i][i]*fac[siz[i]]%mod*icnt[i]%mod*c(n-i,siz[i]-1)%mod<<' ';
	return 0;
}
```
