# 约定

- $N$ 表示 NTT 的长度。
- 大写字母序列为 NTT 后的点值表示。
- $\omega_N$ 表示 $N$ 次单位根。

# 前置知识

## 基础板子

- [P1226 【模板】快速幂](https://www.luogu.com.cn/problem/P1226)；
- 费马小定理求逆元；
- 费马小定理；
- [P3803 【模板】多项式乘法（FFT）](https://www.luogu.com.cn/problem/P3803)。

## NTT 的循环卷积特性

我们在做 NTT 时，经常在多项式乘法（两个 $2^{n}-1$ 次）时**先将其扩充至 $2^{n+1}-1$ 次，再进行 NTT 卷积**。

要是我不呢？

我们卷出来的结果为
$$F_k=\sum_{i=0}^{2^n-1}f_i\omega_{2^n}^{ik}$$
$$G_k=\sum_{i=0}^{2^n-1}g_i\omega_{2^n}^{ik}$$
$$H_k=\sum_{t=0}^{2^{n+1}-1}(\sum_{i+j=t}f_ig_j)\omega_{2^n}^{tk}$$
而 $\omega_{2^n}^u=\omega_{2^n}^{u\bmod 2^n}$，即原式等价于

$$\begin{aligned}H_k&=\sum_{t=0}^{2^{n+1}-1}(\sum_{i+j=t}f_ig_j)\omega_{2^n}^{tk\bmod 2^n}\\&=\sum_{t=0}^{2^{n}-1}(\sum_{i+j\equiv t\pmod {2^n}}f_ig_j)\omega_{2^n}^{tk}\end{aligned}$$

经过 IDFT 之后其变为

$$h'_k=\sum_{i+j\equiv k\pmod {2^n}}f_ig_j$$

而正常卷积应得

$$h_k=\sum_{i+j= k}f_ig_j$$
也就是说

$${\boxed{h'_k=\sum_{\color{ff0000}u\equiv k\pmod{2^n}}h_k}}$$

用自然语言描述，就是说 NTT 卷积的结果会将正确的多项式乘法的系数按照模 $2^n$ 剩余系分配系数。

## 卷积形式的计算

定义（在后文中，非特殊说明下标均为非负整数）
$$h_k=\sum_{i+j=k}f_ig_j$$
若 $f,g$ 均已知，如何求解 $h$ 序列呢？

我们对序列 $f,g$ 分别构造生成函数 $F(x)=\sum_{i=0}^{n-1}f_ix^i$ 和 $G(x)=\sum_{i=0}^{n-1}g_ix^i$。

那么
$$\begin{aligned}f(x)\cdot g(x)&=\sum_{i=0}^{n-1}f_ix^i\sum_{i=0}^{n-1}g_ix^i\\&=\sum_{k=0}^{2n-1}(\sum_{i+j=k}f_ig_j)x^k\end{aligned}$$

这正是序列 $h$ 的生成函数！

由此，我们只需要让 $f,g$ 作为系数 NTT 即可在 $O(n\log n)$ 的时间复杂度内计算出 $h$ 序列，而 $h$ 序列被称作 $f,g$ 序列的卷积。
## 乘法与加法的转换

$$ab=\binom{a+b}{2}-\binom{a}{2}-\binom{m}{2}$$

证明？~~显然，故略~~由展开或组合意义即得。

# 题意

[题面传送门](https://www.luogu.com.cn/problem/P6800)。


给定一个 $n$ 项多项式 $P(x)$ 以及正整数 $c, m$，请计算 $P(c^0),P(c^1),\dots,P(c^{m-1})$。答案对 $998244353$ 取模。$1\le n,m\le 10^6$。

即对于多项式 $\sum_{i=0}^{n-1}a_ix^i$ 在 $c^0,c^1,\dots,c^{m-1}$ 处的多点求值。

# 解

注意到

$$\begin{aligned}P(c^k)&=\sum_{i=0}^{n-1}a_ic^{ki}\\&=\sum_{i=0}^{n-1}a_ic^{\binom{i+k}{2}-\binom{i}{2}-\binom{k}{2}}\\&=c^{-\binom{k}{2}}\sum_{i=0}^{n-1}a_ic_i^{-\binom{i}{2}}\cdot c^{\binom{i+k}{2}}\end{aligned}$$

我们使 $b_k\gets\sum_{i=0}^{n-1}
a_ic^{-\binom{i}{2}}c^{\binom{i+k}{2}}$
，则有 $P(c^k)=c^{-\binom{k}{2}}b_k$。

此时，观察 $b_k$ 的表达式，可以发现其每一项都为 $a_ic^{-\binom{i}{2}}$ 和 $c^{\binom{i+k}{2}}$ 的乘积，而 $i+k-i=k$，为了凑卷积，我们将整个 $a_ic^{-\binom{i}{2}}$ 序列倒转，令
$$t_i\gets \begin{cases}a_{n-i-1}c^{-\binom{n-i-1}{2}},i<n\\0,i\ge n\end{cases}\\d_i\gets c^{\binom{i}{2}}$$

此时有 
$$\begin{aligned}b_k&=\sum_{i=0}^{n-1}t_{n-i-1}d_{i+k}\\&=\sum_{i+j=n+k-1,i\in[0,n)}t_id_j\\&=\sum_{i+j=n+k-1}t_id_j\end{aligned}$$

也就是说，我们将 $t$ 序列和 $d$ 序列卷积之后取其中 $[n-1,n+m-1)$ 的部分即可得到 $b$ 序列。

显然，$t$ 序列下标范围为 $[0,n)$，$d$ 序列下标范围为 $[0,n+m-1)$。

那么让我们自信地写上去吧！

```cpp
#include <cstdio>

using namespace std;
const int maxn=5e6+10;
typedef long long ll;
constexpr ll mod=998244353ll;
constexpr ll g=3ll;
ll ksm(ll a,ll b,ll m)
{
	ll r=1ll%m;
	while(b)
	{
		if(b&1)r=r*a%m;
		a=a*a%m;
		b>>=1; 
	}
	return r;
}
int n,m;
ll c;
ll b[maxn];
ll t[maxn];
ll d[maxn];
ll a[maxn];
ll temp[4][maxn];
bool bs[40];
int bf[maxn];
void NTT(ll f[],ll g[],int N,int lN,ll ogw)
{
	for(int i=0;i<N;++i)g[i]=f[bf[i]];
	temp[0][0]=1;
	for(int i=1;i<N;++i) temp[0][i]=temp[0][i-1]*ogw%mod;
	for(int k=0;k<lN;++k)
	{
		for(int j=0;j<N;j+=1<<(k+1))
		{
			for(int i=0;i<(1<<k);++i)
			{
				g[i+j]=(g[i+j]+temp[0][N/(1<<(k+1))*i]*g[i+j+(1<<k)])%mod;
				g[i+j+(1<<k)]=(g[i+j]-2*temp[0][N/(1<<(k+1))*i]*g[i+j+(1<<k)]%mod+mod)%mod;
			}
		}
	}
}
void TIMES(ll F[],ll G[],ll H[],int N,int lN)
{
	for(int i=N;i<(N<<1);++i)
	{
		F[i]=G[i]=0ll;
	}
	NTT(F,temp[1],N<<1,lN+1,ksm(g,(mod-1)/N/2,mod));
	NTT(G,temp[2],N<<1,lN+1,ksm(g,(mod-1)/N/2,mod));
	for(int i=0;i<(N<<1);++i)
	{
		temp[1][i]=temp[1][i]*temp[2][i]%mod;
	}
	NTT(temp[1],H,N<<1,lN+1,ksm(ksm(g,(mod-1)/N/2,mod),mod-2,mod));
	ll invN=ksm(N<<1,mod-2,mod);
	for(int i=0;i<(N<<1);++i)
	{
		H[i]=H[i]*invN%mod;
	}
}
inline ll binom(ll n)
{
	return n*(n-1)/2%(mod-1);
}
int main()
{
	scanf("%d%lld%d",&n,&c,&m);
	for(int i=0;i<n;++i)
	{
		scanf("%lld",&a[i]);
	}
	int N=1,lN=0;
	while(N<=n+m-2)
	{
		N<<=1;
		++lN;
	}
	bf[0]=0;
	for(int i=0;i<=lN;++i)bs[i]=0;
	int hu=0;
	for(int i=1;i<N*2;++i)
	{
		int j=lN;
		while(bs[j])
		{
			bs[j]=0;
			hu-=1<<j;
			--j;
		}
		hu+=1<<j;
		bs[j]=1;
		bf[i]=hu;
	}
//	for(int i=0;i<N;++i)
//	{
//		printf("%d ",bf[i]);
//	}
//	printf("\n");
	for(int i=0;i<n;++i)
	{
		t[i]=a[n-i-1]*ksm(c,mod-1-binom(n-i-1),mod)%mod;
		d[i]=ksm(c,binom(i),mod);
	}
	for(int i=n;i<N;++i)
	{
		d[i]=ksm(c,binom(i),mod);
		t[i]=0ll;
	}
	TIMES(d,t,b,N,lN);
	for(int i=n-1;i<n+m-1;++i)
	{
		printf("%lld ",b[i]*ksm(c,mod-1-binom(i-n+1),mod)%mod);
	}
	printf("\n");
	return 0;
}

```
然后……[T 了？！](https://www.luogu.com.cn/record/286086703)

我们发现，正常多项式乘法的卷积其 $N$ 最大可取到 $2^{22}=4194304$ 这么大，$O(n\log n)$ 的 NTT 通过困难。

……无解了吗……

等等！
> 也就是说，我们将 $t$ 序列和 $d$ 序列卷积之后取其中 $[n-1,n+m-1)$ 的部分即可得到 $b$ 序列。

> 显然，$t$ 序列下标范围为 $[0,n)$，$d$ 序列下标范围为 $[0,n+m-1)$。

那么，如果我们缩减 $N$ 到仅仅能够容纳 $n+m-1$ 呢（即系数下标取值范围为 $[0,n+m-1)$）？

此时，根据循环卷积，只有 $x^{n+m-1}$ 至 $x^{n+n+m-3}$ 项系数可能会被分配到低次项系数（“可能”是因为可能 $N>n+m-1$），最多影响到 $x^{0}$ 至 $x^{n-2}$ 项，**不会对 $[n-1,n+m-1)$ 的部分造成影响！！！！！**

因此，我们可以缩减 $N$ 到仅仅能够容纳 $n+m-1$，这样 $N$ 最大为 $2^{21}=2097152$，可以通过本题。总时间复杂度依然为一遍 NTT 的 $O(n\log n)$。

# 参考代码

```cpp
#include <cstdio>

using namespace std;
const int maxn=5e6+10;
typedef long long ll;
constexpr ll mod=998244353ll;
constexpr ll g=3ll;
ll ksm(ll a,ll b,ll m)
{
	ll r=1ll%m;
	while(b)
	{
		if(b&1)r=r*a%m;
		a=a*a%m;
		b>>=1; 
	}
	return r;
}
int n,m;
ll c;
ll b[maxn];
ll t[maxn];
ll d[maxn];
ll a[maxn];
ll temp[4][maxn];
bool bs[40];
int bf[maxn];
void NTT(ll f[],ll g[],int N,int lN,ll ogw)
{
	for(int i=0;i<N;++i)g[i]=f[bf[i]];
	temp[0][0]=1;
	for(int i=1;i<N;++i) temp[0][i]=temp[0][i-1]*ogw%mod;
	for(int k=0;k<lN;++k)
	{
		for(int j=0;j<N;j+=1<<(k+1))
		{
			for(int i=0;i<(1<<k);++i)
			{
				g[i+j]=(g[i+j]+temp[0][N/(1<<(k+1))*i]*g[i+j+(1<<k)])%mod;
				g[i+j+(1<<k)]=(g[i+j]-2*temp[0][N/(1<<(k+1))*i]*g[i+j+(1<<k)]%mod+mod)%mod;
			}
		}
	}
}
void TIMES(ll F[],ll G[],ll H[],int N,int lN)
{
	NTT(F,temp[1],N,lN,ksm(g,(mod-1)/N,mod));
	NTT(G,temp[2],N,lN,ksm(g,(mod-1)/N,mod));
	for(int i=0;i<(N);++i)
	{
		temp[1][i]=temp[1][i]*temp[2][i]%mod;
	}
	NTT(temp[1],H,N,lN,ksm(ksm(g,(mod-1)/N,mod),mod-2,mod));
	ll invN=ksm(N,mod-2,mod);
	for(int i=0;i<(N);++i)
	{
		H[i]=H[i]*invN%mod;
	}
}
inline ll binom(ll n)
{
	return n*(n-1)/2%(mod-1);//位于指数上，费马小定理表明模数改变。
}
int main()
{
	scanf("%d%lld%d",&n,&c,&m);
	for(int i=0;i<n;++i)
	{
		scanf("%lld",&a[i]);
	}
	int N=1,lN=0;
	while(N<=n+m-2)
	{
		N<<=1;
		++lN;
	}
	bf[0]=0;
	for(int i=0;i<lN;++i)bs[i]=0;
	int hu=0;
	for(int i=1;i<N;++i)
	{
		int j=lN-1;
		while(bs[j])
		{
			bs[j]=0;
			hu-=1<<j;
			--j;
		}
		hu+=1<<j;
		bs[j]=1;
		bf[i]=hu;
	}
	for(int i=0;i<n;++i)
	{
		t[i]=a[n-i-1]*ksm(c,mod-1-binom(n-i-1),mod)%mod;
		d[i]=ksm(c,binom(i),mod);
	}
	for(int i=n;i<n+m-1;++i)
	{
		d[i]=ksm(c,binom(i),mod);
		t[i]=0ll;
	}
	TIMES(d,t,b,N,lN);
	for(int i=n-1;i<n+m-1;++i)
	{
		printf("%lld ",b[i]*ksm(c,mod-1-binom(i-n+1),mod)%mod);
	}
	printf("\n");
	return 0;
}

```
[AC record](https://www.luogu.com.cn/record/286113817)。

# 后记

## 参考资料

- [s\_r\_f 的题解](https://www.luogu.com.cn/article/84b8u7ox)；
- [0xyz 的题解](https://www.luogu.com.cn/article/quto6lrf)。

## SPECAIL THANKS

- 我的肝；
- 迪坡・西可教授（本文其并未参与，但是我许多多项式板子是找这位学的，故在此感谢）；
- ¿?shimon（写出了《虚無さん》，让我在写本文时听了这首豪庭的歌，加快了写作效率）；
- [Luogu\_OIer](https://www.luogu.com.cn/user/1853386)（其在[这份工单](https://www.luogu.com.cn/ticket/LGTG939794)里给予了我[题解格式化工具](https://tj.imken.dev/#/)，我用之找到了题解格式的一些错误）。
