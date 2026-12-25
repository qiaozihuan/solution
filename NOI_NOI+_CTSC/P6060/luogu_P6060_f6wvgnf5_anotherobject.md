首先先对于单点算出 $D$，容易发现当 $x=\prod_i p_i^{c_i}$，$D(x)=\prod_i (c_i+1)$，且 $D(x^k)=\prod _i (c_ik+1)$。

想要去掉这个 $k$，尝试生成函数，得到 $D(x^k)=[x^{\omega(x)}]\prod_i(c_ix+1)\prod_ik^ix^{\omega(x)-i}$。其中 $\omega(x)$ 是 $x$ 的质因子个数。

解释一下这个式子？如果你在前面的 $\prod$ 里选择了 $i$ 次 $c_i$，就要在后面选择 $i$ 次 $k$。

所以只需要算出 $\sum_{x=1}^n\prod_i(c_ix+1)$ ，然后第 $i$ 项乘 $k_i$ 就可以了。这个多项式乘法可以看做背包 $O(\omega(x)^2)$ 的计算。

总复杂度 $O(n\omega(x)^2+T\omega(x))$，因为在 $x\le 10^7$ 下 $\omega(x)\le 8$ 所以通过的较为轻松。

extend：背包具有积性，可以直接从除掉最小质因子的位置转移来，不需要每个 $x$ 单独背包，可以优化到 $O(n\omega(x)+T\omega(x))$，但是代码里没写。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=1e7+10;
const int p=998244353;
int prime[M],res,mp[M];
bitset<M>vis;
void sieve(int n){//mp是最小质因子的编号
	for(int i=2;i<=n;i++){
		if(!vis[i]){prime[++res]=i;mp[i]=res;}
		for(int j=1;j<=res&&1ll*prime[j]*i<=n;j++){vis[prime[j]*i]=1;mp[prime[j]*i]=j;if(i%prime[j]==0) break;}
	}
}
int f[M][9],g[2][9];
int c[9],cnt=1;
void init(int n){
	for(int i=1;i<=n;i++){
		int tmp=i,k=mp[i];//统计每个质因子出现次数
		while(tmp!=1){if(mp[tmp]!=k){cnt++; k=mp[tmp];}c[cnt]++; tmp/=prime[mp[tmp]];}
		g[0][0]=1;//每个 x 单独做背包，计算多项式的系数
		for(int j=1;j<=cnt;j++){g[j&1][0]=1; for(int k=1;k<=cnt;k++) g[j&1][k]=(g[(j-1)&1][k]+1ll*g[(j-1)&1][k-1]*c[j]%p)%p;}
		for(int j=0;j<=cnt;j++) f[i][j]=g[cnt&1][j];
		memset(c,0,sizeof c); memset(g,0,sizeof g); cnt=1;
	}
	for(int i=2;i<=n;i++)for(int j=0;j<=8;j++)f[i][j]=(f[i][j]+f[i-1][j])%p;//把多项式做前缀和
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0); 
	sieve(M-10); init(M-10);
	int t; cin>>t; while(t--){
		int n,k; cin>>n>>k;int ans=0,tmp=1;
		for(int i=0;i<=8;i++){ans=(ans+1ll*f[n][i]*tmp%p)%p;tmp=1ll*tmp*k%p;}//每一项乘 k 的 i 次方
		cout<<ans<<"\n";
	} 
}
```
