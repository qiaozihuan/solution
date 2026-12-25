前言：作者是唐人，做法比较复杂

:::warning[定义]
下文认为 $a_i$ 需要满足：$1\le a_i\le up_i$，即 $up_i$ 的含义是 $a_i$ 的上界。
:::

:::info[Hint $1$]
直接限制恰好 $k$ 看上去是极其困难的，有没有什么办法去掉这个限制？
:::

:::success[Solution $1$]

考虑二项式反演。

令 $f(i)$ 表示钦定 $i$ 个下降位置的方案数；$g(i)$ 表示恰好有 $i$ 个下降位置的方案数。

那么显然有：
$$
g(i)=\sum_{j=i}^{n-1} (-1)^{j-i} \binom{j}{i} f(j)
$$
:::


问题即如何求 $f(i)$。
****

:::info[Hint $2$]
考虑被我们钦定的下降位置的具体形态会是什么样？

基于它的形态，如何处理？
:::

:::success[Solution $2$]

考虑这些被钦定的下降位置的形态，它们肯定是会形成若干个连续下降的段，那么设 $dp_{i,j}$ 表示考虑到第 $i$ 个位置，前面有 $j$ 个被钦定的下降位置的方案数。

转移即：
$$
dp_{i,j}=\sum_{k=0}^{i-1} dp_{k,j-i+k+1}\times w(k+1,i)
$$
那么 $f(i)=dp_{n,i}$。

这里 $w(l,r)$ 即区间 $[l,r]$ 单调下降的方案数。
:::

现在问题转化为求 $w(l,r)$。
****

:::info[Hint $3$]
有没有什么办法刻画连续下降这一形态？

或者说，连续下降意味着什么？

对于一个相同的数 $j$，考虑它在不同的下降序列中的排名。
:::

:::success[Solution $3$]
枚举左端点 $L$，设 $F_{i}$ 表示 $[L,L+i-1]$ 单调递减的方案数，再设 $G_{i,j}$ 表示 $[L,L+i-1]$ 单调递减，并且 $a_{L+i-1}>j$ 的方案数。

那么 $F_i$ 可以表示为：
$$
F_i= \sum_{k=0}^i \binom{j}{k} G_{i-k,j} \tag{1}
$$
意思是将序列分成两部分：$>j$ 的和 $\le j$ 的，$\le j$ 的部分可以直接用组合数计算出来，即 $\binom{j}{k}$，$>j$ 的部分即 $G_{i-k,j}$。

令 $p=\min_{x=l}^i up_x$，同时我们还有：

$$
F_{i}=\sum_{j=1}^p G_{i-1,j}  \tag{2}
$$

上式的含义即取 $a_i=j$，那么要求 $a_{i-1}>a_i$。
:::


显然不可能显式求出 $G_{i,j}$，而我们的目标是求出 $F_i$，可以怎么做？

:::info[Hint $4$]
两个未知数，两个等式……

一种想法或许是解方程？
:::


::::success[Solution $4$]
考虑对这个东西进行形似二项式反演的操作：

令 $F(x)=\sum_{i\ge 0} F_i x^i,G(x)=\sum_{i\ge 0} G_{i,j} x^i$。

我们注意到：$\sum_{k\ge 0} \binom{j}{k} x^{k} = (x+1)^j$。

由前面的式 $(1)$，那么有：
$$
\begin{aligned}
F(x)&=(x+1)^j G(x)\\
G(x) &= F(x) (1+x)^{-j}\\
\sum_{i\ge 0} G_{i,j} x^i&= \left(\sum_{i\ge 0} F_i x^i\right) \left(\sum_{i\ge 0} (-1)^i \binom{j+i-1}{i}  x_i\right)
\end{aligned}
$$

:::warning[为啥啊]
关于 ${(x+1)}^{-j}$ 的展开，可见[广义二项式定理（得往下翻一点）](https://baike.baidu.com/item/%E4%BA%8C%E9%A1%B9%E5%BC%8F%E5%AE%9A%E7%90%86/7134359)。
:::

与式 $(1)$ 比较一下系数，有：
$$
G_{i,j}=\sum_{k=0}^i (-1)^k \binom{j+k-1}{k} F_{i-k}
$$
然后将 $G_{i,j}$ 代入式 $(2)$：
$$
F_i=\sum_{j=1}^p \sum_{k=0}^{i-1} (-1)^k \binom{j+k-1}{k} F_{i-1-k}
$$
::::


于是我们得到了 $F_i$ 的递推。

:::info[Hint $5$]
看上去还是不好做，能不能推下式子消掉 $j$ 的枚举？
:::

:::success[Solution $5$]
$$
\begin{aligned}
\sum_{j=1}^p \sum_{k=0}^{i-1} (-1)^k \binom{j+k-1}{k} F_{i-1-k} &= \sum_{k=0}^{i-1} (-1)^k F_{i-1-k}\left( \sum_{j=1}^p \binom{j+k-1}{k} \right)
\\
&=  \sum_{k=0}^{i-1} (-1)^k F_{i-1-k} \binom{p+k}{k+1}
\\
&= \sum_{k=0}^{i-1} (-1)^k\binom{p+k}{k+1} F_{i-1-k} 
\end{aligned}
$$

我们成功地消去了 $j$ 项。
:::

于是我们可以 $O(n^3)$ 预处理出全部的 $w(l,r)$。

:::info[关于组合数的计算]

组合数可以 $O(n)$ 计算下降幂求出。

以及不需要每次重新 $O(n)$ 计算组合数，因为：

$$
\binom{n+1}{m+1} = \binom{n}{m} \times \frac{n+1}{m+1}
$$

:::

****

综上，我们在 $O(Tn^3)$ 的时间复杂度内解决了这道题目，给出一份代码：

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e9
#define endl '\n'
#define mod 998244353
#define frein freopen(".in","r",stdin);
#define freout freopen(".out","w",stdout);
#define pii pair<int,int>
using namespace std;
const int maxn=1e3+10;

int T,f[maxn],g[maxn],dp[maxn][maxn],w[maxn][maxn],up[maxn],F[maxn],n,m,V,fac[maxn],inv[maxn],Inv[maxn];

int qpow(int a,int x){
	int res=1;
	for(;x;x>>=1,a=a*a%mod)if(x&1)res=res*a%mod;
	return res;
}

void Init(){
	fac[0]=inv[0]=1;
	for(int i=1;i<=(n<<1);i++)fac[i]=fac[i-1]*i%mod;
	inv[n<<1]=qpow(fac[n<<1],mod-2);
	for(int i=(n<<1)-1;i;i--)inv[i]=inv[i+1]*(i+1)%mod;
	for(int i=1;i<=(n<<1);i++)Inv[i]=qpow(i,mod-2);
}

int C(int n,int m){
	int res=1;
	for(int i=0;i<m;i++)res=res*(n-i)%mod;
	return res*inv[m]%mod;
}

void SolveQJ(int L){
	memset(F,0,sizeof(F));
	int p=inf; F[0]=1;
	for(int i=1;i<=(n-L+1);i++){
		p=min(p,up[L+i-1]); int Fac=C(p,1);
		for(int k=0;k<i;Fac=Fac*(p+k+1)%mod*Inv[k+2]%mod,k++)
			if(k&1)F[i]=(F[i]-Fac*F[i-1-k]%mod+mod)%mod;
			else F[i]=(F[i]+Fac*F[i-1-k]%mod)%mod;
	} for(int i=L;i<=n;i++)w[L][i]=F[i-L+1];
}

void SolveDP(){
	memset(dp,0,sizeof(dp));
	dp[0][0]=1;
	for(int i=1;i<=n;i++)
		for(int j=0;j<=i;j++)
			for(int k=0;k<i;k++)
				if(j-i+k+1>=0)dp[i][j]=(dp[i][j]+dp[k][j-i+k+1]*w[k+1][i]%mod)%mod;
}

int CC(int n,int m){return fac[n]*inv[n-m]%mod*inv[m]%mod;}

void SolveRC(){
	memset(g,0,sizeof(g));
	for(int i=0;i<n;i++)f[i]=dp[n][i];
	for(int i=0;i<n;i++)
		for(int j=i;j<n;j++)
			if((j-i)&1)g[i]=(g[i]-CC(j,i)*f[j]%mod+mod)%mod;
			else g[i]=(g[i]+CC(j,i)*f[j]%mod)%mod;
}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	cin>>T,n=500,Init();
	while(T--){
		cin>>n>>m>>V;
		for(int i=1;i<=n;i++)up[i]=V;
		for(int i=1,x,y;i<=m;i++)cin>>x>>y,up[x]=min(up[x],y);
		for(int i=1;i<=n;i++)SolveQJ(i);
		SolveDP(),SolveRC();
		for(int i=0;i<n;i++)cout<<g[i]<<" "; 
		cout<<endl;
	}
	return 0;
}
```
:::
