## 前言

这是一篇严格 $O(n)$ 的题解（和 $a$ 的值域无关），也许是爆标了。目前最优解。

## 思路 1

对于区间 $[l,r]$，它的众数只可能是 $1$ 或者 $b_l$，证明不难，可以看看其它题解。

于是我们考虑 $[l,r]$ 答案为 $1$ 的条件。

因为 $b$ 数组是由 $a$ 数组生成的特殊性，我们把由同一个 $a_i$ 生成的数称为在一个块内。

首先处理 $l,r$ 在同一个块内的情况。不难发现此时的中位数一定是 $l$，所以我们对于每个 $a_i$ 要统计：

$$\sum_{j=1}^{a_i}j(a_i-j+1)$$

不难发现这是在 $a_i$ 个东西中可以重复地选 $3$ 个的方案数。即为 $\dbinom{a_i+2}{3}$。

再考虑不在一个块内的情况。假设 $l,r$ 在第 $i,j$ 个块中。

先注意 $a_l=1$ 的情况，可以特判，但是后面你会发现没必要，直接和 $a_l\ne 1$ 的情况计数是相同的。

那么可以发现，$1$ 在 $[l,r]$ 中总共出现了 $j-i$ 次，即在第 $i+1,i+2,\dots,j$ 个块中有出现。如果 $b_l$ 的出现次数想要超越 $1$，那么只有可能 $b_l$ 在 $i$ 到 $j$ 的每个块中都出现过。那么，就是要求 $\forall k\in(i,j),a_k\ge b_l$ 且 $r\ge b_l$。

于是我们便有一个 $O(n\sum a)$ 的做法：

枚举 $i,l$，然后从左往右依次判断，如果目前所有的 $a$ 都能够 $\ge b_l$，那么就加上 $b_l$ 的贡献，否则只有 $1$ 的贡献。

## code 1

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
const int mod=998244353;
int n,ans,a[N];
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		ans=(ans+1ll*a[i]*(a[i]+1)*(a[i]+2)/6ll%mod)%mod;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=a[i];j++){
			for(int k=i+1;k<=n;k++){
				if(a[k]<j){
					for(;k<=n;k++) ans=(ans+a[k])%mod;//从此只有 1 的贡献
					break;
				}
				ans=(ans+1ll*j*(a[k]-j+1)%mod)%mod;//b[l] 的贡献
				ans=(ans+j-1)%mod;//1 的贡献
			}
		}
	}
	printf("%d",ans);
	return 0;
}
```

## 思路 2

请确保您已经理解了上述简单算法。

现在我们要优化上述算法。

发现最大的瓶颈是需要枚举 $l$，也就是上述代码中的 $j$。但是，对于一些连续的 $l$，它们贡献的位置却是相同的。

例如 $3,4,5,1$ 这个例子，从 $3$ 内生成的 $2,3$，它们都能够在 $4,5$ 处有贡献，而因为 $1<2,3$，所以它们往后都没有贡献。

换句话说，记从 $i$ 块开始的总贡献为 $f_i$（不记 $l,r$ 都在块内的情况），令 $j$ 表示 $a_i$ 后第一个满足 $a_j<a_i$ 的位置（可以简单单调栈求出），那么从 $a_i$ 开始的贡献可以分为几个部分：

1. 从第 $i+1$ 到第 $j-1$ 处的贡献。这种情况下 $a_i$ 个数都能够有贡献，那么贡献就是：

$$\sum\limits_{num=1}^{a_i}\sum\limits_{p=i+1}^{j-1}num(a_p-num+1)+num-1$$

考虑算出这个东西。令 $s$ 为 $a$ 的前缀和，把括号拆开，就是：

$$
\begin{aligned}
&\sum_{num=1}^{a_i}num\sum_{p=i+1}^{j-1}a_p+\sum_{num=1}^{a_i}2num(j-i-1)-\sum_{num=1}^{a_i}num^2(j-i-1)-a_i(j-i-1)\\
=&\dfrac{a_i(a_i+1)}{2}(s_{j-1}-s_i)+a_i(a_i+1)(j-i-1)-\dfrac{a_i(a_i+1)(2a_i+1)}{6}(j-i-1)-a_i(j-i-1)
\end{aligned}
$$

可以 $O(1)$ 算。

2. $(a_j,a_i]$ 这部分的数在后续 $[j,n]$ 块内的贡献。

很明显就是 $(s_n-s_{j-1})(a_i-a_j)$。

3. $[1,a_j]$ 这部分的数在 $j$ 位置的贡献。

可以和第一部分类似推出式子是：

$$\dfrac{a_j(a_j+1)}{2}a_j+a_j(a_j+1)-\dfrac{a_j(a_j+1)(2a_j+1)}{6}-a_j$$

4. $[1,a_j]$ 这部分的数在后续 $(j,n]$ 块内的贡献。

神奇地发现就是 $f_j$。

于是把所有 $f$ 加起来就做完了。

## code 2

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
const int mod=998244353;
int n,x,y,ans,top,a[N],s[N],f[N],sum[N];
int slv1(int n){
	return n*(n+1)/2%mod;
}
int slv2(int n){
	return n*(n+1)*(2*n+1)/6%mod;
}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		sum[i]=(sum[i-1]+a[i])%mod;
		ans=(ans+a[i]*(a[i]+1)*(a[i]+2)/6%mod)%mod;
	}
	s[0]=n+1;
	for(int i=n;i>=1;i--){
		while(top&&a[s[top]]>=a[i]) top--;
		f[i]=f[s[top]];//第四种情况
		x=slv1(a[i]);
		y=slv2(a[i]);
		f[i]=(f[i]+(sum[s[top]-1]-sum[i]+mod)*x%mod)%mod;//第一种情况
		f[i]=(f[i]-(s[top]-1-i)*y%mod+mod)%mod;
		f[i]=(f[i]+2*(s[top]-1-i)*x%mod)%mod;
		f[i]=(f[i]-(s[top]-1-i)*a[i]%mod+mod)%mod;
		f[i]=(f[i]+(sum[n]-sum[s[top]-1]+mod)*(a[i]-a[s[top]])%mod)%mod;//第二种情况
		x=slv1(a[s[top]]);
		y=slv2(a[s[top]]);
		f[i]=(f[i]+x*a[s[top]]%mod)%mod;//第三种情况
		f[i]=(f[i]-y+mod)%mod;
		f[i]=(f[i]+2*x)%mod;
		f[i]=(f[i]-a[s[top]]+mod)%mod;
		ans=(ans+f[i])%mod; 
		s[++top]=i;
	}
	printf("%lld",ans);
	return 0;
}
```
