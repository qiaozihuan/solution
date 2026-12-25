看到可以交题解了，就来交一发。

## 算法介绍
首先需要知道杜教筛是用来干什么的。就是利用一些数学变换快速求出一些积性函数前缀和的东西。通常，如果要求 $\sum\limits_{i=1}^nf(i)$，时间复杂度是 $O(n^{\frac 23})$ 的。

所以首先需要学习一下数学。

定义一下狄利克雷卷积，我们认为两个函数的狄利克雷卷积任然是一个函数，且这个函数的定义如下：
$$
(f\ast g)(x)=\sum\limits_{d|x}f(d)g(\frac xd)
$$
不难发现狄利克雷卷积是满足交换律和结合律的。同时定义狄利克雷卷积的单位元为函数 $\epsilon$，这个函数只有在自变量为 $1$ 的时候取值为 $1$，其余情况下取值为 $0$。

然后定义一些数论函数，其中 $\epsilon$ 已经定义过了，$\varphi$ 就是欧拉函数，$\mu$ 就是莫比乌斯函数，$I$ 就是取值全部为 $1$ 的函数，$Id$ 就是取值与自变量相同的函数。

然后有一些比较常用的关系。

1. $\mu\ast I=\epsilon$ ，这个证明可以考虑经典的用莫比乌斯函数的容斥。

2. $\varphi\ast I=Id$，这个证明可以考虑 $\varphi$ 的定义。

3. $\mu\ast Id=\varphi$，这个证明可以考虑用上面的两个式子。

由于狄利克雷卷积目前来看与求前缀和没什么关系，且要求的东西恰好都在卷积的那一边，所以考虑狄利克雷卷积的反向操作。通常使用莫比乌斯反演。

实际上就是一个式子：
$$
f(n)=\sum\limits_{d|n}g(d)\iff g(n)=\sum\limits_{d|n}\mu(d)f(\frac nd)
$$
这个证明可以考虑上面的第一个关系，具体推导一下：
$$
f=g\ast I
\\\iff f\ast\mu\ast I=g\ast I\ast\epsilon
\\\iff f\ast\mu=g
$$
然后就是右边的形式了。

## 正确性证明
考虑题目中要求的前缀和，不妨设 $S(n)=\sum\limits_{i=1}^nf(i)$，再拉出来一个函数与 $f$ 卷，可以得到：
$$
\sum\limits_{i=1}^n(f\ast g)(i)
\\=\sum\limits_{i=1}^n\sum\limits_{d|i}g(d)f(\frac id)
\\=\sum\limits_{d=1}^ng(d)\sum\limits_{j=1}^{\lfloor\frac nd\rfloor}f(j)
\\=\sum\limits_{d=1}^ng(d)S(\lfloor\frac nd\rfloor)
$$
那么考虑 $g(1)S(n)$，显然 $g(1)$ 是一个常数，所以知道了这个东西就知道了 $S(n)$ 的值。显然这个东西等于 $\sum\limits_{d=1}^ng(d)S(\lfloor\frac nd\rfloor)-\sum\limits_{d=2}^ng(d)S(\lfloor\frac nd\rfloor)$，即 $\sum\limits_{i=1}^n(f\ast g)(i)-\sum\limits_{d=2}^ng(d)S(\lfloor\frac nd\rfloor)$。那么如果前半部分卷积可以快速计算，后半部分显然是非常好的数论分块的形式，就还是可以快速解决。

不妨结合具体问题。以题目中求 $\varphi$ 的前缀和为例，于是这里的 $f$ 就是 $\varphi$，由上面常见关系的第二条，不妨选 $I$ 作为 $g$，那么 $(f\ast g)(i)$ 就可以等差数列求和快速计算，后半部分采用数论分块，所以需要知道 $g(d)$ 的一个区间的和，这个是可以快速计算的；而还需要知道 $S(\lfloor\frac nd\rfloor)$ 的值，可以递归下去求解。

然后如果直接跑这个东西，可以证明复杂度是 $O(n^{\frac 34})$ 的。而由于我们会线性筛，所以考虑预处理前 $O(n^{\frac 23})$ 的答案，这样递归就可以做到 $O(n^{\frac23})$ 的。

那么 $\mu$ 的部分就可以自己推导一下，这个是更简单的。

同时上面数学部分的推导过程是可以用狄利克雷生成函数代替的，但是作者不太会生成函数，所以就不写了。
## 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
	int f=1,re=0;
	char ch=getchar();
	while(!isdigit(ch)){ if(ch=='-') f=-1; ch=getchar();}
	while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^'0'),ch=getchar();
	return re*f;
}
const int N=5e6;
int prime[N],cnt,phi[N+5],mu[N+5];
bool fg[N+5];
unordered_map<int,int>ans_phi,ans_mu;
void init()
{
	mu[1]=phi[1]=1;
	for(int i=2;i<=N;i++)
	{
		if(!fg[i])
		{
			prime[++cnt]=i;
			mu[i]=-1;
			phi[i]=i-1; 
		}
		for(int j=1;j<=cnt&&i*prime[j]<=N;j++)
		{
			fg[i*prime[j]]=1;
			if(i%prime[j]==0)
			{
				phi[i*prime[j]]=phi[i]*prime[j];
				break;
			}
			else
			{
				phi[i*prime[j]]=phi[i]*phi[prime[j]];
				mu[i*prime[j]]=-mu[i];
			}
		}
	}
	for(int i=1;i<=N;i++) mu[i]+=mu[i-1],phi[i]+=phi[i-1];
}
int get_mu(int n)
{
	if(n<=N) return mu[n];
	if(ans_mu[n]) return ans_mu[n];
	int ans=1;
	for(int l=2,r;l<=n;l=r+1)
	{
		r=n/(n/l);
		ans-=(r-l+1)*get_mu(n/l);
	}
	ans_mu[n]=ans;
	return ans;
}
int get_phi(int n)
{
	if(n<=N) return phi[n];
	if(ans_phi[n]) return ans_phi[n];
	int ans=(n+1)*n/2;
	for(int l=2,r;l<=n;l=r+1)
	{
		r=n/(n/l);
		ans-=(r-l+1)*get_phi(n/l);
	}
	ans_phi[n]=ans;
	return ans;
}
void work()
{
	int n=read();
	cout<<get_phi(n)<<' '<<get_mu(n)<<'\n';
}
signed main()
{
#if __MY_TEST__
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	init();
	int t=read();
	while(t--) work();
}
```
