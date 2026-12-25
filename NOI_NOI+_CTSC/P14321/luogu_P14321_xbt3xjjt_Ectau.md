## 前言

我能在注意力涣散的情况下做出本题吗？

## 正文

:::info[题面描述]

对于一个 $1\sim n$ 的排列，你可以进行若干次以下两个操作：

1. 任选一个数使其加 $2$。
2. 任选相邻两个数使它们加 $1$。

你要通过这些操作使得这个排列的每个数都相等，并且使用的操作 $2$ 次数**最少**。

给定 $n$，对于所有 $1\sim n$ 的排列，求最少所需操作 $2$ 的数量总和，**答案对质数 $p$ 取模**。

**保证 $n$ 是奇数。**

$1\le T\le 10^6$，$10^7<p<10^9$，$1\le n<10^7$。

:::

### 分析

以下用“代价”来代指操作数。

首先，由于操作 $1$ 不计入代价，这说明我们可以使用无限多的操作 $1$。

由于操作之间的顺序对结果没有影响，不妨认为先执行完所有操作 $2$ 后再执行所有操作 $1$。

由于操作 $1$ 不改变奇偶性，因此，在操作 $2$ 都执行完之后，所有数的奇偶性相同。

因为操作 $1$ 和 $2$ 都不会改变所有数之和的奇偶性，从而在所有操作执行完之后，所有数之和的奇偶性不变。

通过这个性质，我们可以推断出最后那个相等的数的奇偶性。具体的，当 $n=4k+1$ 时，最后所有数都会变成奇数，也就是把所有偶数都变成奇数；$n=4k+3$ 时，最后所有数都会变成偶数，也就是把所有奇数都变成偶数。通过计算，我们发现有 $\lfloor\frac{n+1}{4} \rfloor$ **对**的数要发生变化，即 $2\cdot \lfloor\frac{n+1}{4} \rfloor$ 个数发生变化。

将与最后那个相等的数奇偶性相同的位置记为 $0$，不同的记为 $1$。所有操作 $2$ 完成后，所有位置上的数都为 $0$。操作 $2$ 相当于把两个相邻的位置同时取反。

由于在其他位置保持不变的情况下，让第 $i$ 个位置的 $1$ 和第 $j$ 个位置（$j>i$）的 $1$ 变成 $0$ 的代价为 $j-i$。因此，我们可以想到一种简单的贪心策略：对于所有的 $i,j$，保证区间 $[i,j]$ 之间互不相交，也就是把第 $1$ 个出现 $1$ 的位置和第 $2$ 个出现 $1$ 的位置同时用上述操作变成 $0$，第 $3$ 个出现 $1$ 的位置和第 $4$ 个出现 $1$ 的位置同时用上述操作变成 $0$，以此类推。

:::info[证明]

为了防止被人说题解不严谨，这里补充一个简洁的说明。

假设有一种更好的方案，其中 $[i,j]$ 和 $[k,l]$ 是相交的。

那么只有两种情况：

1. 区间相交但不包含

不妨假设 $i<k<j<l$。

由于原方案的代价是 $j-i+l-k$，新方案（转化为 $[i,k]$ 和 $[j,l]$）的代价是 $l-j+k-i$，因为 $k<j$，所以新方案更优。

2. 区间包含

不妨假设 $i<k<l<j$。

原方案的代价是 $j-i+l-k$，新方案（转化为 $[i,k]$ 和 $[l,j]$）的代价是 $j-l+k-i$，因为 $k<l$，所以新方案更优。

所以最优的方案中一定没有相交的区间。

证毕。

:::

### 式子

在经过上述简单的分析之后，开始写式子。

采用官方题解的字母记号，用 $b$ 来表示要发生变化的数的数量，$m$ 来表示有多少对的数要发生变化（即 $m=\frac{b}{2}$）。$b=2\cdot \lfloor\frac{n+1}{4} \rfloor$，$m=\lfloor\frac{n+1}{4} \rfloor$。

对于一个排列 $p$，首先找出它所有的与最后那个相等的数奇偶性不同的位置，记为 $\{a_m\}$（1-index）。它的最小代价就是 $\sum\limits_{j=1}^{m} (-1)^j a_j$。

接下来认为 $(-1)^j a_j$ 是位置 $a_j$ 的贡献。

由于奇数和奇数之间，偶数和偶数之间可以任意排列，最后的答案要乘上 $m!\cdot(n-m)!$。

枚举每一个位置 $i$ 作为 $a_j$ 的情况。位置 $i$ 左边有 $j-1$ 个要发生变化的数，有 $i-1$ 个位置；右边有 $m-j$ 个要发生变化的数，有 $n-i$ 个位置。位置 $i$ 的贡献是 $(-1)^j\cdot i$。

然后列出式子：（此时不妨让 $i$ 从 $0$ 开始，因为 $0$ 乘 $(-1)^j \cdot \binom{i-1}{j-1}\binom{n-i}{m-j}$ 会变成 $0$，不影响结果。）

$$

\text{ans} = m!\cdot(n-m)!\cdot \sum_{i=0}^{n}\sum_{j=1}^{m}(-1)^j \cdot i \cdot \binom{i-1}{j-1}\binom{n-i}{m-j}

$$

运用变换 $i\cdot\binom{i-1}{j-1}=j\cdot\binom{j}{i}$，原式化为

$$

\text{ans} = m!\cdot(n-m)!\cdot \sum_{i=0}^{n}\sum_{j=1}^{m}(-1)^j \cdot j \cdot \binom{i}{j}\binom{n-i}{m-j}

$$

交换求和顺序，把与 $j$ 有关的提取出来，得到

$$

\text{ans} = m!\cdot(n-m)!\cdot \sum_{j=1}^{m}(-1)^j \cdot j \cdot \sum_{i=0}^{n} \binom{i}{j}\binom{n-i}{m-j}

$$

运用上指标卷积公式化简，得到

::::::info[$\sum_{k=0}^{n} \binom{k}{a} \binom{n-k}{b} = \binom{n+1}{a+b+1}$（上指标卷积公式）]

*证明来源：[具体数学第五章 学习笔记 - 知乎](https://zhuanlan.zhihu.com/p/603486210)*

*名称和简略证明来源：[组合数学 - 洛谷保存站](https://www.luogu.me/article/54vvmp7y)*

$$
\sum_{-q\le k \le l} \binom{l-k}{m} \binom{q+k}{n} = \binom{l+q+1}{m+n+1}
$$

或写作：

$$
\sum_{k=0}^{n} \binom{k}{a} \binom{n-k}{b} = \binom{n+1}{a+b+1}
$$

:::::success[简略证明]
证明：把 $k$ 个元素分成两部分，每部分分别选 $n$、$m$ 个，等价于有 $k+1$ 个元素，先选择其中一个作为隔板，然后再选出 $n+m$ 个元素。
:::::

:::::success[证明]
::::info[前置知识：$\binom{r}{k} = (-1)^k\binom{k-r-1}{k}$（上指标反转）]
$$
\binom{r}{k} = (-1)^k\binom{k-r-1}{k}
$$

证明：

*来自《具体数学》*

当 $k\ge 0$ 时：有

$$
\binom{r}{k} = r (r-1) \cdots (r-k+1)
\\
=
(-1)^k(-r)(-r+1)\cdots(-r+k-1)
=
(-1)^k\binom{k-r-1}{k}
$$
::::

::::info[前置知识：$\sum_{k} \binom{r}{m+k} \binom{s}{n-k} = \binom{r+s}{m+n}$（范德蒙德卷积公式）]

$$

\sum_{k} \binom{r}{m+k} \binom{s}{n-k} = \binom{r+s}{m+n}

$$

证明：

考虑二项式定理：

$$

(x+1)^{r} \cdot (x+1)^{s} = (x+1)^{r+s}

$$

对等号两边分别展开，考虑 $x^{m+n}$ 项的系数。

左边 $x^{m+n}$ 项的系数为 $ \sum_k \binom{r}{m+k} \binom{s}{n-k} $，右边 $x^k$ 项的系数为 $\binom{r+s}{m+n}$，得证。

::::
> $$
> 
> LHS = \sum_{k=0}^{n}(-1)^{k-a}\binom{-a-1}{k-a}(-1)^{n-k-b}\binom{-b-1}{n-k-b}
> 
> \\
> 
> =(-1)^{n-a-b}\binom{-a-b-2}{n-a-b}
> 
> \\
> 
> = \binom{n+1}{n-a-b}
> 
> \\
> 
> = \binom{n+1}{a+b+1} = RHS
> 
> $$
:::::

::::::

$$

\text{ans} = m!\cdot(n-m)!\cdot \sum_{j=1}^{m}(-1)^j \cdot j \cdot \binom{n+1}{m+1}

\\

= m!\cdot(n-m)!\cdot \binom{n+1}{m+1}\cdot \sum_{j=1}^{m}(-1)^j \cdot j

$$

由于 $m=2b$，$m$ 一定是偶数，所以 $\sum_{j=1}^{m}(-1)^j \cdot j = b$。

$$

\text{ans} = m!\cdot(n-m)!\cdot \binom{n+1}{m+1}\cdot b

\\

= \frac{(n+1)!m!(n-m)!}{(n-m)!(m+1)!} \cdot b

\\

= \frac{(n+1)!\cdot b}{m+1}

$$

现在我们完成了对答案的化简。代码实现不难。

::::::info[code]
```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
using namespace std;

const int N=1e7+5;
long long fac[N];
long long inv[N];
long long p;

void initfac(int n){
	fac[0]=1;
	for(int i=1;i<=n;i++){
		fac[i]=fac[i-1]*i%p;
	}
}

void initinv(int n){
	inv[1]=1;
	for(int i=2;i<=n;i++){
		inv[i]=p-inv[p%i]*(p/i)%p;
	}
}

int main(){
	int t;
	scanf("%d%lld",&t,&p);
	initfac(1e7);
	initinv(1e7);
	while(t--){
		int n;
		scanf("%d",&n);
		int b=(n+1)/4;
		int m=2*b;
		long long ans=1ll*b*fac[n+1]%p*inv[m+1]%p;
		printf("%lld\n",ans);
	}
	return 0;
}
```
::::::

## 总结

题解用到的组合恒等式：

+ 吸收/提取恒等式 $i\cdot\binom{i-1}{j-1}=j\cdot\binom{j}{i}$
+ 上指标反转 $\binom{r}{k} = (-1)^k\binom{k-r-1}{k}$
+ 范德蒙德卷积公式 $\sum_{k} \binom{r}{m+k} \binom{s}{n-k} = \binom{r+s}{m+n}$
+ 上指标卷积公式 $\sum_{k=0}^{n} \binom{k}{a} \binom{n-k}{b} = \binom{n+1}{a+b+1}$
