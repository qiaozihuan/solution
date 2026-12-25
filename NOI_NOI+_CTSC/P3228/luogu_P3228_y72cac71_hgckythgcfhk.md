考虑这 $k$ 天的差分数组 $a$，定义第 $0$ 天的价格必须为 $0$，问题转化为：求和不超过 $n$ 的数组 $a$，使得 $\forall i \in [2,k]$，$a_i \le m$ 的方案数。

注意到 $m \times (k-1)<n$，也就是说，即使后面 $k-1$ 个数都取到上界，也一定有解。

一个显然的想法是若后面都能取到上界，$a_1 \le n-m \times (k-1)$，由于正整数，设 $t=n-m \times (k-1)$ 显然这部分的答案是 $t\times m^{k-1}$，很快，我们会发现 $a_1>t$ 但后面很小也是合法解，这样会算漏，考虑计算其他的解，发现很容易算重，也许能算，但我太菜了，不会算。

基于这个想法，我们手动数一下 $a_1>t$ 的情况，显然合法的解后面 $k-1$ 个数的和不超过 $n-a_1$，从 $t+1$ 到 $n-k+1$ 枚举 $a_1$ 设 $i=a_1-t$，$cnt(i)$ 表示 后面和为 $i$ 的每个元素都不超过 $m$ 数组个数，发现每个 $i$ 的贡献为 $\sum_{j=0}^{j \le i} cnt(n-j)$ 计算每个 $cnt(i)$ 的贡献，发现并不是很好算，考虑把 $a_1 \le t$ 的情况并入，即直接计算所有情况的方案数，从 $1$ 到 $n$ 枚举 $a_1$，答案为 $\sum_{i=n-k+1}^{i \le n-1} cnt(i) \times (n-i)$。

这里 $n-i$ 表示 $a_1$，正确性显然，可以用组合意义证，因为对于每个和为 $i$ 的数组，$n-i$ 合法，比 $n-i$ 小肯定更合法，即，$a_1$ 可一为 $[1,n-i]$ 的任意数。

最后化简这个式子。

$\text{原式}=(n \times \sum cnt(i))-(\sum cnt(i) \times i)$

由于 $\sum cnt(i)$ 等价于 每个元素都不超过 $m$ 的数组个数，$\sum cnt(i) = m^{k-1}$。

$\text{原式}=n \times m^{k-1}-\sum {cnt(i)\times i}$

由于 $\sum {cnt(i)\times i}$ 的意义为和为 $i$ 的合法数组个数乘 $i$，显然等价于所有合法数组和的和。

我们可以把一个每个位置上界相同且确定，下界为 $0$ 的数组视为一个固定进制的整数。把所有数组进行一个变换使得数组中所有元素减 $1$，发现每个数的个数等于变换后的对应数的个数，则所有合法的数组的集合可以表示为 $0$ 到 $m^{k-2}-1$ 的 $m$ 进制整数的集合。

以 $2$ 进制为例，发现集合中 $0$ 和 $1$ 的个数相等，这个很好证明，因为每个元素按位取反后的结果一定在集合中，把每个元素和按位取反的结果划为一组，每一组里的 $0$ 和 $1$ 个数相等，每个元素可以不重不漏划分到一组，所以在 $2$ 进制下成立。

假设 $x$ 进制（$x \ge 2$）成立，则在 $x$ 进制下，设位数为 $y$，每个数的出现次数为 $x^{y-1} \times y \div x=x^{y-2}\times y$，$y$ 位的 $x+1$ 进制数的集合，每一位有是 $x$ 和不是两种情况，对于一个有 $z$ 个 $x$ 的数，对 $x$ 的贡献为 $z\times C_{y-1}^{z}\times x^{y-z-1}$ 所以 $x$ 的个数为 $\sum_{i=1}^{i\le y}{i\times C_{y-1}^{i}\times x^{y-i-1}}$，根据二项式定理，这个东西等于 $y\times (x+1)^{y-1}$，对于其他的数，考虑每一位上不为 $x$ 的取值，我们已经假设 $x$ 进制成立，所以其他数在无论 $z$ 取何值出现次数一定相等，易得出现次数也是 $y\times (x+1)^{y-1}$。

到这里，我们已经归纳的证出一个结论，所有合法数组每个数出现 $m^{k-2}\times (k-1)$ 次，故 $\sum {cnt(i)\times i}=(m^{k-2}\times (k-1))\times (\frac{m\times(m+1)}{2})$。

所以 $\text{原式}=n \times m^{k-1}-(m^{k-2}\times (k-1))\times (\frac{m\times(m+1)}{2})$。

这个式子也可以用其他的组合意义去理解，比如容斥和斯特林数，但我感觉直接这样理解更简单，因为这个方法没有用到高级的知识点，只需要硬推和熟悉位运算就能理解。

```
#include<bits/stdc++.h>
#define cit const register unsigned
#define open ios::sync_with_stdio(0),cin.tie(0),cout.tie(0)//,freopen("1.in","r",stdin),freopen("1.out","w",stdout)
#define int register unsigned
#define void inline void
using namespace std;constexpr unsigned N=1e5+1;
#define ll long long
unsigned ll p;
inline unsigned ll pw(int ll a,int ll b){int ll s=1;for(;b;b>>=1,a=a*a%p)b&1?s=s*a%p:0;return s;}
signed main(){open;int ll n,k,m;cin>>n>>k>>m>>p;cout<<(n%p*pw(m,k-1)%p+p-(pw(m,k-2)*1ll*(k-1)%p*((m*(m+1)>>1)%p)%p)%p)%p;}
```
