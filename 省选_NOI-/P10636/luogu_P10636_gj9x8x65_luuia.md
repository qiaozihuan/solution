### Solution

如果三个点在同一条横线上，那么问题就等价于在 $m$ 个点内取三个点的方案数，因为总共有 $n$ 条横线，所以 $\operatorname{ans} = n \times C_m^3$。同理，如果三个点在同一条竖线上，$\operatorname{ans} = m \times C_n^3$。

如果三个点位于一条斜线上，我们根据对称性，可以只考虑 $k > 0$ 的直线，$k < 0$ 的部分应该和前面 $k>0$ 部分的贡献相同，最后把答案乘 $2$ 即可。

不妨设 $k>0,x_a<x_b<x_c$，我们枚举 $A$ 和 $C$ 的横纵坐标差 $i,j$，参考 [P1447](https://www.luogu.com.cn/problem/P1447) 这道题，得到线段 $AC$ 的整点数除了 $A,C$ 以外有 $\gcd(i,j) - 1$ 个，而不同的 $A,C$ 总共有 $(n-i)(m-j)$ 个，根据乘法原理，我们得到这种情况下答案的式子：

$$\operatorname{ans} = \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)(\gcd(i,j)-1)$$

开始推式子。

$$
\begin{aligned}
\operatorname{ans} &= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)(\gcd(i,j)-1) \\

&= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j) - \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j) \\

&= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j) - \sum_{i=0}^{n-1}\sum_{j=0}^{m-1}i \times j \\

&= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j) - \sum_{i=0}^{n-1}i \times \sum_{j=0}^{m-1} j \\

&= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j) - \frac{nm(n-1)(m-1)}{4}\\
\end{aligned}
$$

我们对于前面的式子，考虑莫比乌斯反演或者欧拉反演。

欧拉反演的核心式子是 $\sum_{d \mid n}\varphi(d) = n$，即 $\varphi * 1 = \operatorname{id}$。

不妨设 $n<m$：

$$
\begin{aligned}
\operatorname{ans'} &= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j) \\

&= \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\sum_{d \mid \gcd(i,j)}\varphi(d) \\

&=  \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\sum_{d =1}^n \varphi(d)[d \mid i][d \mid j] \\

&=  \sum_{id=1}^n\sum_{jd=1}^m(n-id)(m-jd)\sum_{d =1}^n \varphi(d) \\

&=  \sum_{d =1}^n \varphi(d)\sum_{i=1}^{\lfloor\frac{n}{d} \rfloor}\sum_{j=1}^{\lfloor\frac{m}{d} \rfloor}(n-id)(m-jd) \\

&=  \sum_{d =1}^n \varphi(d)(n\lfloor\frac{n}{d} \rfloor-d \times \frac{(\lfloor\frac{n}{d} \rfloor)(\lfloor\frac{n}{d} \rfloor+1)}{2})     (m\lfloor\frac{m}{d} \rfloor-d \times \frac{(\lfloor\frac{m}{d} \rfloor)(\lfloor\frac{m}{d} \rfloor+1)}{2}) \\
\end{aligned}
$$

现在可以线性筛出 $\varphi(i)$，然后 $O(n)$ 计算，已经可以通过本题。

复杂度更优的解法是把上面的括号拆开，然后用杜教筛筛出 $f(d) = d^{\,k}\varphi(d),k = 0,1,2$ 的前缀和再整除分块即可做到 $O(n^{\frac{2}{3}})$。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;

long long read()
{
    long long s = 0,w = 1;
    char ch = getchar();
    while(ch < '0' || ch > '9')
    {
        if(ch == '-') w = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9')
    {
        s = (s << 1) + (s << 3) + (ch ^ 48);
        ch = getchar();
    }
    return s * w;
}

void write(long long a)
{
    if(a > 9) write(a / 10);
    putchar(a % 10 + '0');
}

const int N = 1e5 + 10,p = 1e9 + 7;
long long n,m,cnt,ans,prime[N],phi[N];

void euler() 
{
	phi[1] = 1;
	for(int i = 2;i <= n;i++) 
    {
		if(!phi[i]) prime[++cnt] = i,phi[i] = i - 1;
		for(int j = 1;j <= cnt && i * prime[j] <= n;j++) 
        {
			if (!(i % prime[j])) 
            {
				phi[i * prime[j]] = phi[i] * prime[j];
				break;
			}
			else phi[i * prime[j]] = phi[i] * phi[prime[j]];
		}
	}
}

long long S1(long long x){return x * (x + 1) / 2 % p;}

long long S2(long long x){return x * (x - 1) * (x - 2) / 6 % p;}

int main()
{
    // freopen("input.in","r",stdin);
    n = read(),m = read(),euler();
    if(n > m) swap(n,m);
    for(int i = 1;i <= n;i++)
    {
        ans += phi[i] * (n * (n / i) % p - i * S1(n / i) % p) * (m * (m / i) % p - i * S1(m / i) % p);
        ans = (ans % p + p) % p;
    }
    ans -= S1(n - 1) * S1(m - 1) % p,ans = (ans % p + p) % p;
    ans = ans * 2 % p,ans += (S2(n) * m + S2(m) * n),ans %= p;
    cout << (ans % p + p) % p << endl;
    return 0;
}
```
