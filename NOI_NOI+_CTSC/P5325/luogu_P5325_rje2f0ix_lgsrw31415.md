# 题意

给出一个积性函数，它在质数的幂处的取值为 $f(x)=x(x-1)$，求这个积性函数的前缀和。

# min-25筛

这个算法为什么叫 min-25 筛呢？是因为它是一个叫 min-25 的人发明出来的。

min-25 筛和杜教筛拥有相同的功能，但是 min-25 有更广泛的应用场景，只需要满足以下条件即可应用：

- 1.该函数为积性函数。
- 2.该函数在质数的幂处的取值可以快速计算。
- 3.该函数在质数处的取值可以表示为一个低阶多项式。

## 原理

约定：

所有名为 $p$ 的变量皆表示质数。

$p_k$ 表示第 $k$ 小的质数。

$F_{prime}(n)$ 表示小于等于 n 的所有质数的函数值之和。

$S(n,k)$ 表示小于等于 $n$ 且最小质因数大于等于 $p_k$ 的所有数的函数值之和。

现在我们能够发现我们要求的就是 $S(n,1)+f(1)$，因此我们只需要算出 $S(n,1)$ 就可以了。

枚举每个数的最小质因数及其次数，我们可以得到以下递推式：

$S(n,k)=\sum\limits_{\substack{i\ge k \\ p_{i}^{2}\le n}}\sum\limits_{\substack{c\ge 1 \\ p_{i}^{c}\le n}}f(p_{i}^{c})\Big([c>1]+S(\lfloor \frac{n}{p_{i}^{c}} \rfloor,i+1)\Big)+F_{prime}(n)-F_{prime}(p_{k-1})$

相信很多人看到这里都已经懵了，因为我也是这样的，不过没关系，我们可以一层层拆解。

首先，我们把 $S(n,k)$ 计算的所有数分成三种：

- 大于等于 $p_k$ 的质数，这一部分对应着 $F_{prime}(n)-F_{prime}(p_{k-1})$。
- 大于等于 $p_k$ 的质数的幂，这一部分对应着 $\sum\limits_{\substack{i\ge k \\ p_{i}^{2}\le n}}\sum\limits_{\substack{c\ge 1 \\ p_{i}^{c}\le n}}f(p_{i}^{c})[c>1]$，由于幂次为 $1$ 的是质数，已经计算过了，所以这里只计算幂次大于 $1$ 的。
- 含有超过两种质因子的数，这一部分对应着 $\sum\limits_{\substack{i\ge k \\ p_{i}^{2}\le n}}\sum\limits_{\substack{c\ge 1 \\ p_{i}^{c}\le n}}f(p_{i}^{c})S(\lfloor \frac{n}{p_{i}^{c}} \rfloor,i+1)$，设这种数的最小质因数为 $p_i$，次数为 $c$，可以表示为 $p_{i}^{c}q$，其中 $q$ 为最小质因数大于等于 $p_{i+1}$ 且小于 $\lfloor \frac{n}{p_{i}^{c}} \rfloor$ 的数，且所有满足这种条件的数会且仅会计算一次，因此，这些 $q$ 的函数和就为 $S(\lfloor \frac{n}{p_{i}^{c}} \rfloor,i+1)$，由积性函数的性质，所有含有超过两种质因子的数的函数和就为 $f(p_{i}^{c})S(\lfloor \frac{n}{p_{i}^{c}} \rfloor,i+1)$。

然后再来解释为什么是 $p_{i}^{2}\le n$ 而不是 $p_i\le n$，容易发现，如果 $p_{i}^{2}> n$，我们枚举的幂次 $c$ 最多取到 $1$，并且 $\lfloor \frac{n}{p_i} \rfloor < p_i$，此时计算的就是 $S(\lfloor \frac{n}{p_i} \rfloor,i+1)$，但是这种情况下 $S(\lfloor \frac{n}{p_i} \rfloor,i+1)$ 是没有意义的，因为不可能有数小于 $p_i$ 且最小质因数大于等于 $p_{i+1}$。

这样做有一个好处就是约束 $k$，使得 $p_{k}^{2}\le n$，否则状态数就会爆炸。

同样的道理，可以发现在当 $p_{i}^{c}\le n$ 而 $p_{i}^{c+1}> n$ 时，$S(\lfloor \frac{n}{p_{i}^{c}} \rfloor,i+1)$ 也是没有意义的，因此我们可以将上式再次变换成：

$S(n,k)=\sum\limits_{\substack{i\ge k \\ p_{i}^{2}\le n}}\sum\limits_{\substack{c\ge 1 \\ p_{i}^{c+1}\le n}}\Big[f(p_{i}^{c})S(\lfloor \frac{n}{p_{i}^{c}} \rfloor,i+1)+f(p_{i}^{c+1})\Big]+F_{prime}(n)-F_{prime}(p_{k-1})$

我们发现这是一个递推式，于是我们可以递归求解，边界条件为当 $p_{k}^{2}>n$ 时 $S(n,k)=0$。

然而，我们还发现一个问题，就是我们还没有求出 $F_{prime}(\lfloor \frac{n}{c} \rfloor)$ 和 $F_{prime}(p_k)$，其中 $F_{prime}(p_k)$ 很好算，由于 $p_{k}^{2}\le n$，直接线性筛求出小于等于 $\sqrt{n}$ 的质数后直接求就行了，重心转移到如何求 $F_{prime}(\lfloor \frac{n}{c} \rfloor)$ 上。

由于这个积性函数在质数处是一个多项式，因此可以拆成几个形如 $f(x)=x^k$ 的函数求解，最后再加起来就可以了。

于是我们设有一个在质数处与积性函数 $f(p)=p^k$ 取值相同的完全积性函数 $g(x)=x^k$，这个函数的 $F_{prime}(\lfloor \frac{n}{c} \rfloor)$ 与积性函数 $f(p)=p^k$ 的相同。

然后我们继续设状态 $G(n,k)$ 表示埃氏筛第 $k$ 轮后剩下的小于等于 $n$ 的数的函数和，这样，$G(n,\pi(\sqrt{n}))$ 就是答案，$\pi(n)$ 表示小于等于 $n$ 的质数个数，接近于 $\frac{n}{\ln n}$。

考虑埃氏筛第 $k$ 轮会筛掉哪些数，很明显，就是最小质因数恰好等于 $p_k$ 的合数，将这些数除以 $p_k$，得到的就是小于等于 $\lfloor \frac{n}{p_i} \rfloor$ 且最小质因数大于等于 $p_k$ 的所有数，且不重不漏，这部分数就等于 $G(\lfloor \frac{n}{p_i} \rfloor,k-1)-G(p_{k-1},k-1)$，这样就能写出递推式了：

$G(n,k)=G(n,k-1)-g(p_k)\Big[G(\lfloor \frac{n}{p_i} \rfloor,k-1)-G(p_{k-1},k-1)\Big]$

边界条件为 $G(n,0)=\sum\limits_{i=2}^{n}i^k$，用伯努利数算一算就行了。

很妙的是，我们发现在计算 $G(n,\sqrt{n})$ 的时候会顺便把 $G(\lfloor \frac{n}{c} \rfloor,\sqrt{\lfloor \frac{n}{c} \rfloor})$ 也计算了，这样我们只需要算一次就可以了。

## 时间复杂度

时间复杂度把状态数表示出来用积分算一算就可以了，这里就不说了，具体参见 [oi-wiki](https://oi-wiki.org/math/number-theory/min-25/#%E5%A4%8D%E6%9D%82%E5%BA%A6%E5%88%86%E6%9E%90)。

## 代码实现

出乎意料的简洁。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5,mod=1e9+7,inv_6=(mod+1)/6;//inv_6=1/6(mod mod)
int n,sq,m;//sq=sqrt(n),m=离散化点数
bool vis[N];//素数筛标记
int cnt,p[N],sum1[N],sum2[N],g1[N],g2[N],w[N],id1[N],id2[N];
//cnt=素数个数，p[]=素数表，sum1[i]=前i个素数的和，sum2[i]=前i个素数平方和
//g1[j]=S(w[j])的素数一次项部分，g2[j]=S(w[j])的素数平方项部分
//w[j]=第j个n/x值，id1/2[]=离散化映射
int add(int a,int b){return (a+b>=mod)?a+b-mod:a+b;}//模加
int del(int a,int b){return (a>=b)?a-b:a-b+mod;}//模减
void init(){//线性筛预处理素数
	for(int i=2;i<=sq;i++)
	{
		if(!vis[i])p[++cnt]=i;
		for(int j=1;j<=cnt&&i*p[j]<=sq;j++)
		{
			vis[i*p[j]]=true;
			if(i%p[j]==0)break;
		}
	}
	for(int i=1;i<=cnt;i++)//计算素数前缀和
	{
		sum1[i]=add(sum1[i-1],p[i]);//素数一次和
		sum2[i]=add(sum2[i-1],p[i]*p[i]%mod);//素数平方和
	}
}
int id(int x){return x<=sq?id1[x]:id2[n/x];}//离散化坐标
int f(int x){return x*del(x,1)%mod;}//f(p^k)的值
int sum(int x,int k){
	if(p[k]>x)return 0;//递归边界
	int ans=del(del(g2[id(x)],g1[id(x)]),del(sum2[k-1],sum1[k-1]));//质数部分贡献
	for(int i=k;p[i]*p[i]<=x&&i<=cnt;i++)//枚举最小质因子p[i]
		for(int pw=p[i];pw*p[i]<=x;pw*=p[i])//枚举质因子幂次
			ans=add(ans,add(f(pw%mod)*sum(x/pw,i+1)%mod,f(pw*p[i]%mod)));//递归计算
	return ans;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	sq=sqrt(n);
	init();
	for(int l=1;l<=n;l=(n/(n/l))+1)
	{
		w[++m]=n/l;//w[m]=n/x
		int wm=w[m]%mod;//取模
		//计算G(n/c,0)
		g1[m]=del((wm*(wm+1)/2)%mod,1);
		g2[m]=del(wm*(wm+1)%mod*(2*wm%mod+1)%mod*inv_6%mod,1);
		if(w[m]<=sq)id1[w[m]]=m;//离散化
		else id2[n/w[m]]=m;
	}
	for(int i=1;i<=cnt;i++)//枚举素数p[i]
		for(int j=1;j<=m&&p[i]*p[i]<=w[j];j++)//枚举所有n/c
		{
			g1[j]=del(g1[j],del(g1[id(w[j]/p[i])],sum1[i-1])*p[i]%mod);
			g2[j]=del(g2[j],del(g2[id(w[j]/p[i])],sum2[i-1])*p[i]%mod*p[i]%mod);
		}
	cout<<add(sum(n,1),1);//记得加上f(1) 
	return 0;
}
```
