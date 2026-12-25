### Solution

首先是经典容斥，将【至少一个质数出现】转化为【无限制】减【无质数出现】。

然后考虑 DP。设 $f_{i,j}$ 表示前 $i$ 个数，$(\sum_{1\le k\le i}a_k)\bmod p=j$ 的方案数，设 $g_i$ 表示 $[1,n]$ 中合法且 ${}\bmod p=i$ 的方案数。有转移：

$$f_{i,j}=\sum_{k=0}^{p-1}f_{i-1,(j-k)\bmod p}\times g_k$$

不难发现 $f_i$ 为 $f_{i-1}$ 和 $g$ 的循环卷积。设 $F_i(z)=\sum_{j=0}^{p-1}f_{i,j}z^j$，$G(z)=\sum_{i=0}^{p-1}g_iz^i$，有：

$$F_i(z)=G^i(z)\bmod(x^p-1)$$

朴素的多项式快速幂求模可以做到 $O(p^2\log n)$，使用 FFT/MTT 可以做到 $O(p\log p\log n)$。

### Code

$O(p^2\log n)$ 的实现。跑得飞快，目前是本题最优解（237ms）。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
constexpr int N=2e7+5,P=105,mod=20170408;
int n,p,m;
int pri[N],plen;bool v[N];
void sieve(int n){
	for(int i=2;i<=n;i++){
		if(!v[i])pri[++plen]=i;
		for(int j=1;i*pri[j]<=n;j++){
			v[i*pri[j]]=1;
			if(i%pri[j]==0)break;
		}
	}
}
ll f[P],g[P],h[P];
void Mul(ll *f,ll *g,int n){
	memset(h,0,sizeof h);
	for(int i=0;i<n;i++)
		for(int j=0;j<n;j++)
			h[(i+j)%n]=(h[(i+j)%n]+f[i]*g[j])%mod;
	memcpy(f,h,sizeof h);
}
void Pow(ll *f,int n,int k){
	memset(g,0,sizeof g);g[0]=1;
	for(;k;k>>=1,Mul(f,f,n))
		if(k&1)Mul(g,f,n);
	memcpy(f,g,sizeof g);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>p;
	sieve(m);
	for(int i=0;i<p;i++)f[i]=((m-i)/p+(i&&i<=m))%mod;
	Pow(f,p,n);
	ll w1=f[0];
	for(int i=0;i<p;i++)f[i]=((m-i)/p+(i&&i<=m))%mod;
	for(int i=1;i<=plen;i++)f[pri[i]%p]=(f[pri[i]%p]-1+mod)%mod;
	Pow(f,p,n);
	ll w2=f[0];
	cout<<(w1-w2+mod)%mod<<'\n';
	return 0;
}
```
