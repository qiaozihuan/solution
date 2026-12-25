## 题意

给定 $n,m,k$，计数满足以下条件的数对 $(i,j)$：

1. $0\leq i\leq n,0\leq j\leq\min(i,m)$。
2. $k\mid{i\choose j}$。

其中 $1\leq n,m\leq 10^{18},k\leq 100$ 且 $k$ 是质数。多测 $T\leq 100$。答案对 $10^9+7$ 取余。

## 解析

需计数的数对即满足以下条件的数对：

$$
{i\choose j}\bmod k=0
$$

由于 $k$ 是质数，不难联想到 Lucas 定理。

Lucas 定理是说，对于任意的自然数 $n,m$ 和质数模数 $p$，有以下的式子：

$$
{n\choose m}\bmod p=\prod_{i=0}^{k}{n_i\choose m_i}\bmod p
$$

其中，$n_i,m_i$ 是 $n,m$ 的 $p$ 进制展开。

当某一位 $m_i>n_i$ 时，则原式等于 $0$。

这和原题十分契合。也就是说，原题需要统计的是：数对 $(i,j)$ 满足在 $k$ 进制展开下，存在某一位使得 $i$ 在这一位上的位值小于 $j$ 在这一位上的位值。

这个问题可以使用数位 DP 解决了。

直接 DP 稍微复杂，可以容斥。考虑统计 $k$ 进制展开下 $i$ 的每一位位值都大于 $j$ 对应位的位值的方案。

直接设 $f_{pos,mxi,mxj}$ 表示还剩 $pos$ 位没填，$i$ 是否达到上界，$j$ 是否达到上界进行统计。

转移简单，不做赘述。接下来计算总方案数。

总方案数即满足 $0\leq i\leq n,0\leq j\leq\min(i,m)$ 的数对个数。

首先发现 $m>n$ 时，$m$ 没有用，故可以认为 $m\leq n$。

考虑分类讨论。

第一类，有 $\min(i,m)=i$，即 $0\leq i\leq m$。

每个 $i$ 对应产生 $i+1$ 个 $j$，于是这一类的贡献：

$$
\sum_{i=0}^{m}(i+1)=\dfrac{(m+1)(m+2)}{2}
$$

第二类，有 $\min(i,m)=m$，即 $m+1\leq i\leq n$。

由于 $j\leq m$，则每个 $i$ 固定对应 $m+1$ 个 $j$，共有 $(n-m)$ 个可行的 $i$。这一类贡献：

$$
(n-m)(m+1)
$$

总方案数即：

$$
\dfrac{(m+1)(m+2)}{2}+(n-m)(m+1)
$$

减去 DP 的不合法方案数即所求的答案。注意本题需要使用 `__int128`。

总方案数 $\mathcal O(1)$ 计算。

DP 的复杂度为 $\mathcal O(k^2)$。

总时间复杂度 $\mathcal O(Tk^2)$。可以通过。

### Code

```cpp
//快读快写直接复制了联合省选 2024 魔法手杖的下发文件
#include<bits/stdc++.h>
using namespace std;
#define int __int128
int dp[70][2][2];
int n1[70],n2[70];
const int mod=1e9+7;
const int inv2=500000004;
int n,m,k;
void read(int &x){
	// read a __int128 variable
	char c; bool f = 0;
	while(((c = getchar()) < '0' || c > '9') && c != '-');
	if(c == '-'){f = 1; c = getchar();}
	x = c - '0';
	while((c = getchar()) >= '0' && c <= '9')x = x * 10 + c - '0';
	if(f) x = -x;
}
void write(int x){
	// print a __int128 variable
	if(x < 0){putchar('-'); x = -x;}
	if(x > 9)write(x / 10);
	putchar(x % 10 + '0');
}
int dfs(int pos,int mxa,int mxb)
{
	if(pos==0)
	{
		return 1;
	}
	if(~dp[pos][mxa][mxb])
	{
		return dp[pos][mxa][mxb];
	}
	int upa=(mxa?n1[pos]:k-1);
	int upb=(mxb?n2[pos]:k-1);
	int ans=0;
	for(int i=0;i<=upa;++i)
	{
		for(int j=0;j<=min(upb,i);++j)
		{
			ans+=dfs(pos-1,mxa&&i==upa,mxb&&j==upb);
			ans%=mod;
		}
	}
	return dp[pos][mxa][mxb]=ans;
}
int solve()
{
	memset(n1,0,sizeof(n1));
	memset(n2,0,sizeof(n2));
	int cnt1=0,cnt2=0;
	int t=n;
	while(t)
	{
		n1[++cnt1]=t%k;
		t/=k;
	}
	t=m;
	while(t)
	{
		n2[++cnt2]=t%k;
		t/=k;
	}
	memset(dp,-1,sizeof(dp));
	return dfs(cnt1,1,1);
}
signed main()
{
	int T;
	read(T);
	read(k);
	while(T--)
	{
		read(n);
		read(m);
		m=min(m,n);
		
		int c=solve();
		int ans=0;
		int p1=((m+1)%mod*(m+2)%mod)%mod;
		p1=p1*inv2%mod;
		int p2=(n-m+mod)%mod;
		p2=p2*((m+1)%mod)%mod;
		ans=(p1+p2)%mod;
		ans=(ans-c+mod)%mod;
		write(ans);
		putchar('\n');
	}
	return 0;
}

```
