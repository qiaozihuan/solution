> 对于 $1\sim n$ 的排列，以下标 $1\sim n$ 为节点，建出**大根笛卡尔树**，并断开每个点和其右儿子的连边，记最后形成的森林为 $T(p)$。
>
> 给定 $n,x,y$，问在 $n!$ 种 $1\sim n$ 的排列中，有多少种 $p$ 使得下标 $x$ 和下标 $y$ 在 $T(p)$ 中属于同一棵树，数量对质数 $P$ 取模。
>
> $1\le T\le 10^6,1\le x,y\le n\le 5\times 10^6,10^8\le P\le 10^9+7,P$ 是质数。

显然删除后，每个连通块都是一条只沿着左儿子方向延伸的链。

定义 $r_i=\max\{j<i|p_j>p_i\}$，即 $r_i$ 是左侧离位置 $i$ 最近的权值 $>p_i$ 的位置。

发现 $x,y$ 在同一个连通块等价于 $r_x=r_y$。

> 这个考虑笛卡尔树的建立过程。
>
> 当我们加入位置 $i$ 时，我们不断弹栈弹出 $p_j<p_i$ 的 $j$，令最后被弹栈的位置为 $las$，最终的栈顶为 $tp$。
>
> 如果 $tp$ 存在那么 $i$ 替代 $las$（如果存在）成为 $tp$ 新的右儿子（这条边会被删除），然后如果 $las$ 存在那么 $las$ 成为 $i$ 的左儿子。
>
> 此时 $r_{las}=r_i=tp$，于是每次我们只会连接 $r$ 相同的两个点，且 $r$ 相同的点一定会被依次连接。

连通关系关于 $x,y$ 对称，所以不妨令 $x\le y$。

若 $x=y$ 那么答案是 $n!$，接下来讨论 $x<y$。

- 若 $r_x=r_y=0$：

  那么 $p_x=max_{1\le j\le x}p_j,p_y=\max_{1\le j\le y}p_j$，即 $p_x,p_y$ 都是**前缀最大值**。

  $[1,y]$ 最大值在 $y$ 的概率为 $\frac{1}{y}$，在此条件下，$[1,x]$ 最大值在 $x$ 的概率依旧为 $\frac{1}{x}$，所以排列数为 $\frac{n!}{xy}$。

- 若 $r_x=r_y=i$，那么 $1\le i<x<y$。

  因为 $r_y=i$，那么 $p_i>p_y$，且 $\forall i<j<y$，都有 $p_j<p_y$。

  所以在区间 $[i,y]$ 中，$p_i$ 是最大值，在区间 $[i+1,y]$ 中，$p_y$ 是最大值。

  同理在区间 $[i,x]$ 中，$p_i$ 是最大值，在区间 $[i+1,x]$ 中，$p_x$ 是最大值。

  固定 $i$ 后满足上述条件的概率为 $\frac{1}{(x-i)(y-i)(y-i+1)}$，所以排列数为 $\frac{n!}{(x-i)(y-i)(y-i+1)}$。

所以答案式子为 $n!\Big(\frac{1}{xy}+\sum_{i=1}^{x-1}\frac{1}{(x-i)(y-i)(y-i+1)}\Big)$，我们希望 $\mathcal{O}(1)$ 求出这个式子，考虑换元。

令 $d=y-x,a=x-i$，于是原求和变成 $\sum_{a=1}^{x-1}\frac{1}{a(a+d)(a+d+1)}$。

尝试将其分解为 $\frac{A}{a}+\frac{B}{a+d}+\frac{C}{a+d+1}$。

带入 $a=0,a+d=0,a+d+1=0$ 解得 $\begin{cases}A=\frac{1}{d(d+1)}\\B=-\frac{1}{d}\\C=\frac{1}{d+1}\end{cases}$。

令 $H_k=\sum_{j=1}^k\frac{1}{j}$，那么求和式变为：
$$
\frac{H_{x-1}}{d(d+1)}-\frac{H_{d+x-1}-H_d}{d}+\frac{H_{d+x}-H_{d+1}}{d+1}
$$
因为 $y=d+x$：
$$
\frac{H_{x-1}}{d(d+1)}-\frac{H_{y-1}-H_d}{d}+\frac{H_{y}-H_{d+1}}{d+1}
$$
于是可以 $\mathcal{O}(1)$ 计算，总时间复杂度 $\mathcal{O}(n+T)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 5e6 + 10;

int n,x,y,mod;
ll ans=0;
int fac[MAXN],invf[MAXN],inv[MAXN],s[MAXN];

int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=1ll*res*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}

int main(){
	int Num;
	scanf("%d%d",&Num,&mod);
	fac[0]=1;
	FL(i,1,MAXN-1) fac[i]=1ll*fac[i-1]*i%mod;
	invf[MAXN-1]=qpow(fac[MAXN-1],mod-2);
	FR(i,MAXN-2,0) invf[i]=1ll*invf[i+1]*(i+1)%mod;
	inv[0]=inv[1]=1;
	FL(i,2,MAXN-1) inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	FL(i,1,MAXN-1) s[i]=(s[i-1]+inv[i])%mod;
	while(Num--){
		scanf("%d%d%d",&n,&x,&y),ans=0;
		if(x>y) swap(x,y);
		if(x==y) ans=fac[n];
		else{
			int d=y-x;
			ans=(ans+1ll*fac[n]*inv[x]%mod*inv[y]%mod)%mod;
			ans=(ans+1ll*fac[n]*
					(1ll*s[x-1]*inv[d]%mod*inv[d+1]%mod
					-1ll*(s[d+x-1]-s[d]+mod)%mod*inv[d]%mod
					+1ll*(s[d+x]-s[d+1]+mod)*inv[d+1]%mod)%mod+mod)%mod;
		}
		printf("%lld\n",ans);
	}
}
```

P.S.: 但是希望我们的故事，有始无终。——2026.7.1
