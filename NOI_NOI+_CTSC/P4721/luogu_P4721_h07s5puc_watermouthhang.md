# 前言

本题解面向对象：没有那么熟悉 CDQ 分治的人（但得会）。

老样子，拿笔验算，不算不解本文无责。

（省略宇宙安全声明 $33550313$ 字）。

# 约定

- $[P]=\begin{cases}1,P=T\\0,P=F\end{cases}$，其中，$P$ 为一个命题。
- $h$ 序列：表示贡献（详见后文）。

# 前置知识

后两部分选自[【模板】Chirp Z-Transform 题解](https://www.luogu.com.cn/article/o69xk0ya)，已征得其作者 [@watermouthhang](https://www.luogu.com.cn/user/995945) 同意（证据？看一下本文作者名）。

## 板子

- [P3803 【模板】多项式乘法（FFT）](https://www.luogu.com.cn/problem/P3803)；
- [CDQ 分治](https://oi-wiki.org/misc/cdq-divide/)，
- - [P3810 【模板】三维偏序](https://www.luogu.com.cn/problem/P3810)。

## NTT 的循环卷积特性

我们在做 NTT 时，经常在多项式乘法（两个 $2^{n}-1$ 次）时**先将其扩充至 $2^{n+1}-1$ 次，再进行 NTT 卷积**。

要是我不呢？

我们卷出来的结果为

$$
F_k=\sum_{i=0}^{2^n-1}f_i\omega_{2^n}^{ik}
$$

$$
G_k=\sum_{i=0}^{2^n-1}g_i\omega_{2^n}^{ik}
$$

$$
H_k=\sum_{t=0}^{2^{n+1}-1}(\sum_{i+j=t}f_ig_j)\omega_{2^n}^{tk}
$$

而 $\omega_{2^n}^u=\omega_{2^n}^{u\bmod 2^n}$，即原式等价于

$$
\begin{aligned}H_k&=\sum_{t=0}^{2^{n+1}-1}(\sum_{i+j=t}f_ig_j)\omega_{2^n}^{tk\bmod 2^n}\\&=\sum_{t=0}^{2^{n}-1}(\sum_{i+j\equiv t\pmod {2^n}}f_ig_j)\omega_{2^n}^{tk}\end{aligned}
$$

经过 IDFT 之后其变为

$$
h'_k=\sum_{i+j\equiv k\pmod {2^n}}f_ig_j
$$

而正常卷积应得

$$
h_k=\sum_{i+j= k}f_ig_j
$$

也就是说

$$
{\boxed{h'_k=\sum_{\color{ff0000}u\equiv k\pmod{2^n}}h_k}}
$$

用自然语言描述，就是说 NTT 卷积的结果会将正确的多项式乘法的系数按照模 $2^n$ 剩余系分配系数。

## 卷积形式的计算

定义（在后文中，非特殊说明下标均为非负整数）
$$
h_k=\sum_{i+j=k}f_ig_j
$$
若 $f,g$ 均已知，如何求解 $h$ 序列呢？

我们对序列 $f,g$ 分别构造生成函数 $F(x)=\sum_{i=0}^{n-1}f_ix^i$ 和 $G(x)=\sum_{i=0}^{n-1}g_ix^i$。

那么
$$
\begin{aligned}f(x)\cdot g(x)&=\sum_{i=0}^{n-1}f_ix^i\sum_{i=0}^{n-1}g_ix^i\\&=\sum_{k=0}^{2n-1}(\sum_{i+j=k}f_ig_j)x^k\end{aligned}
$$

这正是序列 $h$ 的生成函数！

由此，我们只需要让 $f,g$ 作为系数 NTT 即可在 $O(n\log n)$ 的时间复杂度内计算出 $h$ 序列，而 $h$ 序列被称作 $f,g$ 序列的卷积。

# 题意

[题目传送门。](https://www.luogu.com.cn/problem/P4721)

给定序列 $g_{1\dots n - 1}$，求序列 $f_{0\dots n - 1}$。

其中 $f_i=\sum_{j=1}^if_{i-j}g_j$，边界为 $f_0=1$。

答案对 $998244353$ 取模，$2\leq n\leq 10^5$。

# 解

我们先将所有序列补足至 $2$ 的整次幂（即下标范围为 $[0,2^u)$），再使用 CDQ 分治。

但是与一般的 CDQ 分治对分治树使用后序遍历（先算左边的答案、右边的答案，再算两边之间的贡献）不同，本题**必须使用中序遍历（先算左边的答案、再算两边之间的贡献，最后算右边的答案）**。为何呢？

因为在计算右边的答案时，必须要知道右边的第一项的答案，但是如果不算左边对右边的贡献，则我们连第一项都未知，更别说其余项了。

如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/yzzbk7mj.png)

我们要计算 $f_{l,l+1,\dots,r-1},r-l=2^c$，先将其分治为 $[l,mid)$ 和 $[mid,r)$，其中 $mid\gets l+2^{k-1}$。

假设我们已经算出了左边的 $f$ 序列 $f_{l,l+1,\dots,mid-1}$，现在要求左边对右边的贡献，对于 $f_t,t\in[mid,r)$ 即为 $h_k=\sum_{i=1}^k[l\le k-i<mid]f_{k-i}g_i$ 也就是 $h_k=\sum_{i=k-mid+1}^{k-l}f_{k-i}g_i$，即

$$
h_k=\sum_{i+j=k\bigwedge l\le i<mid}f_ig_j
$$

如果我们可以除去 $l\le i<mid$ 的限制，那就可以直接卷积。

如何除去呢？改变下标，设 $r=i-l$：

$$
h_k=\sum_{r+l+j=k\bigwedge l\le r+l<mid}f_{r+l}g_j
$$

$$
h_k=\sum_{r+j=k-l\bigwedge 0\le r<2^{c-1}}f_{r+l}g_j
$$

由于 $k-l<2^{c-1}$，故上式等价于

$$
h_k=\sum_{r+j=k-l}f_{r+l}g_j
$$

令 $f'_i=f_{i+l}$，则 $h_k=\sum_{r+j=k-l}f'_rg_j$，构成了一个卷积形式（$h_k$ 为 $f,g$ 卷积再平移 $l$ 格）。

由此，$h$ 序列计算完毕。

现在，我们如何计算右半部分？由于我们使用中序遍历，在计算右半部分时 $f_{mid}$ 已知，以此为已知条件进行分治。

右半部分的答案由两种贡献相相加得到，其一为上文提到的左边对右边的贡献，求法同上文；其二为右边互相的贡献，递归下去即可。

# 时间复杂度

$$
T(n)=2T(n)+O(n\log n)
$$

由[主定理](https://oi-wiki.org/basic/complexity/#%E4%B8%BB%E5%AE%9A%E7%90%86-master-theorem)可得，时间复杂度为 $O(n\log^2 n)$。

# 参考代码

```cpp
#include <cstdio>

using namespace std;
const int maxn=3e5+10;
typedef long long ll;
constexpr ll mod=998244353ll;
constexpr ll g=3ll;
ll ksm(ll a,ll b,ll m)
{
	ll r=1ll%m;
	while(b)
	{
		if(b&1) r=r*a%m;
		a=a*a%m;
		b>>=1;
	}
	return r;
}
int n;
ll a[maxn],b[maxn];
ll temp[7][maxn];
bool bz[40];
void NTT(ll F[],ll G[],int N,int lN,ll ogw)
{
	G[0]=F[0];
	for(int i=0;i<lN;++i)bz[i]=0;
	int u=0;
	for(int i=1;i<N;++i)
	{
		int j=lN-1;
		while(bz[j])
		{
			bz[j]=0;
			u-=1<<j;
			--j;
		}
		bz[j]=1;
		u+=1<<j;
		G[u]=F[i];
	}
	temp[0][0]=1;
	for(int i=1;i<N;++i)
	{
		temp[0][i]=temp[0][i-1]*ogw%mod;
	}
	for(int k=0;k<lN;++k)
	{
		for(int j=0;j<N;j+=1<<(k+1))
		{
			for(int i=0;i<(1<<k);++i)
			{
				G[i+j]=(G[i+j]+temp[0][N/(1<<(k+1))*i]*G[i+j+(1<<k)])%mod;
				G[i+j+(1<<k)]=(G[i+j]-2*temp[0][N/(1<<(k+1))*i]*G[i+j+(1<<k)]%mod+mod)%mod;
			}
		}
	}
}
void TIMES(ll F[],ll G[],ll H[],int N,int lN)
{
	NTT(F,temp[1],N*2,lN+1,ksm(g,(mod-1)/N/2,mod));
	NTT(G,temp[2],N*2,lN+1,ksm(g,(mod-1)/N/2,mod));
	for(int i=0;i<N*2;++i)
	{
		temp[3][i]=temp[1][i]*temp[2][i]%mod;
	}
	NTT(temp[3],H,N*2,lN+1,ksm(ksm(g,(mod-1)/N/2,mod),mod-2,mod));
	ll invN=ksm(N*2,mod-2,mod);
	for(int i=0;i<N*2;++i)
	{
		H[i]=H[i]*invN%mod; 
	}
}
void PRINT(ll F[],int N,int lN)
{
	for(int i=0;i<N;++i)
	{
		printf("%lld ",F[i]);
	}
	printf("\n");
}
void COMPUTE(ll F[],ll G[],int N,int lN)
{
	if(N==1)
	{
		return ;
	}
	COMPUTE(F,G,N>>1,lN-1);
	for(int i=N>>1;i<N;++i)
	{
		temp[5][i]=G[i];
		G[i]=0;
	}
	for(int i=N;i<(N<<1);++i)
	{
		temp[6][i]=F[i];
		temp[5][i]=G[i];
		F[i]=G[i]=0;
	}
	TIMES(G,F,temp[4],N,lN);
	for(int i=N>>1;i<N;++i)
	{
		G[i]=(temp[5][i]+temp[4][i])%mod;
	}
	for(int i=N;i<(N<<1);++i)
	{
		F[i]=temp[6][i];
		G[i]=temp[5][i];
	}
	COMPUTE(F,G+(N>>1),N>>1,lN-1);
}
int main()
{
	scanf("%d",&n);
	for(int i=1;i<n;++i)
	{
		scanf("%lld",&a[i]);
	}
	int N=1,lN=0;
	while(N<n)
	{
		N<<=1;
		++lN;
	}
	b[0]=1;
	COMPUTE(a,b,N,lN);
	PRINT(b,n,lN);
	return 0;
}
```

# 后记

## 参考资料

- [Memory\_of\_winter的题解](https://www.luogu.com.cn/article/8is9i8pj)。

## SPECAIL THANKS

- 我的肝；
- 迪坡・西可教授（deepseek）（本文撰写其并未参与，但是我找之帮忙寻找本题代码错误点（修改由本人完成）。本人保证本人贡献大于其贡献）；
- litmus（写出了《学习时间到》，让我在写本文时听了这首豪庭的歌，加快了写作效率）；
- [Luogu\_OIer](https://www.luogu.com.cn/user/1853386)（其在[这份工单](https://www.luogu.com.cn/ticket/LGTG939794)里给予了我[题解格式化工具](https://tj.imken.dev/#/)，我用之找到了题解格式的一些错误）。
