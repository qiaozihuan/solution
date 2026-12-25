求本质不同子序列 dp 方程：$f_i=2\times f_{i-1}-f_{lst_{a_i}-1}$。

对于本题的 dp 方程：$f_i=2\times f_{i-1}-f_{i-m-1}$。

这个式子可以抽象成走路计数问题，即往前走 $1$ 步，价值乘二；往前走 $m+1$ 步，代价取相反数，求所有走到 $n$ 的方案代价。

可以发现，其怎么走不重要，重要的是往前走 $m+1$ 步的次数，可以枚举这个次数，这样就能简单求出最后的价值，走路方案可以抽象成格路计数问题。

答案就为 $\sum\limits_{i=0}^{\left \lfloor \frac{n}{m+1} \right \rfloor } (-1)^i\times 2^{n-(m+1)\times i} \times \binom{n-(m+1)\times i+i}{i}$。

这是一个调和级数，时间复杂度是 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e6+5;
const int inf=2e6;
const int mod=1e9+7;
int n,q,x,ans[N],vis[N],fac[N],inv[N],two[N];
int ksm(int a,int b){
	int sum=1;
	while(b){
		if(b&1)sum=1ll*sum*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return sum;
}
int c(int n,int m){
	if(n<0||m<0||n<m)return 0;
	return 1ll*(1ll*fac[n]*inv[m]%mod)*inv[n-m]%mod;
}
int solve(int m){
	if(vis[m])return ans[m];
	vis[m]=1;
	int res=0;
	for(int i=0;i<=n/(m+1);i++){
		int cnt=1ll*two[n-(m+1)*i]*c(n-(m+1)*i+i,i)%mod;
		if(i&1)res=(res-cnt+mod)%mod;
		else res=(res+cnt)%mod;
	}
	return ans[m]=res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >>n>>q;
	fac[0]=two[0]=1;
	for(int i=1;i<=inf;i++)fac[i]=1ll*i*fac[i-1]%mod,two[i]=2ll*two[i-1]%mod;
	inv[inf]=ksm(fac[inf],mod-2);
	for(int i=inf-1;i>=0;i--)inv[i]=1ll*inv[i+1]*(i+1)%mod;
	while(q--){
		cin >>x;
		cout <<solve(x)<<"\n";
	}
	return 0;
}

```
