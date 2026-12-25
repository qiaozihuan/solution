感觉我的做法比较 unique，机房&题解区都没有和我一样的。~~但它真的很简洁啊！~~

### Solution

注意到合并石子的时候，第 $i$ 堆和第 $j$ 堆（$i \ne j$）必然在某一时刻被合并到同一堆里去，并产生 $a_i \times a_j$ 的贡献。所以不论如何操作，最后的总代价都是 $\displaystyle f(a_1,a_2,\cdots,a_n)=\sum_{1 \le i < j \le n}{a_i a_j}$。

转为求 $\displaystyle \sum_{\sum a_i=S}{\sum_{1 \le i < j \le n}{a_i a_j}}$。考虑把每对 $(i,j)$ 贡献拆开计算，而每对 $(i,j)$ 又是等价的，所以只需要计算其中一对，最终再将答案乘上 $\displaystyle \binom{n}{2}$ 就好了。

对于一对 $(i,j)$，枚举 $a_i+a_j$ 的值，得出其贡献为：

$$
\sum_{i=2}^{S-n+2} \left(\sum_{j=1}^{i-1}j(i-j)\right) \binom{S-i-1}{n-3}
$$

先化简中间那一堆：

$$
\begin{aligned}
\sum_{j=1}^{i-1}j(i-j) &= i\sum_{j=1}^{i-1}j - \sum_{j=1}^{i-1}j^2\\
&= i \times \frac{i(i-1)}{2} - \frac{i(i-1)(2i-1)}{6}\\
&= \frac{i(i-1)(i+1)}{6}\\
&= \binom{i+1}{3}
\end{aligned}
$$

代入原式：

$$
\begin{aligned}
\sum_{i=2}^{S-n+2} \left(\sum_{j=1}^{i-1}j(i-j)\right) \binom{S-i-1}{n-3} &= \sum_{i=2}^{S-n+2} \binom{i+1}{3} \binom{S-i-1}{n-3}\\
&= \sum_{i=3}^{S-n+3} \binom{i}{3} \binom{S-i}{n-3}
\end{aligned}
$$

这玩意的组合意义是：$i$ 个中选 $3$ 个的方案数乘上 $S-i$ 个中选 $n-3$ 个的方案数。

相当于先往 $S$ 个球中间某个位置插一个挡板，再从挡板左边选 $3$ 个，右边选 $n-3$ 个。

然后把挡板也视作一个球，就变成了从 $S+1$ 个球中选 $n+1$ 个，其中第四个球就是原先的挡板。

所以一对 $(i,j)$ 的贡献是：

$$
\sum_{i=3}^{S-n+3} \binom{i}{3} \binom{S-i}{n-3} = \binom{S+1}{n+1}
$$

总贡献（答案）是：

$$
\binom{n}{2} \binom{S+1}{n+1}
$$

这个东西就可以直接 $\mathcal{O}(n)$ 算了。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll _=1e6+5,M=998244353;
ll N,n,m,s,a[_],i;
inline void P(){
	cin>>n>>m;
	for(s=1,i=n+1;i;i--)(s*=m-i+2)%=M;
	cout<<n*(n-1)/2%M*a[n+1]%M*s%M<<'\n';
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	for(a[1]=1,i=2;i<_;i++)a[i]=(M-M/i)*a[M%i]%M;
	for(i=2;i<_;i++)(a[i]*=a[i-1])%=M;
	cin>>N;while(N--)P();
}
```
