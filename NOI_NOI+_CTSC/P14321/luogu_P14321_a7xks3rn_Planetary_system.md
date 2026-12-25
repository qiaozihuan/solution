## 思路分析：
首先，操作 $1$ 不改变奇偶性，操作 $2$ 改变相邻 $2$ 各数的奇偶性。手模样例可以发现，当 $n\equiv1\pmod4$ 时，全都改为奇数；当 $n\equiv3\pmod4$ 时，全都改为偶数。

我们知道最后肯定是推出来一个式子，首先一共有 $A_n^{n}$ 即 $n!$ 种排列，那么大胆猜想式子种有一个 $n!$。那么剩下部分就是平均操作次数，记为 $\bar{x_n} $，找规律发现：

- $n\equiv1\pmod4$ 时，$\bar{x_1}=0$，$\bar{x_5}=2$，$\bar{x_9}=4$，发现 $\bar{x_n}=\frac{n-1}{2}$。
- $n\equiv3\pmod4$ 时，$\bar{x_3}=\frac{4}{3}$，$\bar{x_7}=\frac{16}{5}$，发现 $\bar{x_n}=\frac{(n+1)^2}{2\times(n+3)}$。

其实可以写成同一个为：
$$\bar{x_n}=2\times\frac{(\frac{n+1}{2})^2-(n\equiv1\pmod4)}{n+3}$$

最后答案再把 $n!$ 乘回去即可。
## AC Code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e7+5;
int f[N],v[N];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
    int T,p,n;cin>>T>>p;f[0]=v[1]=1;
    for(int i=1;i<N;++i)f[i]=f[i-1]*i%p;
    for(int i=2;i<N;++i)v[i]=(p-p/i)*v[p%i]%p;
	while(T--)cin>>n,cout<<2*f[n]*((n+1)*(n+1)/4%p-(n%4==1))%p*v[n+3]%p<<'\n';
	return 0;
}
```
完结撒花！！！
