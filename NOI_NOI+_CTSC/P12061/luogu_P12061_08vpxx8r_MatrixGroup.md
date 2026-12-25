## 题意简述

共有 $L+K$ 把钥匙，其中有 $L$ 把钥匙，每把对应一个锁，可以打开它；剩下 $K$ 把钥匙哪个锁都打开不了。有 $N$ 个人，$1\sim N$ 轮流循环尝试开锁，在所有最大化当前这次成功概率的情况中（当然，不能开成功开过的锁）等概率选择一个方案开，问开完所有 $L$ 个锁时每个人成功开锁次数的期望。对 $10^9+7$ 取模。

(THUPC ver.) $N\le 50, L\le 5\,000,K\le 50$。

(Codeforces ver.) 多测，$N\le 100, \sum L\le 5\,000,K\le 25$。

## 题解

先考虑刻画策略。第一个人当然是随便选。如果第一个人猜对了那问题就转化成了 $L$ 减掉 $1$ 的问题，否则第二个人当然应该要么选第一个人选了的钥匙，要么选第一个人选了的锁——因为它们各自排除了一个选项，当然比没有排除的好。当然这是直觉，我们来计算一下。设 $p_1,p_2,\cdots,p_L$ 为对应钥匙的编号。假如第一个人通过用 $b$ 开 $a$ 确定了 $p_a\neq b$，设 $c\neq a,d\neq b$。那么计算：

- $p_a\neq b,p_c\neq d$ 的概率是 $\dfrac{(L+K-1)(L+K-1)-(L+K-2)}{(L+K)(L+K-1)}$
- $p_a\neq b,p_c\neq b$ 的概率是 $\dfrac{(L+K-1)(L+K-2)}{(L+K)(L+K-1)}=\dfrac{L+K-2}{L+K}$
- $p_a\neq b,p_a\neq d$ 的概率是 $\dfrac{L+K-2}{L+K}$

注意以上算的都不是条件概率，反正条件概率就是除以 $p_a\neq b$ 的概率，大小关系还是不变的。总之第一个概率更高，后两者是一样的。而因为要让猜对的概率更高，猜错的概率就要更低。因此第二个人的策略就是后两者中随机，也就是在 $L+K-1$ 个 $d$ 和 $L-1$ 个 $c$ 里随便选。

接下来无论是直觉上说还是通过类似的论证可以说明，如果第二个人顺着第一个人选了相同的 $a$，那么接下来会一直选择猜相同的 $a$，直到猜对。如果第二个人顺着第一个人选了相同的 $b$，那么接下来会一直选择猜相同的 $b$，直到猜对或者发现没有这个 $b$。接下来就可以规约到一个更小的问题。当然不妨把第一次就猜对也拆成这样的两种，方便计算。

这样的子结构启发使用 dp 求解。设 $dp_{\ell,k,c}$ 表示 $L=\ell,K=k$ 时第 $j$ 个人的答案，那么因为不断猜一个数，第 $i$ 个人猜对的概率都是相同的 $\dfrac{1}{\ell+k}$，因此转移就是要么是边界的没有 $b$，要么要查询模意义下的区间和。前缀和优化转移，时间复杂度 $O(NLK)$。

## 代码

```cpp
#include <bits/stdc++.h>
typedef long long ll;
using namespace std;
const ll mod2=1000000007;
int t,n,l,k;
ll dp[5005][52][102];
ll s[5005][52][102];
ll f(int L,int K,int N){return (N/n*s[L][K][n]+s[L][K][N%n])%mod2;}
ll f(int L,int K,int a,int b){return (f(L,K,b+100000*n)-f(L,K,a+100000*n-1)+mod2)%mod2;}
ll qkpw(ll a,ll b){ll r=1;while(b){if(b&1)r=r*a%mod2;a=a*a%mod2;b>>=1;}return r;}
ll inv(ll x){return qkpw((x%mod2+mod2)%mod2,mod2-2);}
int main()
{
	cin>>n>>l>>k;
	for(int L=1;L<=l;++L) for(int K=0;K<=k;++K)
	{
		ll p1=inv(2*L+K-2)*(L+K-1)%mod2,p2=(mod2+1-p1)%mod2,q=inv(L+K);p1=p1*q%mod2;p2=p2*q%mod2;
		for(int i=1;i<=n;++i)
		{
			ll cur=((L+K-i+n)/n*p1+(L-i+n)/n*p2);if(K)cur+=K*p2%mod2*dp[L][K-1][((i-L-1+L*n)%n+1)];
			cur+=f(L-1,K,i-L-K,i-1)*p1+f(L-1,K,i-L,i-1)*p2;
			s[L][K][i]=(s[L][K][i-1]+(dp[L][K][i]=cur%mod2))%mod2; 
		}
	}
	for(int i=1;i<=n;++i) cout<<dp[l][k][i]<<" \n"[i==n];
    return 0;
}
```
