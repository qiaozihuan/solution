:::info[题面]
设 $f(n)$ 为 $n$ 的数位和。

则不妨设 $g(n)$ 满足：

$$
g(n)=
\begin{cases}
n &n \le 9\\
g(f(n)) &n \ge 10 \\
\end{cases}
$$

你可以自定义一个正整数 $m(m\ge 35)$ 和长度为 $n(n\le 50)$ 的正整数序列 $a(a_i \le 10^{18})$。

交互库会回答你 $g(q^{a_i})$，其中 $q=p^k$，$k$ 给定，$p$ 是一个奇素数。

请你求出 $q^{a_i} \bmod (m \times a_i)$。
:::

这个题太牛了，以至于空想 1h 最后看题解发现结论全假了 \bx。

注意到 $g(n)=(n-1) \bmod 9 +1$。但这并没有什么用。

所以我们考虑特殊的数据范围 $n\le 50$ 和 $m \ge 35$，这启发我们去猜测关于 $a_i$ 和 $m$ 的值。

考虑令 $a_i =2^i$，$m=36$，此时题目所求为 $q^{2^i} \bmod (9 \times 2^{i+2})$。直接做不好做，考虑先拆开再用 $\operatorname{CRT}$ 合并。

不难发现 $2^{i+2}(i \ge 1)$ 的阶为 $2^i$ 所以有 $q^{2^i} \bmod 2^{i+2}=1$。$q\bmod 9$ 显然好求。

然后就做完了。

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
int res[63],pw[63],x,y;
inline int exgcd(int a,int b,int &x,int &y){
	if(!b){
		x=1,y=0;
		return a;
	}
	int d=exgcd(b,a%b,y,x);
	y-=(a/b)*x;
	return d;
}
signed main(){
	pw[0]=1;
	for(int i=1;i<=62;i++)pw[i]=pw[i-1]*2%9;
	int T;cin>>T;
	while(T--){
		int n,k;cin>>n>>k;
		for(int i=1;i<=n;i++){
			cout<<(1ll<<i)<<"\n";
			int r;cin>>r;
			int d=exgcd(pw[i+2],9,x,y);
			x=(x%9+9)%9;
			x=x*(r-1)%9;
			res[i]=1+(1ll<<i+2)*x;
		}
		puts("36");
		for(int i=1;i<=n;i++)cout<<res[i]<<" ";
		cout<<"\n";
	}
}
```
:::
