考虑枚举一下点权最小值 $L$，限制转化为链上点权在 $[L,L+k]$ 内，为了防止计重我们需要强制钦定此时最小值取到了 $L$，具体做法只需要减去在区间 $[L+1,L+k]$ 内的方案即可。

限制区间后一个点的取值为 $[\max(L,l_i),\min(L+k,r_i)]$ 和 $[\max(L+1,l_i),\min(L+k,r_i)]$，由于 $\max,\min$ 比较恶心，你考虑把他拆掉，你发现 $max(x,C)$ 可以拆为 $[1,C]$ 内的 $C$ 与 $[C+1,\infty]$ 内的 $x$ 或者是 $[1,C-1]$ 内的 $C$ 与 $[C,\infty]$ 内的 $x$，你发现断点可以是 $x$ 或者 $x-1$，于是上面两个区间只需要四个断点 $l_i,l_i - k,r_i,r_i - k$。

在每一段内你发现每个点的取值方案是一个关于 $L$ 的一次多项式，每个点的所有取值之和是一个关于 $L$ 的二次多项式，所有取值方案就是所有链的链上点多项式乘积也就是一个关于 $L$ 的 $n$ 次多项式，所有取值方案和是一个关于 $L$ 的 $n+1$ 次多项式，因此虽然每一段的取值可能很大，但是一段 $L$ 的贡献是一个关于 $L$ 的 $n+2$ 次多项式，如果你能 $O(n)$ 地计算一个 $L$ 的贡献的话，对每一段前 $n+2$ 个点暴力求解再插值即可做到 $O(n^3)$。

怎么 $O(n)$ 地计算一个 $L$ 的贡献呢？不妨 $dp_{i,0/1},g_{i,0/1}$ 分别表示链的一个端点是 $i$，另一个端点在其子树内或者子树外，链数量与所有链权值和，于是在树上 $O(n)$ 地做一次换根 dp 即可计算。


```cpp
#include<bits/stdc++.h>
#define max(a,b) (a>b?a:b)
#define min(a,b) (a<b?a:b)
using namespace std;
const int mod = 1e9+7;
const int inv = (mod+1)/2;
const int maxn = 204;
int l[maxn],r[maxn];
int L[maxn],R[maxn]; 
int n,k;
long long ch[maxn],sum[maxn];
long long dp[maxn],g[maxn];//另一个端点在子树内 另一个端点在子树外 
long long DP[maxn],G[maxn];
vector<int> E[maxn];
int dfn[maxn],dfncnt;
int fa[maxn];
void dfs(int u){
	dfn[++dfncnt]=u;
	for(int v:E[u]){
		if(v!=fa[u]){
			fa[v]=u;
			dfs(v);
		}
	}
}
long long f;
inline long long F(int x){
	long long ans=0;
	f=0;
	for(int i=1;i<=n;i++) L[i]=max(x,l[i]),R[i]=min(x+k,r[i]),ch[i]=max(0,R[i]-L[i]+1),sum[i]=1ll*(L[i]+R[i])%mod*ch[i]%mod*inv%mod;
	for(int i=1;i<=n;i++) dp[i]=DP[i]=0;
	for(int i=n;i>=1;i--){
		int u=dfn[i];
		dp[u]=(dp[u]+ch[u])%mod;
		DP[u]=(DP[u]+sum[u])%mod;
		if(fa[u]==0) break;
		dp[fa[u]]=(dp[fa[u]]+ch[fa[u]]*dp[u]%mod)%mod;
		DP[fa[u]]=(DP[fa[u]]+sum[fa[u]]*dp[u]%mod+ch[fa[u]]*DP[u]%mod)%mod;
	}
	for(int i=2;i<=n;i++){
		int u=dfn[i];
		g[u]=(dp[fa[u]]+g[fa[u]]+mod-ch[fa[u]]*dp[u]%mod)%mod*ch[u]%mod;
		G[u]=(sum[u]*((dp[fa[u]]+g[fa[u]]+mod-ch[fa[u]]*dp[u]%mod)%mod)%mod+ch[u]*((DP[fa[u]]+G[fa[u]]+mod+mod-sum[fa[u]]*dp[u]%mod-ch[fa[u]]*DP[u]%mod)%mod)%mod)%mod;
	}
	for(int i=1;i<=n;i++) ans=(ans+DP[i]+G[i]+sum[i])%mod,f=(f+dp[i]+g[i]+ch[i])%mod;//每条路径均被算两次
	for(int i=1;i<=n;i++) L[i]=max(x+1,l[i]),R[i]=min(x+k,r[i]),ch[i]=max(0,R[i]-L[i]+1),sum[i]=1ll*(L[i]+R[i])%mod*ch[i]%mod*inv%mod;
	for(int i=1;i<=n;i++) dp[i]=DP[i]=0;
	for(int i=n;i>=1;i--){
		int u=dfn[i];
		dp[u]=(dp[u]+ch[u])%mod;
		DP[u]=(DP[u]+sum[u])%mod;
		if(fa[u]==0) break;
		dp[fa[u]]=(dp[fa[u]]+ch[fa[u]]*dp[u]%mod)%mod;
		DP[fa[u]]=(DP[fa[u]]+sum[fa[u]]*dp[u]%mod+ch[fa[u]]*DP[u]%mod)%mod;
	}
	for(int i=2;i<=n;i++){
		int u=dfn[i];
		g[u]=(dp[fa[u]]+g[fa[u]]+mod-ch[fa[u]]*dp[u]%mod)%mod*ch[u]%mod;
		G[u]=(sum[u]*((dp[fa[u]]+g[fa[u]]+mod-ch[fa[u]]*dp[u]%mod)%mod)%mod+ch[u]*((DP[fa[u]]+G[fa[u]]+mod+mod-sum[fa[u]]*dp[u]%mod-ch[fa[u]]*DP[u]%mod)%mod)%mod)%mod;
	}
	for(int i=1;i<=n;i++) ans=(ans+1ll*mod*3-DP[i]-G[i]-sum[i])%mod,f=(f+1ll*mod*3-dp[i]-g[i]-ch[i])%mod;//每条路径均被算两次
	f=f*inv%mod;
	return ans*inv%mod;	
}
long long ans1,ans2;
inline long long qpow(long long a,int b){
	long long res=1;
	for(int i=0;i<=30;i++){
		if((1<<i)&b){
			res=res*a%mod;
		}
		a=a*a%mod;
	}
	return res;
}
const int warma = 202;
void solve(){
	vector<int> X;
	for(int i=1;i<=n;i++) X.push_back(l[i]),X.push_back(max(1,r[i]-k)),X.push_back(max(1,l[i]-k)),X.push_back(max(1,r[i]));
	X.push_back(1);
	X.push_back(mod-1);
	sort(X.begin(),X.end());
	for(int i=0;i+1<X.size();i++){
		int lt=X[i],rt=X[i+1]-1;
		if(lt>rt) continue;
		if(rt-lt+1<=warma){
			for(int j=lt;j<=rt;j++) ans2=(ans2+F(j))%mod,ans1=(ans1+f)%mod;
		}else{
			vector<long long> px,py,pX,pY;
			int sum1=0,sum2=0;
			for(int j=lt;j<=lt+warma-1;j++){
				sum2=(sum2+F(j))%mod;
				sum1=(sum1+f)%mod;
				px.push_back(j%mod);
				py.push_back(sum1);
				pX.push_back(j%mod);
				pY.push_back(sum2);
			}
    		for(int p1=0;p1<warma;p1++){
        		long long res=py[p1];
        		long long mul1=1,mul2=1;
        		for(int p2=0;p2<warma;p2++){
            		if(p1==p2) continue;
           			mul2=mul2*((px[p1]+mod-px[p2])%mod)%mod;
            		mul1=mul1*((rt+mod-px[p2])%mod)%mod;
        		}
        		res=res*mul1%mod*qpow(mul2,mod-2)%mod;
        		ans1=(ans1+res)%mod;
    		}
    		for(int p1=0;p1<warma;p1++){
        		long long res=pY[p1];
        		long long mul1=1,mul2=1;
        		for(int p2=0;p2<warma;p2++){
            		if(p1==p2) continue;
           			mul2=mul2*((pX[p1]+mod-pX[p2])%mod)%mod;
            		mul1=mul1*((rt+mod-pX[p2])%mod)%mod;
        		}
        		res=res*mul1%mod*qpow(mul2,mod-2)%mod;
        		ans2=(ans2+res)%mod;
    		}
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>l[i]>>r[i];
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		E[u].push_back(v);
		E[v].push_back(u);
	}
	dfs(1);
	solve();
	cout<<ans1<<' '<<ans2<<'\n';
	return 0;
}
/*
5 1
3 6
5 6
1 8
1 4
3 6
2 1
3 2
4 1
5 2
*/
```
