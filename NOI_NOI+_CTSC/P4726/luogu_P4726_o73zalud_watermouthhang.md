# 前言

略。

# 约定

在本文中，多项式函数指可以展开为 $\sum_{i=0}^{\infin}f_ix^i$ 的函数。

# 前置知识

## 板子

- [P3803 【模板】多项式乘法（FFT）](https://wwwluogucomcn/problem/P3803)；
- [P4238 【模板】多项式乘法逆](https://wwwluogucomcn/problem/P4238)；
- [P4725 【模板】多项式对数函数（多项式 ln）](https://wwwluogucomcn/problem/P4725)。

## 泰勒展开

设 $f(x)$ 性质良好，则

$$
f(x)=\sum_{i=0}^{\infin}\dfrac{f^{(i)}(x-x_0)}{i!}(x-x_0)^i
$$

其中 $f^{(i)}(x)$ 表示 $f(x)$ 的 $i$ 阶导数。

称其为 $f(x)$ 在 $x_0$ 处的泰勒展开。

证明请 BDFS（百度优先搜索），编辑器太小我写不开。

## 多项式牛顿迭代

### 问

已知 $G(F(x))\equiv H(x)\pmod{x^n}$，且已知**多项式函数** $G(x),H(x)$，自然数 $n$ 和一个满足 $G(P^*(x))\equiv H(x) \pmod{x}$，**且有$ 
G'(x_0)\ne 0$**，求 $F(x)\bmod{x^n}$。（$F(x)$ 也为多项式函数）

### 答

经典将系数补齐至 $2$ 的整次幂（让次数取值范围为 $[0,2^k)$）。

现在，让我们牛顿迭代！！！！！

> 牛顿迭代是什么？

假设此时我们已经知道了一个 $F^*(x)$ 满足 $G(F^*(x))\equiv H(x)\pmod{x^t}$，且 $F^*(x)$ 由接下来的方法构造（当 $t=1$ 时无需如此构造）。我们相信，$\exists F(x),G(F(x))\equiv H(x)\pmod{x^n}\bigwedge F(x)\equiv F^*(x)\pmod {x^t}$（原因后文解释）。

对 $G(F(x))\equiv H(x)\pmod{x^{2t}}$ 在 $F(x)=F^*(x)$ 处泰勒展开，得

$$
\sum_{i=0}^{\infin}\dfrac{G^{(i)}(F^*(x))}{i!}(F(x)-F^*(x))^i\equiv H(x)\pmod{x^{2t}}
$$

由于 $F(x)-F^*(x)\equiv0\pmod {x^t}$，故 $\forall i\in[2,+\infin)\bigcap\mathbb{Z},(F(x)-F^*(x))^i\equiv 0\pmod{x^{2t}}$，即

$$
G(F^*(x))+G'(F^*(x))(F(x)-F^*(x))\equiv H(x)\pmod{x^{2t}}
$$

变形，得

$$
\boxed{F(x)\equiv F^*(x)-\dfrac{G(F^*(x))-H(x)}{G'(F^*(x))}\pmod{x^{2t}}}
$$

这就是多项式牛顿迭代公式。通过这一公式，我们可以解出完整的 $F(x)$。
:::info[关于前述信任的证明]
首先，一定有

$$
G(F(x))\equiv H(x)\pmod{x^{2t}}\Rightarrow G(F(x)\bmod{x^t})\equiv H(x)\pmod{x^{t}}

$$

原因是多项式之间做复合、乘法运算不会让高次项影响低次项。

那么：一个多项式的答案一定只能被一个 $P^*(x)$ 构造出来（其中，$P^*(x)$ 是 $G(P^*(x))\equiv H(x) \pmod{x}$ 的一个解）。

这是显然的，否则在原方程的 $x=0$ 时方程不成立。

那么，只需要证明，对于任意一个 $P^*(x)$，均有一个 $F(x)$ 满足方程。

怎么证明呢？

我不会证。

不过，让我们相信迪坡·西科教授的话吧。

::::info[证明]

**声明：此框内部使用 deepseek 生成，不保证其正确性。**

设 $\mathbb{F}$ 为域（例如模 $p$ 的域或特征 $0$ 的域），$G(y), H(x) \in \mathbb{F}[\![x]\!]$ 为形式幂级数，且已知常数项满足 $G(x_0) = H(0)$。我们要证明存在唯一的 $F(x) \in \mathbb{F}[\![x]\!]$ 满足 $F(0) = x_0$ 且 $G(F(x)) = H(x)$。

#### 1 归纳构造

对 $k \ge 1$，归纳地构造次数 $< k$ 的多项式 $F_k(x)$（即模 $x^k$ 的部分），满足：
- $F_k(0) = x_0$，
- $G(F_k(x)) \equiv H(x) \pmod{x^k}$。

**奠基**（$k=1$）：取 $F_1(x) = x_0$（常数多项式）。则  
$$
G(F_1(x)) = G(x_0) = H(0) \equiv H(x) \pmod{x}
$$
因为模 $x$ 只看常数项。条件满足。

**归纳步**：假设已构造出 $F_k(x)$ 满足模 $x^k$ 的等式。我们寻找 $F_{k+1}(x) = F_k(x) + a_k x^k$，其中 $a_k \in \mathbb{F}$ 为待定常数，使得等式模 $x^{k+1}$ 成立。

将 $G(F_{k+1})$ 在 $F_k$ 处泰勒展开：
$$
G(F_{k+1}) = G(F_k + a_k x^k) = G(F_k) + G'(F_k) \cdot a_k x^k + \sum_{j\ge 2} \frac{G^{(j)}(F_k)}{j!} (a_k x^k)^j
$$
因为 $j \ge 2$ 时，$(x^k)^j = x^{2k}$，而 $2k \ge k+1$ 对 $k \ge 1$ 成立，所以所有高阶项均被 $x^{k+1}$ 整除。于是：
$$
G(F_{k+1}) \equiv G(F_k) + G'(F_k) \cdot a_k x^k \pmod{x^{k+1}}
$$

现在分析 $G'(F_k(x))$。由于 $F_k(0) = x_0$，我们有：
$$
G'(F_k(x)) = G'(x_0) + M(x)
$$
其中，$M(x)$ 为高次项。
将其代入上式：
$$
G'(F_k) a_k x^k \equiv \big(G'(x_0) + O(x)\big) a_k x^k \equiv G'(x_0) a_k x^k \pmod{x^{k+1}},
$$
因为 $O(x) \cdot x^k$ 的次数至少为 $k+1$。

由归纳假设，存在常数 $c_k \in \mathbb{F}$ 使得：
$$
G(F_k(x)) = H(x) + c_k x^k + O(x^{k+1})
$$
于是：
$$
G(F_{k+1}) \equiv H(x) + c_k x^k + G'(x_0) a_k x^k \pmod{x^{k+1}}
$$
我们希望 $G(F_{k+1}) \equiv H(x) \pmod{x^{k+1}}$，即要求：
$$
c_k + G'(x_0) a_k = 0
$$
由于 $G'(x_0) \not\equiv 0 \pmod p$（在特征 $p$ 下不为 0），它在域中可逆。因此可唯一解得：
$$
a_k = -\frac{c_k}{G'(x_0)}
$$
这样就确定了 $F_{k+1}(x)$，且显然 $F_{k+1}(0)=x_0$。

由数学归纳法，对所有正整数 $n$，我们都能构造出满足模 $x^n$ 等式的多项式 $F_n(x)$。

#### 2 极限与唯一性

上述构造过程得到的序列 $\{F_n(x)\}$ 具有相容性：当 $m > n$ 时，$F_m(x) \equiv F_n(x) \pmod{x^n}$。因此它们定义了一个唯一的形式幂级数 $F(x) = \lim_{n\to\infty} F_n(x)$。代入方程即得 $G(F(x)) = H(x)$。

唯一性：若存在另一个形式幂级数 $\tilde{F}(x)$ 满足 $\tilde{F}(0)=x_0$ 且 $G(\tilde{F}) = H$，则可对次数归纳证明 $\tilde{F} \equiv F \pmod{x^n}$ 对所有 $n$ 成立，从而 $\tilde{F} = F$。唯一性得证。

---

### 3 结论

在条件 $G'(x_0) \not\equiv 0 \pmod p$ 下，由 $G(x_0) = H(0)$ 出发，可通过 Hensel 提升唯一地构造出形式幂级数 $F(x)$ 使得 $F(0)=x_0$ 且 $G(F(x)) = H(x)$。该证明本质上就是形式幂级数环上的隐函数定理。
::::



# 题意

给出 $n-1$ 次多项式 $A(x)$，求一个 $\bmod{\:x^n}$ 下的多项式 $B(x)$，满足 $B(x) \equiv \text e^{A(x)}$。系数对 $998244353$ 取模。$n \le 10^5$。

# 解

将原式变形为

$$
\ln B(x)\equiv A(x)\pmod{x^n}
$$

应用多项式牛顿迭代，代入

$$
F(x)\equiv F^*(x)-\dfrac{\ln F^*(x)-A(x)}{\dfrac{1}{F^*(x)}}\pmod{x^{2t}}
$$

$$
F(x)\equiv F^*(x)(1-\ln F^*(x)+A(x))\pmod{x^{2t}}
$$

代入计算迭代即可，和多项式求逆差不多。

# 时间复杂度

$$
T(n)=T(\dfrac{n}{2})+O(n\log n)
$$

由主定理，时间复杂度为 $O(n\log n)$。

# 参考代码

```cpp

#include <cstdio>

using namespace std;
typedef long long ll;
constexpr ll mod=998244353ll;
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
int n;
ll a[maxn],b[maxn];
ll temp[9][maxn];
bool bs[40];
void NTT(ll F[],ll G[],int N,int lN,ll ogw)//F!=G
{
	G[0]=F[0];
	int tu=0;
	for(int i=0;i<lN;++i)bs[i]=0;
	for(int i=1;i<N;++i)
	{
		int j=lN-1;
		while(bs[j])
		{
			tu-=1<<j;
			bs[j]=0;
			--j;
		}
		tu+=1<<j;
		bs[j]=1;
		G[i]=F[tu];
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
void TIMES(ll F[],ll G[],ll H[],int N,int lN)//F[N,2N)==0,G[N,2N)==0
{
	NTT(F,temp[1],N<<1,lN+1,ksm(g,(mod-1)/N/2,mod));
	NTT(G,temp[2],N<<1,lN+1,ksm(g,(mod-1)/N/2,mod));
	for(int i=0;i<2*N;++i)
	{
		temp[3][i]=temp[1][i]*temp[2][i]%mod;
	}
	NTT(temp[3],H,N<<1,lN+1,ksm(ksm(g,(mod-1)/N/2,mod),mod-2,mod));
	ll invN=ksm(N<<1,mod-2,mod);
	for(int i=0;i<(N<<1);++i)
	{
		H[i]=H[i]*invN%mod;
	}
}
void NUMTIMES(ll F[],ll G[],ll a,int N,int lN)
{
	for(int i=0;i<N;++i)
	{
		G[i]=F[i]*a%mod;
	}
}
void INV(ll F[],ll G[],int N,int lN)
{
	for(int i=0;i<(N<<1);++i)G[i]=0;
	G[0]=ksm(F[0],mod-2,mod);
	for(int k=1,n=2;n<=N;++k,n<<=1)//x^{n/2}--->x^n
	{
		for(int i=n;i<(n<<1);++i)
		{
			temp[4][i]=F[i];
			F[i]=0;
		}
		TIMES(F,G,temp[5],n,k);
		for(int i=n;i<(n<<1);++i)temp[5][i]=0;
		NUMTIMES(temp[5],temp[5],mod-1,n,k);
		temp[5][0]=(temp[5][0]+2)%mod;
		TIMES(G,temp[5],G,n,k);
		for(int i=n;i<(n<<1);++i)
		{
			F[i]=temp[4][i];
			G[i]=0;
		}
	}
}
void DER(ll F[],ll G[],int N,int lN)
{
	for(int i=0;i<N-1;++i)
	{
		G[i]=F[i+1]*(i+1)%mod;
	}
	G[N-1]=0;
}
void INTE(ll F[],ll G[],int N,int lN)
{
	
	for(int i=N-1;i>=1;--i)
	{
		G[i]=F[i-1]*ksm(i,mod-2,mod)%mod;
	}
	G[0]=0;
}
void LN(ll F[],ll G[],int N,int lN)
{
	DER(F,temp[6],N,lN);
	for(int i=N;i<(N<<1);++i) temp[6][i]=0;
	INV(F,temp[7],N,lN);
	TIMES(temp[6],temp[7],G,N,lN);
	for(int i=N-1;i<(N<<1);++i) G[i]=0;
	INTE(G,G,N,lN);
}
void EXP(ll F[],ll G[],int N,int lN)
{
	for(int i=0;i<(N<<1);++i)
	{
		G[i]=0;
	}
	G[0]=1;
	for(int k=1,n=2;n<=N;++k,n<<=1)
	{
		LN(G,temp[8],n,k);		
		NUMTIMES(temp[8],temp[8],mod-1,n,k);
		for(int i=0;i<n;++i)
		{
			temp[8][i]=(temp[8][i]+F[i])%mod;
		}
		temp[8][0]=(temp[8][0]+1)%mod;
		for(int i=n;i<(n<<1);++i)
		{
			temp[8][i]=0;
		}
		TIMES(G,temp[8],G,n,k);
		for(int i=n;i<(n<<1);++i)
		{
			G[i]=0;
		}
	}
}
int main()
{
	scanf("%d",&n);
	for(int i=0;i<n;++i)
	{
		scanf("%lld",&a[i]);
	}
	int N=1,lN=0;
	while(N<n)
	{
		N<<=1;
		++lN;
	}
	EXP(a,b,N,lN);
	for(int i=0;i<n;++i)
	{
		printf("%lld ",b[i]);
	}
	printf("\n");
	return 0;
}
```

# 后记

## SPECAIL THANKS

- 我的肝；
- 迪坡・西可教授（deepseek）（其参与撰写本文的一个小框，且我找之帮忙寻找本题代码错误点（修改由本人完成）。本人保证本人贡献大于其贡献）；
- 仲町阿拉蕾（写出了《Kohaku》，让我在写本文时听了这首豪庭的歌，加快了写作效率）；
- [Luogu\_OIer](https://wwwluogucomcn/user/1853386)（其在[这份工单](https://wwwluogucomcn/ticket/LGTG939794)里给予了我[题解格式化工具](https://tjimkendev/#/)，我用之找到了题解格式的一些错误）。
