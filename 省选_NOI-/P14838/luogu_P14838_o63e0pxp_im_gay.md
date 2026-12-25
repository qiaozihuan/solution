构造题。为什么我只写了这一道喵。是不是平时根本不够努力喵。

---

首先注意到我们肯定希望对于任意相邻两项，和都是 $2^x(x \in \mathbb Z^+)$。然后 $\sum x$ 要是奇数。

证明一下对于 $n \equiv 0 \pmod 2$ 不太行。

> 我们不考虑 $m$ 则有 $n$ 组方程
>
> $$a_i+a_{i+1} = 2^{x_i}$$
>
> 相加奇数方程可以得到，
>
> $$\sum\limits_{i=1}^n a_i = 2^{x_1}+2^{x_3}+\cdots+2^{x_{n-1}}$$
>
> 相加偶数方程可以得到，
>
> $$\sum\limits_{i=1}^n a_i = 2^{x_2}+2^{x_3}+\cdots+2^{x_{n}}$$
>
> 发现两个式子相等。由 $\{x_{2i-1}\}$ 和 $\{x_{2i}\}$ 两个不交多重集和相等，得 $\sum x_i \equiv 0 \pmod 2$ 与题意不符。

---

有一个构造，就是把 $m$ 作为回文中心，然后往两边拓展。

> 以左侧为例，每回选择 $\min(2^x \mid 2^x \ge a_i)$，并使 $a_{i-1}:= 2^x - a_i$。

特别地，我们要处理一些情况：

+ 如果某个 $a_i = 2^x$，那后面无论如何也构造不出来了，则无解；
+ 如果某个 $a_i = 2^{2x}$，那后面直接一直 copy 这个 $a_i$ 就行。

这么构造的道理在于，$m$ 前后的贡献相同，乘起来会是一个 $2$ 的偶数次幂。而首尾是 $2^{2x}$ 则又满足 $2^{2x} \times 2 = 2^{2x+1}$ 是 $2$ 的奇数次幂，所以是可以的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

int T,n,m;

int next_pow2(int m){
    if(m<=0)return 1;
    m--;m|=m>>1;
    m|=m>>2;m|=m>>4;
    m|=m>>8;m|=m>>16;
    m|=m>>32;
    return m+1;
}

int f(int x){
	int ans=0;
	for(int i=0;i<=31;i++)
		if((1ll<<(2*i))<=x)ans=(1ll<<(2*i));
		else break;
	return ans;
}

int gets(int m){
	int ret=0;
	while(m&&m!=f(m)){
		m=next_pow2(m)-m;
		ret++;
	}
	if(!m)return 0x3f3f3f3f;
	return ret;
}

void solve(){
	cin>>n>>m;
	if(n%2==0)return void(cout<<"NO\n");
	if(gets(m)>(n-1)/2)cout<<"NO\n";
	else cout<<"YES\n";
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--)solve();
}
```
