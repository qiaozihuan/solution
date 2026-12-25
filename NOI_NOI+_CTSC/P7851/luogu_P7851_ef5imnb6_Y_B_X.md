[原题链接](https://www.luogu.com.cn/problem/P7851)

> 题意：设 $a_i$ 为满足 $0<i-j\leq\left\lfloor\dfrac{a_j-1}{k}\right\rfloor$ 的 $j$ 中 $i-j$ 的最小值，$a_0=+\infty$，求 $a_n$。\
>  $n\leq 1\times10^{18},k\leq 1\times 10^6$。

妙妙题，太好玩了~

首先，$k=1$ 时容易发现答案是 $\operatorname{lowbit}(n)$，不过也没啥大用；$O(n)$ 的话可以用单调栈，不过也没啥大用。

打表，找点一般性的，可以发现“显眼包”们总是那些 $a_i=i$ 的，自其之后总会拼上去一段前缀。

我们仔细思考一下那些前缀是怎么来的，首先倘若下标 $\leq\left\lfloor\dfrac{i-1}{k}\right\rfloor$，那肯定是在里面的。但倘若这之前还有一个高高的，高高的就会再巴拉几个小跟班进来。

我们再好好看看“高高的”的“小跟班”究竟是什么，其实就是 $\left\lfloor\dfrac{i-1}{k}\right\rfloor$ 之前的，最大 $a_j=j$ 的后面一串点，以下一个 $a_{j'}=j'$ 为界。

那我们再回看对当前的 $i$，我们已经找到了后面该拼上的一段前缀，拼完后的下一位呢？那就必将又是一个 $a_{i'}=i'$ 的位置了。

所以我们这样一直弄下去（$j$ 是单调的，可以用双指针维护）就可以不断找出来所有 $a_i=i$ 的 $i$，一直捣到比 $n$ 大为止。复杂度对吗？算算，每个 $i$ 大约增长了 $i/k$，所以复杂度是 $O\left(\log_{1+\frac{1}{k}}n\right)$ 的。

这真对吗？ $\dfrac{\ln n}{\ln\left(1+\frac{1}{k}\right)}$ 中 $\ln\left(1+\frac{1}{k}\right)$ 几乎就是 $\dfrac{1}{k}$，于是复杂度就是可接受的 $O(k\ln n)$。

还有我们最终要算 $a_n$，这可以每次将 $n$ 减去 $n$ 前最大的满足 $a_i=i$ 的 $i$，转成前面前缀中的子问题，就做完了（如果你想，这部分可以二分做到 $O(\log_{k}n\times \log_2\left(k\ln n\right))$，不过我懒，直接 $O(k\ln n)$ 依次扫了）。

极简代码：（嘿，自己写完发现与市面上的如出一辙）

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=3e7+10;
ll n,a[N];int k,cnt;
int main(){
	cin>>n>>k;ll i,x,j;
	if(k==1)cout<<(n&(-n)),exit(0);
	for(i=1;i<=k;++i)a[i]=i;
	j=0;cnt=k;
	while(i<=n){
		x=(i-1)/k;
		while(a[j+1]<=x)++j;
		a[++cnt]=i;
		i+=a[j+1];
	}
	for(j=cnt;j;--j)if(a[j]<=n){
		n-=a[j];
		if(!n)cout<<a[j],exit(0);
	}
}
```

后记：这题其实是三年前大神 $\color{gold}\text{\_LHF\_}$ 推给我的，算是了结了一个心愿。
