# P17285「IXOI R2」不会说明你有鱼鱼蒸
喵喵喵，我不行了，赛时看题目~~没觉得有多难~~，出来一看是道紫题，吓哭了。正好最近在练习组合，来写一篇题解。

这绝对是一篇非常详细的题解，还有部分分教学（~~前方涉及小学加减法，请带上一年级小朋友谨慎观看~~，主要是推导答案式子啦）。

题目的意思其实就是定义一个好的序列，满足序列中所有数的和等于 $m$，每个数模 $2$ 后的总和等于 $k$。初始有一个全是 $0$ 的数组，进行 $m$ 次操作，每次等概率选择一个位置并让它自增 $1$。给定 $n,m,k$，求生成的序列是好序列的概率 $P$，最后输出 $P\cdot n^m$ 对 $998244353$ 取模的结果。

读完题目不难发现，满分需要一种接近线性的做法，而且空间也比较吃紧。我们先分数据考虑，最后再把前面的结论拼成正解喵（东拼西凑来的）。

## 一个非常重要的转化（中译中）

每次操作都会让数组总和增加 $1$，一共进行了 $m$ 次操作，所以无论怎样选择位置，都一定有

$$
\sum_{i=1}^{n}a_i=m.
$$

也就是说，第一条限制其实永远成立。我们真正需要判断的只有：最终恰好有 $k$ 个位置上的数是奇数。

每一种操作过程都可以写成一个长度为 $m$ 的序列

$$
p_1,p_2,\ldots,p_m,
$$

其中 $p_i\in[1,n]$，表示第 $i$ 次操作选择了哪个位置。这样的操作序列一共有 $n^m$ 个，并且每一个出现的概率都是 $\dfrac{1}{n^m}$。

因此

$$
P\cdot n^m
$$

其实就是满足条件的操作序列数量。后面我们一直直接计数，不再管概率。

再顺手得到三个无解条件：

$$
k>n,
$$

$$
k>m,
$$

以及

$$
m\not\equiv k\pmod{2}.
$$

最后一个条件是因为

$$
\begin{aligned}
m
&=\sum_{i=1}^{n}a_i\\
&\equiv\sum_{i=1}^{n}(a_i\bmod 2)\\
&\equiv k\pmod{2}.
\end{aligned}
$$

这个奇偶性结论在后面折半计算答案时还会再用到。

## Subtask #1

这个不难发现，直接暴力搜索即可（~~本来想说不给代码，想了想都叫部分分教学了还是写一下~~）。

不过这里不能真的枚举全部 $n^m$ 个操作序列，因为当 $n=m=10$ 时仍然有 $10^{10}$ 种，显然跑不完。

我们枚举最终的数组 $a$。它满足

$$
a_1+a_2+\cdots+a_n=m,
$$

也就是枚举 $m$ 的所有长度为 $n$ 的弱拆分，一共只有

$$
\binom{m+n-1}{n-1}
$$

种。最大时是 $\binom{19}{9}=92378$，完全可以搜索。

对于一个固定的数组 $a$，第 $i$ 个位置一共被选择了 $a_i$ 次。将这 $m$ 次操作重新排列，能够得到的操作序列数量是多重集排列数

$$
\frac{m!}{a_1!a_2!\cdots a_n!}.
$$

如果这个数组中恰好有 $k$ 个奇数，就把上面的数量加入答案。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
const int mod=998244353;
const int maxn=15;
int n,m,k,ans;
int a[maxn],fac[maxn],ifac[maxn];
int qpow(int a,int b)
{
	int ans=1;
	while(b)
	{
		if(b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
void dfs(int x,int s)
{
	if(x==n)
	{
		a[x]=m-s;
		int cnt=0,ways=fac[m];
		for(int i=1;i<=n;i++)
		{
			cnt+=a[i]&1;
			ways=ways*ifac[a[i]]%mod;
		}
		if(cnt==k) ans=(ans+ways)%mod;
		return;
	}
	for(int i=1;i<=m-s+1;i++)
	{
		a[x]=i-1;
		dfs(x+1,s+a[x]);
	}
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	if(k>n||k>m||((m-k)&1))
	{
		cout<<0;
		return 0;
	}
	fac[0]=ifac[0]=1;
	for(int i=1;i<=m;i++) fac[i]=fac[i-1]*i%mod;
	for(int i=1;i<=m;i++) ifac[i]=qpow(fac[i],mod-2);
	dfs(1,0);
	cout<<ans;
	return 0;
}
```

时间复杂度为

$$
O\left(n\binom{m+n-1}{n-1}\right),
$$

空间复杂度为 $O(n)$。

## Subtask #2

这一档有 $m\le 5000$。

上一档把整个数组都枚举了出来，但仔细想一下，我们根本不关心每个位置具体被加了多少次喵，只关心当前有多少个位置是奇数喵。

设

$$
f_{i,j}
$$

表示进行了 $i$ 次操作后，恰好有 $j$ 个奇数位置的操作序列数量。

初始时数组全为 $0$，所以

$$
f_{0,0}=1.
$$

现在考虑怎样转移到 $f_{i,j}$。

第一种情况：上一步有 $j-1$ 个奇数位置。

如果这次选择一个偶数位置，它就会变成奇数。原来偶数位置的数量为

$$
n-(j-1)=n-j+1,
$$

所以这一部分贡献为

$$
f_{i-1,j-1}(n-j+1).
$$

第二种情况：上一步有 $j+1$ 个奇数位置。

如果这次选择一个奇数位置，它就会变成偶数。这样的选择有 $j+1$ 种，所以这一部分贡献为

$$
f_{i-1,j+1}(j+1).
$$

于是得到转移式

$$
\boxed{f_{i,j}=f_{i-1,j-1}(n-j+1)+f_{i-1,j+1}(j+1)}.
$$

最后答案就是 $f_{m,k}$。

不难发现空间肯定不够，注意到我们只关心上一组中 $i$ 减一和加一的结果开两个数组，用滚动数组优化空间即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
const int mod=998244353;
const int maxm=5005;
int n,m,k;
int f[maxm],g[maxm];
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	if(k>n||k>m||((m-k)&1))
	{
		cout<<0;
		return 0;
	}
	f[0]=1;
	for(int i=1;i<=m;i++)
	{
		int last=min(i-1,n),now=min(i,n);
		for(int j=1;j<=now+1;j++)
		{
			int x=j-1;
			g[x]=0;
			if(x>=1) g[x]=(g[x]+f[x-1]*(n-x+1))%mod;
			if(x+1<=last) g[x]=(g[x]+f[x+1]*(x+1))%mod;
		}
		for(int j=1;j<=now+1;j++) f[j-1]=g[j-1];
	}
	cout<<f[k];
	return 0;
}
```

时间复杂度为

$$
O\bigl(m\min(m,n)\bigr)
$$ 

最坏就是 $O(m^2)$；空间复杂度为 $O(m)$。

## Subtask #3

这一档保证 $k=m$。

最终有 $m$ 个奇数位置，而这些奇数位置上的数都至少是 $1$，所以它们的总和至少是 $m$。

另一方面，整个数组的总和又恰好是 $m$。因此只能是：

- 恰好有 $m$ 个位置等于 $1$；
- 其他位置全部等于 $0$。

也就是说，整个操作过程中不能重复选择同一个位置。

第一次有 $n$ 种选择，第二次有 $n-1$ 种选择，依次类推，答案为下降幂

$$
\boxed{n(n-1)(n-2)\cdots(n-m+1)=\frac{n!}{(n-m)!}}.
$$

如果 $m>n$，答案显然为 $0$。

这个结论在满分代码中也会保留，用来直接处理 $k=m$ 的数据。（这应该是最简单的部分分了）

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
const int mod=998244353;
int n,m,k;
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	if(k!=m||m>n)
	{
		cout<<0;
		return 0;
	}
	int ans=1;
	for(int i=1;i<=m;i++) ans=ans*(n-i+1)%mod;
	cout<<ans;
	return 0;
}
```

## Subtask #4

从这里开始进入正解公式（啊对，水了几千字了，来写正题了）。

这一档有 $n\le 5\times 10^5$，所以我们可以接受 $O(n\log m)$ 的做法。

### 先固定哪些位置是奇数

先选择最终为奇数的 $k$ 个位置，共有

$$
\binom{n}{k}
$$

种选择。

对于一个位置，如果它最终被选择了偶数次，那么它对指数生成函数的贡献是

$$
E(x)=\sum_{t=0}^{\infty}\frac{x^{2t}}{(2t)!}
=\frac{\mathrm e^x+\mathrm e^{-x}}{2}.
$$

如果它最终被选择了奇数次，那么贡献是

$$
O(x)=\sum_{t=0}^{\infty}\frac{x^{2t+1}}{(2t+1)!}
=\frac{\mathrm e^x-\mathrm e^{-x}}{2}.
$$

这里使用指数生成函数，是因为对于一个固定的最终数组 $a$，它对应的操作序列数量为

$$
\frac{m!}{a_1!a_2!\cdots a_n!}.
$$

而指数生成函数中恰好会出现 $\dfrac{1}{a_i!}$。

因此答案为

$$
\mathrm{Ans}
=\binom{n}{k}m![x^m]O(x)^kE(x)^{n-k}.
$$

其中 $[x^m]F(x)$ 表示取多项式或形式幂级数 $F(x)$ 中 $x^m$ 的系数。

代入 $E(x)$ 和 $O(x)$，得到

$$
\mathrm{Ans}
=\frac{\binom{n}{k}}{2^n}m![x^m]
(\mathrm e^x-\mathrm e^{-x})^k
(\mathrm e^x+\mathrm e^{-x})^{n-k}.
$$

分别展开两部分：

$$
(\mathrm e^x-\mathrm e^{-x})^k
=\sum_{u=0}^{k}(-1)^u\binom{k}{u}\mathrm e^{(k-2u)x},
$$

$$
(\mathrm e^x+\mathrm e^{-x})^{n-k}
=\sum_{v=0}^{n-k}\binom{n-k}{v}\mathrm e^{(n-k-2v)x}.
$$

两式相乘后为

$$
\mathrm{Ans}
=\frac{\binom{n}{k}}{2^n}
\sum_{u=0}^{k}\sum_{v=0}^{n-k}
(-1)^u\binom{k}{u}\binom{n-k}{v}
\cdot m![x^m]\mathrm e^{(n-2u-2v)x}.
$$

又因为

$$
\mathrm e^{cx}=\sum_{t=0}^{\infty}\frac{c^tx^t}{t!},
$$

所以

$$
m![x^m]\mathrm e^{cx}=c^m.
$$

于是

$$
\mathrm{Ans}
=\frac{\binom{n}{k}}{2^n}
\sum_{u=0}^{k}\sum_{v=0}^{n-k}
(-1)^u\binom{k}{u}\binom{n-k}{v}
(n-2u-2v)^m.
$$

令

$$
j=u+v,
$$

并定义

$$
K_j=
\sum_{u=\max(0,j-n+k)}^{\min(j,k)}
(-1)^u\binom{k}{u}\binom{n-k}{j-u}.
$$

那么答案就变成

$$
\boxed{
\mathrm{Ans}
=\frac{\binom{n}{k}}{2^n}
\sum_{j=0}^{n}K_j(n-2j)^m
}.
$$

如果直接按照定义计算每个 $K_j$，还是会做到 $O(nk)$。所以下一步是把 $K_j$ 递推出来。

### 推导 $K_j$ 的递推式

观察 $K_j$ 的定义，它正好是下面这个多项式中 $z^j$ 的系数：

$$
G(z)=(1-z)^k(1+z)^{n-k}
=\sum_{j=0}^{n}K_jz^j.
$$

对它求导：

$$
G'(z)=
\left(-\frac{k}{1-z}+\frac{n-k}{1+z}\right)G(z).
$$

通分以后得到

$$
(1-z^2)G'(z)=(n-2k-nz)G(z).
$$

比较两边 $z^j$ 的系数。

左边为

$$
(j+1)K_{j+1}-(j-1)K_{j-1},
$$

右边为

$$
(n-2k)K_j-nK_{j-1}.
$$

所以

$$
(j+1)K_{j+1}-(j-1)K_{j-1}
=(n-2k)K_j-nK_{j-1}.
$$

移项以后（~~小学加减法环节~~）：

$$
\boxed{
(j+1)K_{j+1}
=(n-2k)K_j-(n-j+1)K_{j-1}
}.
$$

初值为

$$
K_0=1,
$$

$$
K_1=(n-k)-k=n-2k.
$$

为了少写一个固定的 $\binom{n}{k}$，定义

$$
F_j=\binom{n}{k}K_j.
$$

那么 $F_j$ 满足完全相同的递推：

$$
\boxed{
(j+1)F_{j+1}
=(n-2k)F_j-(n-j+1)F_{j-1}
}.
$$

初值为

$$
F_0=\binom{n}{k},
$$

$$
F_1=(n-2k)\binom{n}{k}.
$$

答案变为

$$
\mathrm{Ans}
=2^{-n}\sum_{j=0}^{n}F_j(n-2j)^m.
$$

### 再把求和折半

由

$$
z^nG\left(\frac{1}{z}\right)
=(z-1)^k(z+1)^{n-k}
=(-1)^kG(z),
$$

比较系数可得

$$
K_{n-j}=(-1)^kK_j.
$$

所以同样有

$$
F_{n-j}=(-1)^kF_j.
$$

另一方面，

$$
n-2(n-j)=-(n-2j),
$$

于是第 $n-j$ 项为

$$
\begin{aligned}
F_{n-j}(n-2(n-j))^m
&=(-1)^kF_j\cdot(-1)^m(n-2j)^m\\
&=(-1)^{k+m}F_j(n-2j)^m.
\end{aligned}
$$

前面已经知道合法时 $m\equiv k\pmod{2}$，所以 $m+k$ 一定是偶数，得到

$$
F_{n-j}(n-2(n-j))^m=F_j(n-2j)^m.
$$

也就是说，第 $j$ 项和第 $n-j$ 项完全相等。

当 $n$ 为偶数时，中间的 $j=\dfrac{n}{2}$ 对应底数 $0$。由于这里单独处理了 $m=0$，所以剩下的情况有 $m>0$，中间项就是 $0$。

因此只需要计算前一半：

$$
\boxed{
\mathrm{Ans}
=2^{1-n}
\sum_{j=0}^{\left\lfloor\frac{n-1}{2}\right\rfloor}
F_j(n-2j)^m
}.
$$

到这里，组合部分已经可以 $O(n)$ 递推了。对于这一档，直接对每个 $(n-2j)^m$ 使用快速幂即可。

### 样例验证

对于 $n=3,m=4,k=0$，有

$$
F_0=\binom{3}{0}=1,
$$

$$
F_1=(3-0)F_0=3.
$$

所以

$$
\mathrm{Ans}
=2^{1-3}\left(1\cdot3^4+3\cdot1^4\right)
=\frac{81+3}{4}
=21.
$$

与样例相同。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
const int mod=998244353;
const int maxn=5e5+5;
int n,m,k;
uint32_t iv[maxn];
int qpow(int a,int b)
{
	int ans=1;
	while(b)
	{
		if(b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int C(int x,int y)
{
	y=min(y,x-y);
	int ans=1;
	for(int i=1;i<=y;i++) ans=ans*(x-y+i)%mod*iv[i]%mod;
	return ans;
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	if(k>n||k>m||((m-k)&1))
	{
		cout<<0;
		return 0;
	}
	if(m==0)
	{
		cout<<1;
		return 0;
	}
	for(int i=1;i<=n;i++)
	{
		if(i==1) iv[i]=1;
		else iv[i]=(mod-mod/i*iv[mod%i]%mod)%mod;
	}
	int h=(n-1)/2;
	int c=C(n,k),a=(n-2*k+mod)%mod;
	int ans=c*qpow(n,m)%mod;
	if(h>=1)
	{
		int pre=c,now=a*c%mod;
		ans=(ans+now*qpow(n-2,m))%mod;
		for(int i=1;i<h;i++)
		{
			int nxt=(a*now%mod-(n-i+1)*pre%mod+mod)%mod;
			nxt=nxt*iv[i+1]%mod;
			pre=now;now=nxt;
			ans=(ans+now*qpow(n-2*i-2,m))%mod;
		}
	}
	ans=ans*qpow((mod+1)/2,n-1)%mod;
	cout<<ans;
	return 0;
}
```

时间复杂度为 $O(n\log m)$，空间复杂度为 $O(n)$。

## Subtask #5

下面直接沿用 Subtask #4 得到的 $F_j$ 递推式和折半公式，不再把前面的式子重新推一遍。

现在唯一的问题是：

$$
(n-2j)^m
$$

不能对每一个 $j$ 都快速幂，否则复杂度是 $O(n\log m)$。当 $n=3\times10^7$ 时，这个常数就比较吓人了。

### 用线性筛计算所有需要的幂

定义

$$
H(x)=x^m\bmod 998244353.
$$

它是一个完全积性函数，因为

$$
H(xy)=(xy)^m=x^my^m=H(x)H(y)\pmod{998244353}.
$$

所以可以使用欧拉筛：

- 如果 $p$ 是质数，就用快速幂计算 $H(p)=p^m$；
- 如果欧拉筛生成了合数 $ip$，就直接计算

$$
H(ip)=H(i)H(p).
$$

每个合数只会被它的最小质因数生成一次，因此筛合数的部分是线性的。只有质数需要快速幂。

### 只存一半的幂

折半公式中需要的底数是

$$
n,n-2,n-4,\ldots
$$

它们的奇偶性全部相同。

令

$$
N=\left\lceil\frac{n}{2}\right\rceil.
$$

如果 $n$ 是奇数，需要的底数就是

$$
1,3,5,\ldots,n.
$$

我们只筛奇数，并令 `pw[i]` 表示

$$
(2i-1)^m.
$$

如果 $n$ 是偶数，需要的底数就是

$$
2,4,6,\ldots,n.
$$

写成 $2i$ 后有

$$
(2i)^m=2^mi^m.
$$

所以只需要筛出 $1^m,2^m,\ldots,N^m$，最后把整个和乘上 $2^m$ 即可。

这样幂数组只需要 $N$ 个位置，大约是原来的一半。

### 逆元和组合数

递推式中要除以 $j+1$，因此还需要模逆元。

因为所有需要的数都小于模数，可以线性递推：

$$
\operatorname{inv}_1=1,
$$

$$
\operatorname{inv}_i
=998244353-
\left\lfloor\frac{998244353}{i}\right\rfloor
\operatorname{inv}_{998244353\bmod i}
\pmod{998244353}.
$$

组合数令

$$
r=\min(k,n-k),
$$

则

$$
\binom{n}{k}
=\prod_{i=1}^{r}\frac{n-r+i}{i}.
$$

代码先把 $iv$ 数组当作质数表使用，筛完所有幂后，再把它覆盖成逆元数组。这样就不需要额外开一个质数数组。

### 正确性说明
（这其实sub #4说过了，次处不在赘述）

$$
\mathrm{Ans}
=2^{1-n}
\sum_{j=0}^{\left\lfloor\frac{n-1}{2}\right\rfloor}
F_j(n-2j)^m,
$$

并且 $F_j$ 可以由

$$
(j+1)F_{j+1}
=(n-2k)F_j-(n-j+1)F_{j-1}
$$

依次递推得到。

满分做法没有改变这个公式，只是用完全积性函数的欧拉筛预处理了每一个需要的 $(n-2j)^m$。质数的值由快速幂正确得到，合数 $ip$ 的值由

$$
(ip)^m=i^mp^m
$$

正确得到。因此所有幂值都正确，代回已经证明的求和式，得到的就是合法操作序列数量。

### 复杂度分析

设 $\pi(x)$ 表示不超过 $x$ 的质数个数。

最坏时间复杂度为

$$
O\bigl(n+\pi(n)\log m\bigr),
$$

(%%%，这绝对是所有题解中讲的最详细的一篇了)

### 满分代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
const int mod=998244353;
const int maxn=15000005;
int n,m,k,N,tot;
uint32_t pw[maxn],iv[maxn];
int qpow(int a,int b)
{
	int ans=1;
	while(b)
	{
		if(b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int C(int x,int y)
{
	y=min(y,x-y);
	int ans=1;
	for(int i=1;i<=y;i++) ans=ans*(x-y+i)%mod*iv[i]%mod;
	return ans;
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	if(k>n||k>m||((m-k)&1))
	{
		cout<<0;
		return 0;
	}
	if(m==0)
	{
		cout<<1;
		return 0;
	}
	if(k==m)
	{
		int ans=1;
		for(int i=1;i<=m;i++) ans=ans*(n-i+1)%mod;
		cout<<ans;
		return 0;
	}
	N=(n+1)/2;
	pw[1]=1;
	if(n&1)
	{
		for(int i=1;i<=N;i++)
		{
			int x=2*i-1;
			if(x>=3&&!pw[i])
			{
				iv[++tot]=x;
				pw[i]=qpow(x,m);
			}
			for(int j=1;j<=tot&&iv[j]<=n/x;j++)
			{
				int p=iv[j];
				pw[(x*p+1)/2]=1ll*pw[i]*pw[(p+1)/2]%mod;
				if(x%p==0) break;
			}
		}
	}
	else
	{
		for(int i=1;i<=N;i++)
		{
			if(i>=2&&!pw[i])
			{
				iv[++tot]=i;
				pw[i]=qpow(i,m);
			}
			for(int j=1;j<=tot&&iv[j]<=N/i;j++)
			{
				int p=iv[j];
				pw[i*p]=1ll*pw[i]*pw[p]%mod;
				if(i%p==0) break;
			}
		}
	}
	for(int i=1;i<=N;i++)
	{
		if(i==1) iv[i]=1;
		else iv[i]=(mod-mod/i*iv[mod%i]%mod)%mod;
	}
	int h=(n-1)/2;
	int c=C(n,k),a=(n-2*k+mod)%mod;
	int ans=c*pw[N]%mod;
	if(h>=1)
	{
		int pre=c,now=a*c%mod;
		ans=(ans+now*pw[N-1])%mod;
		for(int i=1;i<h;i++)
		{
			int nxt=(a*now%mod-(n-i+1)*pre%mod+mod)%mod;
			nxt=nxt*iv[i+1]%mod;
			pre=now;now=nxt;
			ans=(ans+now*pw[N-i-1])%mod;
		}
	}
	if(!(n&1)) ans=ans*qpow(2,m)%mod;
	ans=ans*qpow((mod+1)/2,n-1)%mod;
	cout<<ans;
	return 0;
}
```
喵喵喵，完结撒花（这期神了），下次再也不写部分分了，疑似写部分分的代码时间和长度都比正解久，而外想的时间也跟正解时间有的一拼了。
