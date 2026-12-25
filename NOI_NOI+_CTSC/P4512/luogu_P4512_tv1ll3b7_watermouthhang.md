# 约定

在本文中，多项式的次数只是形式上的次数，也就是说，最高次项可以为 $0$。这个次数只能保证比多项式次数次数更高的项的系数一定是 $0$。

# 前置知识

- [P3803 【模板】多项式乘法（FFT）](https://www.luogu.com.cn/problem/P3803)；
- [P4238 【模板】多项式乘法逆](https://www.luogu.com.cn/problem/P4238)。

# 题意

[题目传送门](https://www.luogu.com.cn/problem/P4512)。

给定一个 $n$ 次多项式 $F(x)$ 和一个 $m$ 次多项式 $G(x)$，请求出多项式 $Q(x)$, $R(x)$，满足以下条件：

- $Q(x)$ 次数为 $n-m$，$R(x)$ 次数小于 $m$
- $F(x) = Q(x) * G(x) + R(x)$

所有的运算在模 $998244353$ 意义下进行。$1 \le m < n \le 10^5$。

由此可知，$F(x)$ 次数为 $n$，$G(x)$ 次数为 $m$，$Q(x)$ 次数为 $n-m$，$R(x)$ 次数为 $m-1$。

# 解

如果没有余项 $R(x)$，就只需要通过一遍多项式求逆加一遍多项式乘法计算出来 $\dfrac{F(x)}{G(x)}$ 即可。

但是余项是存在的，我们需要考虑如何消去 $R(x)$。注意到 $R(x)$ 次数很低，不利于无法被 $\bmod x^n$ 类型的操作消去，故可以考虑到**翻转系数**，让 $R(x)$ 所占剧的位置次数偏高。

我们设次数为 $n$ 的多项式 $F(x)$ 翻转系数后为 $F^T(x)$，则有 $F^T(x)=F(x^{-1})\cdot x^n$。

:::info[证明]
设

$$
F(x)=\sum_{i=0}^nf_ix^i
$$

根据定义，有

$$
F^T(x)=\sum_{i=0}^nf_{n-i}x^i
$$

则

$$
F(x^{-1})=\sum_{i=0}^nf_ix^{-i}
$$

$$
x^n\cdot F(x^{-1})=\sum_{i=0}^nf_ix^{n-i}
$$

即

$$
x^n\cdot F(x^{-1})=\sum_{i=0}^nf_{n-i}x^{i}
$$

也就是

$$
F^T(x)=F(x^{-1})\cdot x^n
$$

证毕！
:::

由

$$
F(x)=G(x)\cdot Q(x)+R(x)
$$

代入 $x^{-1}$ 得

$$
F(x^{-1})=G(x^{-1})\cdot Q(x^{-1})+R(x^{-1})
$$

两边同时乘以 $x^n$，得

$$
x^nF(x^{-1})=x^mG(x^{-1})\cdot x^{n-m}Q(x^{-1})+x^{m-1}R(x^{-1})\cdot x^{n-m+1}
$$

$$
F^T(x)=G^T(x)\cdot Q^T(x)+R^T(x)\cdot x^{n-m+1}
$$

现在，等号两侧各项均为多项式。此时，让我们转换成对 $x^{n-m+1}$ 取模的同余式！

$$
F^T(x)\equiv G^T(x)\cdot Q^T(x)+R^T(x)\cdot x^{n-m+1}\pmod{x^{n-m+1}}
$$

即

$$
F^T(x)\equiv G^T(x)\cdot Q^T(x)\pmod{x^{n-m+1}}
$$

我们消去了 $R^T(x)$！

现在，我们只需要计算 $Q^T(x)$ 就行了，计算方式同前，通过一遍多项式求逆加一遍多项式乘法计算即可。

计算完 $Q^T(x)$ 之后，将其翻转便是 $Q(x)$。至于 $R(x)$？$R(x)=F(x)-G(x)Q(x)$，带入计算即可。

# 时间复杂度

- 三遍翻转：$O(n)$；
- 一次求逆：$O(n\log n)$；
- 两次乘法：$O(n\log n)$；
- 一次减法：$O(n)$。

综上，时间复杂度为 $O(n\log n)$。

# 参考代码

```cpp
#include <cstdio>

using namespace std;
typedef long long ll;
constexpr ll mod=998244353;
constexpr ll g=3ll;
ll ksm(ll a,ll b,ll m)
{
	ll r=1ll%m;
	while(b)
	{
		if(b&1)
		{
			r=r*a%m;
		}
		a=a*a%m;
		b>>=1;
	}
	return r;
}
const int maxn=3e5+10;
int n,m;
ll a[maxn],b[maxn],c[maxn],d[maxn];
ll temp[6][maxn];
ll ow[maxn];
bool fgh[40];
void NTT(const ll f[],ll h[],ll N,ll lN,ll ogw)
{
	h[0]=f[0];
	memset(fgh,0,sizeof(fgh));
	int gtf=0;
	for(int i=1;i<N;++i)
	{
		int j=lN-1;
		while(fgh[j])
		{
			gtf-=1<<j;
			fgh[j]=0;
			--j;
		}
		gtf+=1<<j;
		fgh[j]=1;
		h[gtf]=f[i];
	}
	ow[0]=1;
	for(int i=1;i<N;++i)
	{
		ow[i]=ow[i-1]*ogw%mod;
	}
	for(int k=0;k<lN;++k)
	{
		for(int j=0;j<N;j+=1<<(k+1))
		{
			for(int i=0;i<(1<<k);++i)
			{
				h[i+j]=(h[i+j]+ow[N/(1<<(k+1))*i]*h[i+j+(1<<k)])%mod;
				h[i+j+(1<<k)]=(h[i+j]-2*ow[N/(1<<(k+1))*i]*h[i+j+(1<<k)]%mod+mod)%mod;
			}
		}
	}
	return ;
}
void NUMTIMES(ll a,ll f[],ll g[],ll N,ll lN)
{
	for(int i=0;i<N;++i)
	{
		g[i]=f[i]*a%mod;
	}
}
void TIMES(const ll F[],const ll G[],ll H[],int N,int lN)
{
	NTT(F,temp[0],N<<1,lN+1,ksm(g,(mod-1)/N/2,mod));
	NTT(G,temp[1],N<<1,lN+1,ksm(g,(mod-1)/N/2,mod));
	for(int i=0;i<(N<<1);++i)
	{
		temp[2][i]=temp[0][i]*temp[1][i]%mod;
	}
	NTT(temp[2],H,N<<1,lN+1,ksm(ksm(g,(mod-1)/N/2,mod),mod-2,mod));
	ll invN=ksm(N*2,mod-2,mod);
	for(int i=0;i<N;++i)
	{
		H[i]=H[i]*invN%mod;
	}
	for(int i=N;i<(N<<1);++i)
	{
		H[i]=0;
	}
}
void INV(ll F[],ll G[],ll N,ll lN)
{
	G[0]=ksm(F[0],mod-2,mod);
	for(int k=1,u=0;k<N;++u,k<<=1)
	{
		for(int i=k<<1;i<(k<<2);++i)
		{
			temp[4][i]=F[i];
			F[i]=0;
		}
		TIMES(F,G,temp[3],k<<1,u+1);
		NUMTIMES(mod-1,temp[3],temp[3],k<<1,u+1);
		temp[3][0]=(temp[3][0]+2)%mod;
		TIMES(temp[3],G,G,k<<1,u+1);
		for(int i=k<<1;i<(k<<2);++i)
		{
			F[i]=temp[4][i];
		}
	}
}
void ADD(ll F[],ll G[],ll H[],int N,int lN)
{
	for(int i=0;i<N;++i)
	{
		H[i]=(F[i]+G[i])%mod;
	}
}
void DIV(ll F[],ll Q[],ll P[],ll R[],int n,int m,int N,int lN)
{
	reverse(F,F+n+1);
	reverse(Q,Q+m+1);
	INV(Q,temp[5],N,lN);
	TIMES(temp[5],F,P,N,lN);
	reverse(P,P+n-m+1);
	for(int i=n-m+1;i<N;++i)
	{
		P[i]=0;
	}
	reverse(F,F+n+1);
	reverse(Q,Q+m+1);
	TIMES(P,Q,temp[5],N,lN);
	NUMTIMES(mod-1,temp[5],temp[5],N,lN);
	ADD(F,temp[5],R,N,lN);
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=0;i<=n;++i)
	{
		scanf("%lld",&a[i]);
		a[i]%=mod;
	}
	for(int i=0;i<=m;++i)
	{
		scanf("%lld",&b[i]);
		b[i]%=mod;
	}
	int lN=0,N=1;
	while(N<n+1)
	{
		++lN;
		N<<=1;
	}
	DIV(a,b,c,d,n,m,N,lN);
	for(int i=0;i<=n-m;++i)
	{
		printf("%lld ",c[i]);
	}
	printf("\n");
	for(int i=0;i<m;++i)
	{
		printf("%lld ",d[i]);
	}
	printf("\n");
	return 0;
} 
*/
```

# 参考资料

- [Great\_Influence 的题解](https://www.luogu.com.cn/article/tqzameee)。

# SPECAIL THANKS

- 我的肝；
- 迪坡・西可教授（本文其并未参与，但是我许多多项式板子是找这位学的，故在此感谢）；
- ¿?shimon（写出了《虚無さん》，让我在写本文时听了这首豪庭的歌，加快了写作效率）；
- [Luogu\_OIer](https://www.luogu.com.cn/user/1853386)（其在[这份工单](https://www.luogu.com.cn/ticket/LGTG939794)里给予了我[题解格式化工具](https://tj.imken.dev/#/)，我用之找到了题解格式的一些错误）。
