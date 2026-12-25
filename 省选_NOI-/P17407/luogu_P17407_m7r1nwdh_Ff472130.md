### [【MX-X31-T3】「FAOI-R14」数列计数 2025](https://www.luogu.com.cn/problem/P17407)

#### solution

考虑对于固定的 $m$ 怎么做。

若 $m<n$ 则答案为 $0$，考虑 $m\ge n$ 的情况。

首先需要发现一些性质。

- 所有元素一定不在 $[n+1,2n]$ 内，否则若出现元素 $x\in[n+1,2n]$，则选择 $i=n,j=x-n$，根据题意需要满足 $a_i+a_j$ 在序列 $a$ 内，而 $a_n$ 是序列中最大的元素，那么 $a_i+a_j>a_n$ 一定不在序列 $a$ 内。
- 若 $a_i\in [1,n]$，则必须满足 $a_i=i$，否则考虑第一个 $a_i>i$ 的位置 $p$，由题目中第三条限制有 $p>\left\lfloor \frac{n}{2} \right\rfloor$，选择 $i=p,j=a_p-p$，那么得到 $j\le\left\lfloor \frac{n}{2} \right\rfloor$，则有 $a_i+a_j\le 2n$，若 $a_i+a_j>n$，则不满足上述第一条性质，序列不满足条件，否则继续考虑值为 $a_i+a_j$ 的位置，令这个位置为 $x$，选择 $i=x,j=a_x-x$，递归直到出现 $a_i+a_j>n$ 时结束，因为 $a_i+a_j$ 是递增的，所以一定能找到 $i,j$ 使得 $a_i+a_j>n$。
- 若 $a_i>2n$，则只需要满足递增的限制即可，因为两个下标相加不可能大于 $2n$。

所以我们得到了：

- 这个序列由一段满足 $a_i=i$ 的前缀和一段值域在 $[2n+1,m]$ 的后缀构成。

若 $m\le 2n$ 则答案为 $1$，所以考虑 $m>2n$ 的情况。

令答案为 $f_m$，枚举一下后缀的长度，根据插板法，可以得到：

$$
f_m=\sum_{i=0}^{n} \binom{m-2n}{i}
$$

若 $n\ge m-2n$，那么这个式子的组合意义即为 $m-2n$ 个物品随便选的方案数，答案即为 $2^{m-2n}$。

否则根据杨辉三角的转移，容易得到 $f_m=2f_{m-1}-\binom{m-1-2n}{n}$。

时间复杂度 $O(r)$。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
constexpr int N=4e7+10;
constexpr int inf=1e9+10;

constexpr int mod=998244353;
inline int ad(int x,int y) {return ((x+y>=mod)?(x+y-mod):(x+y));}
inline void add(int &x,int y) {x=ad(x,y);}

inline ll qpow(ll a,int b) {
	ll res=1;
	while (b) {
		if (b&1) res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}

int fac[N],inv[N],pw2[N];
inline void init(int n) {
	fac[0]=1;pw2[0]=1;
	f(i,1,n) {
		fac[i]=1ll*fac[i-1]*i%mod;
		add(pw2[i]=pw2[i-1],pw2[i-1]);
	}
	inv[n]=qpow(fac[n],mod-2);
	F(i,n,1) inv[i-1]=1ll*inv[i]*i%mod;
}

inline ll C(int n,int m) {
	if (n<0||m<0||n<m) return 0;
	return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;
}

ll lst=-1;
inline int solve(int n,int m) {
	int L=m-n*2;
	if (L<0) return 1;
	if (n>=L) return pw2[L];
	if (lst==-1) {
		ll ans=0;
		f(i,0,n) ans+=C(L,i);
		return lst=ans%mod;
	}
	lst=lst*2-C(L-1,n);
	return lst=((lst%mod+mod)%mod);
}

int main() {
	ll n;int L,R;
	scanf("%lld%d%d",&n,&L,&R);init(R);
	if (n>R) return puts("0"),0;
	int ans=0;
	f(i,max((int)n,L),R) ans^=(1ll*i*solve(n,i)%1000000007);
	printf("%d\n",ans);
	return 0;
}
```

:::
