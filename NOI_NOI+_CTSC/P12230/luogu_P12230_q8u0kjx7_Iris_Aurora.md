> 给定**集合幂级数** $F(x)$，保证 $[x^{\varnothing}]F(x)=0$。定义 $x$ 的乘法为子集卷积，
>
> 求 $\forall S\subseteq\{1,2,\cdots,n\}$，$[x^S]e^{F(x)}$ 的值，对 $998244353$ 取模。
>
> $1\le n\le 20$。

设 $F(x)=\sum_{S\sube [n]}a_S x^S$。
$$
e^{F(x)}=\sum_{k\ge 0}\frac{F^k(x)}{k!}
$$
考虑 $[x^S]F^k$，即选择 $k$ 个**两两不交**的集合 $S_1\sim S_k$，满足 $S_1\cup S_2\cdots \cup S_k=S$，对答案的贡献是 $a_{S_1}a_{S_2}\cdots a_{S_k}$。

这里的 $S_1\sim S_k$ 是有顺序的，除以 $k!$ 相当于忘记排列顺序，所以 $[x^S]e^{F}=\sum_{\pi\in \Pi(S)}\prod_{T\in \pi}a_T$。

其中 $\Pi(S)$ 表示 $S$ 的所有集合划分，枚举 $S$ 包含某个值 $x$ 的子集 $T$ 转移复杂度是 $\mathcal{O}(3^n)$ 的，考虑优化。

令 $A_i(S)=\begin{cases}a_S,|S|=i\\0,|S|\not=i\end{cases}$，和子集卷积类似，对每一层 $A_i$ 做 FMT，$\hat{A_i}(S)=\sum_{T\sube S,|T|=i}a_T$。

此时固定集合 $S$，我们已经得到 $S$ 中大小为 $i\in [0,|S|]$ 的所有子集的权值和，此时如果我们选择若干子集 $T_1\sim T_k$，他们的并集 $\sube S$，我们希望使其恰好 $=S$，以及要求他们两两不交，引入刻画大小的变量 $z$。

令 $P_S(z)=\sum_{i=0}^n\hat{A_i}(S)z^i=\sum_{T\sube S}a_T z^{|T|}$，$Q_S(z)=e^{P_S(z)}=\sum_{k\ge 0}\frac{P_S(z)^k}{k!}$。

令 $p_i=\hat{A_i}(S),q_i$ 为选择 $S$ 的若干子集 $T_1\sim T_{k}$（可以相交，可以重复出现，无顺序，并集为 $S$ 的子集），大小总和为 $i$ 的方案权值，形式化地：
$$
q_i=\sum_{k\ge 0}\frac{1}{k!}\sum_{T_1,\cdots T_k\sube S\land |T_1|+\cdots +|T_k|=i}\prod_{j=1}^k a_{T_j}
$$
于是有 $P(z)=\sum_{i\ge 0}p_iz^i,Q(z)=e^{P(z)}=\sum_{i\ge 0}q_iz^i$。

卷积，因为 $Q=e^P$，所以 $Q'(z)=P'(z)Q(z)$，则 $\sum_{i\ge 1}iq_iz^{i-1}=\Big(\sum_{j\ge 1}jp_jz^{j-1}\Big)\Big(\sum_{r\ge 0}q_rz^r\Big)$。

于是有 $[z^{i-1}]Q'(z)= iq_i=\sum_{j=1}^ijp_jq_{i-j}$，可以 $\mathcal{O}(n^2)$ 递推 $q_i$。

最后对于当前求的 $S$，令 $Ans_i(S)=q_i$。

最后再把每一层 $Ans_i$ IFMT 还原变成并集恰好为 $S$，$|T_1|+|T_2|\cdots +|T_k|=i$ 的方案数，因为我们要求 $T_i$ 两两不交，而 $|S|=|T_1\cup T_2\cdots \cup T_k|\le |T_1|+|T_2|+\cdots+|T_k|$，取等当且仅当 $T_i$ 两两不交，最后输出 $Ans_{|S|}(S)$ 即可。

时间复杂度 $\mathcal{O}(n^22^n)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<int,int>
using namespace std;
const int MAXN = 20 + 5;
const int MR = (1<<20) + 10;
const int mod = 998244353;

int n,U;
int inv[MAXN];
int f[MAXN][MR],g[MAXN][MR];

int main(){
	scanf("%d",&n),U=(1<<n)-1;
	inv[0]=inv[1]=1;
	FL(i,2,n) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	FL(S,0,U) scanf("%d",&f[__builtin_popcount(S)][S]); 
	FL(i,0,n)
		FL(j,0,n-1)
			FL(S,0,U)
				if((S>>j)&1)
					f[i][S]=(f[i][S]+f[i][S^(1<<j)])%mod;
	FL(S,0,U){
		g[0][S]=1;
		FL(i,1,n){
			FL(j,1,i)
				g[i][S]=(g[i][S]+1ll*j*f[j][S]%mod*g[i-j][S]%mod)%mod;
			g[i][S]=1ll*g[i][S]*inv[i]%mod;
		}
	}
	FL(i,0,n)
		FL(j,0,n-1)
			FL(S,0,U)
				if((S>>j)&1)
					g[i][S]=(g[i][S]-g[i][S^(1<<j)]+mod)%mod;
	FL(S,0,U) printf("%d ",g[__builtin_popcount(S)][S]);
} 
```
