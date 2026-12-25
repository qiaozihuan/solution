# 杜教筛

杜教筛是干什么的呢？它是用来解决积性函数的求和问题的，你可能会问，什么是积性函数？不用担心，我们一步一步展开说。

### 积性函数

- 积性函数：如果对于任何 $a$ 和 $b$ 互质，都有 $f(ab)=f(a)f(b)$，则称 $f$ 为积性函数。
- 完全积性函数：如果对于任何 $a$ 和 $b$，都有 $f(ab)=f(a)f(b)$，则称 $f$ 为完全积性函数。

积性函数有一个优美的性质，积性函数的和函数也是积性函数，即：

如果 $f$ 是积性函数，则 $F(n)=\sum\limits_{d\mid n}f(d)$ 也是积性函数。

:::info[证明]
要证 $F$ 是积性函数，只需证对于任何 $a$ 和 $b$ 互质，都有 $F(ab)=F(a)F(b)$。

因为 $a,b$ 互质，所以对于 $ab$ 的每个正因数 $d$ 都存在一个唯一分解 $d=d_1 d_2$，使得 $d_1 \mid a,d_2 \mid b$，因此：

$$
\begin{align*}
F(ab)&=\sum\limits_{d \mid ab}f(d)\\
&=\sum\limits_{d_1 \mid a}\sum\limits_{d_2 \mid b}f(d_1d_2)\\
&=\sum\limits_{d_1 \mid a}\sum\limits_{d_2 \mid b}f(d_1)f(d_2)\\
&=\sum\limits_{d_1 \mid a}f(d_1)\sum\limits_{d_2 \mid b}f(d_2)\\
&=F(a)F(b)
\end{align*}
$$
:::

常用的积性函数：

恒等函数：$id(n)=n$

常数函数：$I(n)=1$

元函数：$$
\varepsilon(n) = \begin{cases} 
1 &  n = 1 \\
0 &  n > 1 
\end{cases}$$

约数个数函数：$d(n) = \sum\limits_{d \mid n} 1$

约数和函数：$\sigma(n)=\sum\limits_{d \mid n}d$

### 欧拉函数和莫比乌斯函数

这是最常见的两个积性函数，也是我们本题要求的两个函数。

他们的定义为：

欧拉函数：$$\varphi(n) = \sum_{k=1}^n [\gcd(k, n) = 1]$$

莫比乌斯函数：$$
\mu(n)=\begin{cases}
1,n=1\\
(-1)^k,n=p_1p_2 \cdots p_k ,\text{不同素数的乘积}\\
0,\text{其他}
\end{cases}$$

这两个函数有个很好的性质，是我们接下来杜教筛会用到的：

$$\sum\limits_{d \mid n} \varphi(d) =n $$

$$\sum\limits_{d \mid n} \mu(d) =\begin{cases}
1,n=1\\
0,n>1
\end{cases} $$

:::info[证明（欧拉函数性质）]
假如现在有 $n$ 个分数，$\frac{1}{n},\frac{2}{n},\cdots,\frac{n}{n}$，将他们约分成最简分数，那么最终得到的分数中，分母为 $x$ 的恰有 $\varphi(x)$ 个，因此：
$$\sum\limits_{d \mid n} \varphi(d) =n $$
:::
:::info[证明（莫比乌斯函数性质）]
当 $n=1$ 时显然成立。
当 $n>1$ 时，设 $F(n)=\sum\limits_{d \mid n}\mu(d)$，由积性函数的性质可知，$F$ 也是积性函数。
设 $n={p_1}^{r_1}{p_2}^{r_2}\cdots {p_k}^{r_k}$，则 $F(n)=F({p_1}^{r_1})F({p_2}^{r_2})\cdots F({p_k}^{r_k})$

因此，我们只需证明对于任何质数 $p$ 和整数 $r$，都有 $F(p^r)=0$。

又因为 
$$
\begin{align*}
F(p^r)&=\sum\limits_{d\mid p^r}\mu(d)\\
&=\mu(1)+\mu(p)+\cdots+\mu(p^r)\\
&=1+(-1)+0+\cdots +0\\
&=0
\end{align*}
$$

由此得证。
:::

### 狄利克雷卷积

两个数论函数的狄利克雷卷积定义为：

$(f*g)(n)=\sum\limits_{d\mid n}f(d)g(\frac{n}{d})$

狄利克雷卷积满足交换律，结合律。

常用组合：

$I * id = \sigma$  
$\varphi * I = id$  
$\mu * I = \varepsilon$

### 整除分块

假如有这样一个问题，要求计算 $\sum\limits_{i=1}^{n}\lfloor \frac{n}{i} \rfloor$ 或者是 $\sum\limits_{i=1}^{n}f(\lfloor \frac{n}{i} \rfloor)$，但是 $n$ 太大，直接计算会超时，这时候我们就得使用整除分块。

我们设 $D(n)=\left\{\lfloor\frac{n}{i}\rfloor : 1 \le i \le n,i \in \mathbb{N}^+\right\}$，表示所有 $\lfloor\frac{n}{i}\rfloor$ 的集合。

性质一：$\lvert D(n) \rvert \le2\sqrt{n}$

:::info[证明]
- 对于 $i\le\sqrt{n}$，由于 $i$ 本身的值不超过 $\sqrt{n}$ 种，因此 $\lfloor \frac{n}{i} \rfloor$ 的值也不超过 $\sqrt{n}$ 种。
- 对于 $i>\sqrt{n}$，由于 $\lfloor \frac{n}{i} \rfloor\le\sqrt{n}$，因此 $\lfloor \frac{n}{i} \rfloor$ 的值不超过 $\sqrt{n}$ 种。

综上，$\lvert D(n) \rvert \le2\sqrt{n}$。
:::

由这个性质，我们很容易想到，可以把相同的 $\lfloor \frac{n}{i} \rfloor$ 合在一起算，就可以保证时间复杂度为 $O(\sqrt{n})$。

至于怎么计算也很简单，记录两个指针 $L$ 和 $R$，每次计算出使得 $\lfloor \frac{n}{R} \rfloor=\lfloor \frac{n}{L} \rfloor$ 的最大的 $R$，即令 $R=\lfloor \frac{n}{\lfloor \frac{n}{L} \rfloor} \rfloor$，再累计完这部分贡献后，再令 $L=R+1$，直到 $L>n$。

##### 代码示例
```cpp
long long floor_sum(long long n){
	long long ans=0;
	for(long long L=1,R=0;L<=n;L=R+1){
		R=n/(n/L);
		ans+=(R-L+1)*(n/L);
	}
	return ans;
}
```

这个方法还能求 $\sum\limits_{i=x}^{y}\lfloor \frac{n}{i} \rfloor$，这里就不多说了。

性质二：对于 $m\in D(n)$，有 $D(m) \subseteq D(n)$

:::info[证明]
设 $m=\lfloor \frac{n}{k} \rfloor$，则对于所有 $1 \le i \le m,i \in \mathbb{N}^+$，都有：

$$\lfloor \frac{m}{i} \rfloor=\lfloor \frac{\lfloor \frac{n}{k} \rfloor}{i} \rfloor=\lfloor \frac{n}{ki} \rfloor \in D(n)$$

因此 $D(m) \subseteq D(n)$。
:::

这里提到这个性质，主要是等会证明时间复杂度时要用到。

### 杜教筛

接下来，终于到了我们的正题：杜教筛。

杜教筛解决的是这样一类问题：对于积性函数 $f$，求 $\sum\limits_{i=1}^{n}f(i)$，其中 $n\le {10}^{11}$。

假设我们现在要求积性函数 $f$ 的前缀和，先设 $S(n)=\sum\limits_{i=1}^{n}f(i)$，然后考虑再找一个函数 $g$，设它们狄利克雷卷积是 $h$，计算 $h$ 的前缀和。

$$
\begin{align*}
\sum\limits_{i=1}^{n}h(i)&=\sum\limits_{i=1}^{n}\sum\limits_{d \mid i}g(d)f(\frac{i}{d})\\
&=\sum\limits_{d=1}^{n}\sum\limits_{i=1}^{\lfloor \frac{n}{d} \rfloor}g(d)f(i)\\
&=\sum\limits_{d=1}^{n}g(d)\sum\limits_{i=1}^{\lfloor \frac{n}{d} \rfloor}f(i)\\
&=\sum\limits_{d=1}^{n}g(d)S(\lfloor \frac{n}{d} \rfloor)\\
&=\sum\limits_{i=1}^{n}g(i)S(\lfloor \frac{n}{i} \rfloor)
\end{align*}
$$

然后我们将 $\sum\limits_{i=1}^{n}g(i)S(\lfloor \frac{n}{i} \rfloor)$ 中的第一项提出来移到一边，再将其他所有项移到另外一边，就变成了：

$$
g(1)S(n)=\sum\limits_{i=1}^{n}h_i-\sum\limits_{i=2}^{n}g(i)S(\lfloor \frac{n}{i} \rfloor)
$$

于是我们发现，这个式子是一个递推式，我们利用它进行递归求解就行了。

### 时间复杂度

我们暂且不算计算 $\sum\limits_{i=1}^{n} h_i$ 和 $g_i$ 的时间复杂度，如果构造的好的话，这两个是可以 $O(1)$ 求得的，因此我们只计算简化后的 $S(n)=\sum\limits_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)$ 的时间复杂度。

我们设 $T(n)$ 是计算 $S(n)$ 的时间复杂度。

首先 $S(n)=\sum\limits_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)$ 这个式子很显然可以用整除分块优化。然后我们发现时间复杂度主要来源于每次计算 $S(i)$ 时合并所用的复杂度，因此我们计算在每次合并子问题答案时所用的复杂度，使用整除分块优化就要合并 $2\sqrt{n}$ 次，时间复杂度为 $O(\sqrt{n})$。

接着我们考虑会调用多少次子问题，我们加上记忆化，从我们刚才整除分块的第二个性质，我们知道最多调用 $2\sqrt{n}$ 次子问题，也就是 $D(n)$ 里的所有元素，这样，计算一次杜教筛的时间复杂度就是计算每个 $S(\lfloor \frac{n}{i} \rfloor)$ 时合并答案所需要的时间，也就是：

$$
O(\sum\limits_{i=1}^{\sqrt{n}}\sqrt{\lfloor \frac{n}{i} \rfloor})
$$

我么发现这个形式不是很好计算，于是我们借助定积分来计算，就变成了：

$$
O(\sum\limits_{i=1}^{\sqrt{n}}\sqrt{\lfloor \frac{n}{i} \rfloor})\approx O(\int_{0}^{\sqrt{n}}\sqrt{\frac{n}{x}}dx)\approx O(n^{\frac{3}{4}})
$$

**注：由于我们现在是在计算时间复杂度，因此忽略系数。**

这样我们就得到了一个比较好的时间复杂度 $O(n^{\frac{3}{4}})$，但是还是不够好，实际上，我们还可以预处理前几项的前缀和，用来减少时间复杂度。

我们设预处理了前 $k$ 项的前缀和，这样，后面在递归时的时间复杂度就为：

$$
O(\sum\limits_{i=1}^{\lfloor\frac{n}{k}\rfloor}\sqrt{\lfloor\frac{n}{i}\rfloor})\approx O(\int_{0}^{\frac{n}{k}}\sqrt{\frac{n}{x}}dx)\approx O(\frac{n}{\sqrt{k}})
$$

那么 $k$ 取多少合适呢？线性筛加上杜教筛，总时间复杂度为 $O(k)+O(\frac{n}{\sqrt{k}})$，当 $k=n^{\frac{2}{3}}$ 时，它有最小值 $O(n^{\frac{2}{3}})$。

因此，杜教筛的时间复杂度就是 $O(n^{\frac{2}{3}})$。

### 具体实现

接着我们考虑如何计算欧拉函数与莫比乌斯函数的前缀和，我们知道：

$\varphi*I=id$ 和 $\mu*I=\varepsilon$

其中，恒等函数和元函数的前缀和是好算的，这样，我们就可以直接套用杜教筛公式进行计算了。

欧拉函数：

$$
S(n)=\frac{n(n-1)}{2}-\sum\limits_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)
$$

莫比乌斯函数：

$$
S(n)=1-\sum\limits_{i=2}^{n}S(\lfloor \frac{n}{i} \rfloor)
$$

### 程序实现

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=(1<<21);
int t,n,ph[N+5],mu[N+5],prime[N+5],cnt;
bool vis[N+5];
void init(){
	//预处理前缀和 
	ph[1]=mu[1]=1;
	for(int i=2;i<=N;i++)
	{
		if(!vis[i]){
			prime[++cnt]=i;
			ph[i]=i-1;
			mu[i]=-1;
		}
		for(int j=1;j<=cnt&&i*prime[j]<=N;j++){
			if(i%prime[j]){
				vis[i*prime[j]]=true;
				ph[i*prime[j]]=ph[i]*ph[prime[j]];
				mu[i*prime[j]]=mu[i]*mu[prime[j]];
			}else{
				vis[i*prime[j]]=true;
				ph[i*prime[j]]=ph[i]*prime[j];
				mu[i*prime[j]]=0;
				break;
			}
		}
	}
	for(int i=1;i<=N;i++)
	{
		ph[i]+=ph[i-1];
		mu[i]+=mu[i-1];
	}
}
unordered_map<int,int>sph,smu;//记忆化 
int getphi(int x){
	if(x<=N)return ph[x];//直接调用 
	if(sph[x])return sph[x];
	sph[x]=x*(x+1)/2;
	int L,R;
	for(L=2;L<=x;L=R+1)//整除分块 
	{
		R=x/(x/L);
		sph[x]-=(R-L+1)*getphi(x/L);
	}
	return sph[x];
}
int getmu(int x){
	if(x<=N)return mu[x];
	if(smu[x])return smu[x];
	smu[x]=1;
	int L,R;
	for(L=2;L<=x;L=R+1)
	{
		R=x/(x/L);
		smu[x]-=(R-L+1)*getmu(x/L);
	}
	return smu[x];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	init();
	cin>>t;
	while(t--){
		cin>>n;
		cout<<getphi(n)<<" "<<getmu(n)<<"\n";
	}
	return 0;
}
```
