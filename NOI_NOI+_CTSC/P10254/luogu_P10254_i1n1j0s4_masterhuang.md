推销[博客](https://www.cnblogs.com/HaHeHyt/p/17773631.html)！第 $16$ 篇。

只有写了题解才能明白每一步的原委。

考虑拆 $i$：

$\begin{aligned}
\sum\limits_{i=1}^n ia_i&=\sum\limits_{i=1}^n a_i\left(\sum\limits_{j<i}[a_i>a_j]+[a_i<a_j]+1\right)\\
&=\sum\limits_{i=1}^n a_i\left(a_i-\sum\limits_{j>i}[a_i>a_j]+\sum\limits_{j<i}[a_i<a_j]\right)\\
&=\sum\limits_{i=1}^n i^2+\sum\limits_{i=1}^n a_i\left(\sum\limits_{j<i}[a_i<a_j]-\sum\limits_{j>i}[a_i>a_j]\right)\\
&=\sum\limits_{i=1}^n i^2+\sum\limits_{i=1}^n a_i\sum\limits_{j<i}[a_i<a_j]-\sum\limits_{i=1}^n a_i\sum\limits_{j>i}[a_i>a_j]
\end{aligned}$

对最后两部分 **dp** 即可。

---

首先套路性地记 $f_{i,j}$ 表示填到 $i$，逆序对数为 $j$ 的方案数。

则 $f_{i,j}=\sum\limits_{0\le k<i} f_{i-1,j-k}$，记下 $f$ 的前缀和进行前缀和优化即可。

则前半部分的总贡献为 $f_{n,k}\times \sum\limits_{i=1}^n i^2$。

记 $g_{i,j}$ 表示填到 $i$，逆序对数为 $j$ 的方案中当前所有 $\sum\limits_{i=1}^n a_i\sum\limits_{j>i}[a_i>a_j]$ 的和。

则 $g_{i,j}=\sum\limits_{0\le k<i}g_{i-1,j-k}+i\times k\times f_{i-1,j-k}$。

类似记 $h_{i,j}$ 表示填到 $i$，逆序对数为 $j$ 的方案中当前所有 $\sum\limits_{i=1}^n a_i\sum\limits_{j<i}[a_i<a_j]$ 的和。

考虑倒着做，令 $t=n-i+1$，$h_{i,j}=\sum\limits_{0\le k<t}h_{i+1,j-k}+i\times k\times f_{i+1,j-k}$。

此时若正着做，则有：$h_{i,j}=\sum\limits_{0\le k<i}h_{i-1,j-k}+(n-i+1)\times k\times f_{i-1,j-k}$。

考虑 $U=h-g$，则 $U_{i,j}=\sum\limits_{0\le k<i}U_{i-1,j-k}+(n-2i+1)\times k\times f_{i-1,j-k}$。

答案为 $f_{n,k}\times \sum\limits_{i=1}^n i^2+U_{n,k}$。

记下 $U$ 的前缀和和 $jf_{i,j}$ 的前缀和，优化 **dp** 即可。具体细节看代码。

复杂度 $O(nk)$，空间复杂度经过优化后为 $O(k)$。

代码：

```cpp
//洛谷 P10254
//https://www.luogu.com.cn/problem/P10254
#include<bits/stdc++.h>
#define LL long long
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=305,M=N*(N-1)/2+5,mod=998244353;
int n,k,f[M],F[M],s[M],g[M],G[M];
inline int md(int x){return x>=mod?x-mod:x;}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>n>>k;
	f[0]=1;for(int i=0;i<=k;i++) F[i]=1;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=k;j++) f[j]=md(F[j]-((j>=i)?F[j-i]:0)+mod),
			g[j]=md((1ll*(G[j]-((j>=i)?G[j-i]:0))+1ll*(n-2*i+1)*j*f[j]-1ll*(n-2*i+1)*(s[j]-((j>=i)?s[j-i]:0)))%mod+mod);
		F[0]=f[0],G[0]=g[0];
		for(int j=1;j<=k;j++) F[j]=md(F[j-1]+f[j]),G[j]=md(G[j-1]+g[j]),s[j]=(s[j-1]+1ll*j*f[j])%mod;
	}
	return cout<<(1ll*n*(n+1)*(n*2+1)/6%mod*f[k]+g[k])%mod,0;
}
```
