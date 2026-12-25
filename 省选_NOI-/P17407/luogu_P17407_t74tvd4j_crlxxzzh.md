> 补充详细、严谨的证明。若有建议或意见，请留言或洛谷私信。

> 一道非常好的数学题。

> 说明：下述区间 $[x,y]=\{a\mid a\in \mathbb{Z},x\leq a\leq y\}$，注意可能 $x=y$。

::::info[题目描述]
给定三个正整数 $n,l,r$，对于每个整数 $m\in[l,r]$，求有多少个满足以下条件的正整数序列 $a$：
1. 对所有 $2\le i\le n$，有 $a_{i-1} < a_i$，即 $a$ 严格递增。

1. 对所有 $1\le i\le n$，有 $a_{i} \in [1,m]$，即 $a$ 中每一项都在 $[1,m]$ 中。

1. 对所有 $1\le i\le \lfloor n/2\rfloor$，有 $a_i\notin(i,n]$。

1. 对于任意整数 $1\le i,j\le n$，若 $i+j\in\{a_1,a_2,\cdots,a_n\}$，则 $a_i+a_j\in\{a_1,a_2,\cdots,a_n\}$。注意允许 $i=j$。

下文将这四个限制简述为 限制 $(x)$。
::::

### 推导

记 $S=\{a_i|1\leq i\leq n\}$。

对于 $m<n$，由限制 $(1)(2)$，得 $n$ 个不同数有 $m(<n)$ 种取值，故有 $\text{ans}_m=0$。

对于 $m=n$，由限制 $(1)(2)$，得 $n$ 个不同数有 $n$ 种取值，所以必有 $a_i=i$。验证这种情况，成立，故有 $\text{ans}_n=1$。

考虑 $m>n$。

::::info[引理1]{open}
$\forall n+1\leq i\leq 2n$，$i\notin S$。
::::

::::success[证明1（反证法）]
若存在 $n+k\in S,1\leq k\leq n$，取 $i=k,j=n$，则 $i+j=k+n\in S$，根据限制 $(4)$，得 $a_i+a_n\in S$，易得 $a_i+a_n>a_n$，但由限制 $(1)$，得 $a_n=\max S$，矛盾。
::::

::::success[推论：$n<m\leq 2n$ 时，$\text{ans}_m$ 的值]
$\forall n\leq m\leq 2n$，由引理（1），得 $\text{ans}_m=\text{ans}_n=1$。
::::

现在我们已经拿下 $m\leq 2n$ 的 $40$ 分了。

---

考虑 $m>2n$。

::::info[引理2]{open}
$\forall 1\leq i\leq n$，有 $a_i\notin [i+1,n]$。

这就是将限制 $(3)$ 拓展至所有的 $i$。
::::

:::::success[证明2（反证法）]
找到第一个（最小的）不满足上述条件的 $x$，有 $a_x\in[x+1,n]$。首先由限制 $(3)$，得 $x\notin[1,\lfloor\frac{n}{2}\rfloor]$，所以有

$$
x>\lfloor\frac{n}{2}\rfloor\tag{0}
$$
，所以
$$
x\geq\lceil\frac{n}{2}\rceil\tag{1}
$$
。

记 $a_x=x+k$，由 $x+1\leq k+x(=a_x)\leq n$，得

$$
1\leq k\leq n-x\tag{2}
$$
。

下证
$$
k\leq \lfloor\frac{n}{2}\rfloor\tag{3}
$$
。
::::info[证明：$k\leq \lfloor\frac{n}{2}\rfloor$]

其实是显然的。

由式 $(1)$ 得，

$$
-x\leq-\lceil\frac{n}{2}\rceil
$$
$$
n-x\leq n-\lceil\frac{n}{2}\rceil
$$
。

由式 $(2)$ 得，
$$
k\leq n-x\leq n-\lceil\frac{n}{2}\rceil=\lfloor\frac{n}{2}\rfloor
$$
。
::::

下证

$$
\forall i<x，\ a_i=i\tag{4}
$$
。

::::info[证明：$\forall i<x$，有 $a_i=i$]

:::info[先证：$\forall i<x$，有 $a_i\leq i$。]
由于 $x$ 为第一个不满足上述条件的下标，所以 $\forall i<x$，有 $a_i\notin [i+1,n]$，即或者 $a_i\leq i$，或者 $a_i>n$。

但因为 $a_x\in[x+1,n]$，由限制 $(1)$，得 $a_i<a_x\leq n$，再结合刚才的推导，有 $a_i\leq i$。
:::

所以有 $a_i\leq i<x$。

结合限制 $(1)$，得 $\forall i<x$，有 $a_i$ 单增且 $a_i<x$。回顾我们求出 $\text{ans}_n$ 的过程，相似地，有 $a_i=i$。证毕。
::::

由式 $(1)(3)$，得 $k\leq \lfloor\frac{n}{2}\rfloor<x$。由式 $(4)$，得 $a_k=k$。

考虑对于两个下标 $x$ 和 $k$，有 $x+k=a_x\in S$。由限制 $(4)$，得 $a_x+a_k=(x+k)+(k)=x+2k\in S$。

::::info[下证 $x+2k\leq n$]
若 $x+2k>n$，我们知道 $x+k=a_x\leq n$，且 $k=a_k\leq n$，所以 $x+2k\leq n+n=2n$。结合 $x+2k>n$，$x+2k\in S$ 且 $n<x+2k\leq 2n$。由引理 $(1)$，矛盾。
::::

由 $x+2k\leq n$，有 $1\leq 2k\leq n-x$。我们惊奇地发现推出了一个类似于式 $(2)$ 的结论，记为式 $(2')$。与证明式 $(3)$ 的方法相似，我们能得出

$$
2k\leq \lfloor\frac{n}{2}\rfloor\tag{3'}
$$
。

由式 $(0)(3')$，得 $2k\leq \lfloor\frac{n}{2}\rfloor<x$。由式 $(4)$，得 $a_{2k}=2k$。

考虑对于两个下标 $x$ 和 $2k$，有 $x+2k\in S$。由限制 $(4)$，又得 $a_x+a_{2k}=(x+k)+(2k)=x+3k\in S$。

我们再次惊奇地发现 $x+3k\in S$ 也成立。于是，我们可以**不断归纳**上述过程，证明 $x+tk(t\in \mathbb{N^+})\in S$ 均成立。但由于 $S$ 为有限集，矛盾。
:::::

::::info[引理3]{open}
第一个满足 $a_i\neq i$ 的 $i$ 满足 $a_i>2n$。
::::

::::success[证明3]
- 由限制 $(1)$，有 $a_i\notin [1,i-1]$。

- 注意 $a_i\neq i$。

- 由引理 $(2)$，$a_i\notin [i+1,n]$。

- 由引理 $(1)$，$a_i\notin [n+1,2n]$。

结合上述四条，$a_i>2n$。

真舒服。
::::

由引理 $(3)$，$a$ 可以按照第一个满足 $a_x\neq x$ 的 $x$ （若不存在，记为 $x=n+1$）被划分为两部分：

1. $\forall j<x$，有 $a_j=j$。因为 $x$ 是第一个 $a_i\neq i$ 的下标。

1. $\forall j\geq x$，有 $a_j$ 单调递增，且 $a_j\in[2n+1,m]$。

换句话说，上述**所有**证明说明了一个序列若满足限制 $(1)(2)(3)(4)$，则其必须满足能被这样划分成两部分。

::::success[下证所有这样的序列都满足限制]
显然满足限制 $(1)(2)(3)$。

对于限制 $(4)$，不妨 $i\leq j$。

- 若 $i\leq j<x$，则 $a_i=i,a_j=j$。$a_i+a_j\in S\Leftrightarrow i+j\in S$，成立。
- 否则 $x\leq j$，则 $i+j>j\geq x$。又 $i+j\leq 2n$，所以 $i+j\in[x+1,2n]$，故 $\ i+j\notin S$。成立。
::::

至此，我们证明了一个**等价**结论。

---

### 统计答案

第一部分是跟随 $x$ 确定的。对于第二部分，相当于在 $[2n+1,m]$ 中选择 $n-x+1$ 个数，方案数为 $\binom{m-2n}{n-x+1}$。

所以对于 $m>2n$，

$$
\begin{aligned}
\text{ans}_m&=\sum\limits_{x=1}^{n+1}\binom{m-2n}{n-x+1}\\
            &=\sum\limits_{t=0}^{\min(m-2n,n)} \binom{m-2n}{t}
\end{aligned}
$$
。

$n\leq 10^{18}$ 纯纯大忽悠，因为 $n>m$ 时没有意义，而 $l,r\leq 4\times 10^7$。

::::success[$O(n^2)$ 和 $r\leq 2n$ 的核心代码，76pts]
```cpp
#define int long long
const int Mod=998244353;
void init(int maxn);//预处理阶乘、逆元 
int C(int n,int m);//n选m 
int n,l,r,ans;
signed main(){
	init(40000001);
	cin>>n>>l>>r;
	for(int i=max(l,n);i<=r;i++){
		if(i<=2*n){
			ans^=(i%1000000007);
			continue;
		}
		int res=0;
		for(int j=0;j<=min(n,i-2*n);j++){
			res=(res+C(i-2*n,j))%Mod;
		}
		ans^=(res*i%1000000007);
	}
	printf("%lld",ans);
	return 0;
}
```
::::

考虑如何砍掉一维。注意到 $\text{ans}_m$ 有一个奇怪的异或，这一维 $O(n)$ 是定的。于是只能是 $O(1)$ 统计一个 $\text{ans}_m$。

直接统计为下指标求和，没有 $O(1)$ 做法。于是考虑递推。

::::info[方法一：杨辉三角上递推]
画在杨辉三角上，发现 $\text{ans}_m$ 相当于杨辉三角第 $m-2n$ 行的第 $0$ 至 $n$ 项。考虑和上一行的关系。

下图展现了 $n=4$ 时的情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/b9ul82nt.png)

上一行第 $0$ 至 $n-1$ 列的每个数都对这一行的 $\text{ans}_m$ 贡献了 $2$ 次，第 $n$ 列贡献了 $1$ 次。故 $\text{ans}_m=2\text{ans}_{m-1}-\binom{m-2n-1}{n}$
::::

::::info[方法二：推式子]
$$
\begin{aligned}
\text{ans}_m&=\sum\limits_{i=0}^{n}\binom{m-2n}{i}\\
            &=\sum\limits_{i=0}^{n}\binom{m-2n-1}{i-1}+\binom{m-2n-1}{i}\\
            &=\sum\limits_{i=0}^{n}\binom{m-2n-1}{i-1}+\sum\limits_{i=0}^{n}\binom{m-2n-1}{i}\\
            &=\sum\limits_{i=0}^{n-1}\binom{m-2n-1}{i}+\sum\limits_{i=0}^{n}\binom{m-2n-1}{i}\\
            &=2\sum\limits_{i=0}^{n}\binom{m-2n-1}{i}-\binom{m-2n-1}{n}\\
            &=2\text{ans}_{m-1}-\binom{m-2n-1}{n}
\end{aligned}
$$
::::

其实这部分大同小异。

::::success[AC代码核心部分（306MB，675ms）]
```cpp
#define int long long
const int Mod=998244353;
void init(int maxn);//预处理阶乘、逆元 
int C(int n,int m);//n选m 
int n,l,r,ans;
signed main(){
	init(40000001);
	cin>>n>>l>>r;
	for(int i=max(l,n);i<=min(r,2*n);i++){
		ans^=(i%1000000007);
	}
	int res=1;
	for(int i=2*n+1;i<=r;i++){
		res=res*2;
		if(i-2*n-1>=n){
			res-=C(i-2*n-1,n);
		}
		res=((res%Mod)+Mod)%Mod;
		if(i>=l){
			ans^=(res*i%1000000007);
		}
	}
	printf("%lld",ans);
	return 0;
}
```
::::

::::warning[警示后人]
1. 本题轻微卡常，请注意阶乘、逆元数组请用 `int` 存储。
1. 模数不同。
1. 注意不要溢出。
::::
