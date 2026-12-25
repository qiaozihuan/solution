依旧推柿子题。

注意到，从根开始的左链，包含的节点恰好是所有前缀最大值。

那求左链森林的步骤就是，每次抽掉所有前缀最大值，把剩下的序列划分成若干个连续区间，做子问题。

假设 $x<y$，如果 $x$ 和 $y$ 在同一条左链上，则存在一个区间 $[L,r]$，使得该区间可以被遍历到，且 $x$ 和 $y$ 在这个区间内都是前缀最大值。

根据以上条件，分两种情况讨论：

- $[L,r]=[1,n]$，也就是 $x,y$ 就是原序列前缀最大值。
- $L>1$，令 $l=L-1$，则 $l$ 是 dfs 过程中 $[L,r]$ 上一级区间的前缀最大值。此时必然满足 $p_l>p_y>p_x$。

如果 $x,y$ 节点对应区间的 $l$ 相同，则 $r$ 必然也相同。所以枚举 $l$ 的位置就可以了。

考虑怎么计算答案，还是按上面两种情况：

- 第一种情况：位置 $x$ 作为前缀最大值的概率为 $\frac{1}{x}$；位置 $y$ 的概率为 $\frac{1}{y}$。故方案数为 $\frac{n!}{xy}$。
- 第二种情况：枚举 $l$ 作为上一级区间的前缀最大值位置（当前区间从 $l+1$ 开始），位置 $x$ 作为前缀最大值的概率为 $\frac{1}{x-l}$；位置 $y$ 的概率为 $\frac{1}{y-l}$；满足 $p_l>p_y$ 的概率为 $\frac{1}{y-l+1}$。故方案数为 $\frac{n!}{(x-l)(y-l)(y-l+1)}$。

综上所述：

$$Ans=n!\left(\frac{1}{xy}+\sum_{l=1}^{x-1}\frac{1}{(x-l)(y-l)(y-l+1)}\right)$$

但在这个数据范围下，直接暴力求这个玩意是过不了的。问题在怎么快速求这个东西

$$\sum_{l=1}^{x-1}\frac{1}{(x-l)(y-l)(y-l+1)}$$

答案肯定与 $y-x$ 和 $x-l$ 强相关，而跟这三个点的具体位置没有关系。所以令 $p=y-x,q=x-l$，则这个式子

$$=\sum_{q=1}^{x-1}\frac{1}{q(p+q)(p+q+1)}$$

这样就省掉一个字母了。

根据高中数学数列求和的常见套路，考虑给分式求和裂项。

使用待定系数法

$$\begin{align*}
\frac{1}{q(p+q)(p+q+1)}&=\frac{A}{q}+\frac{B}{p+q}+\frac{C}{p+q+1}\\
1&=A(p+q)(p+q+1)+Bq(p+q+1)+Cq(p+q)\\
&=Aq^2+A(2p+1)q+A(p^2+p)+Bq^2+B(p+1)q+Cq^2+Cpq\\
&=(A+B+C)q^2+(A(2p+1)+B(p+1)+Cp)q+Ap(p+1)
\end{align*}$$

注意这里 $q$ 是变量，而 $p$ 是固定的。可以构造方程组

$$\begin{cases}
A+B+C=0\\
A(2p+1)+B(p+1)+Cp=0\\
Ap(p+1)=1
\end{cases}$$

解得

$$A=\frac{1}{p(p+1)},B=-\frac{1}{p},C=\frac{1}{p+1}$$

所以，求和式子

$$=\sum_{q=1}^{x-1}\frac{1}{p(p+1)q}-\frac{1}{p(p+q)}+\frac{1}{(p+1)(p+q+1)}$$

注意到 $p(p+1)q,p(p+q),(p+1)(p+q+1)$ 这三个多项式的 $q$ 的次数均为 $1$，可以引入调和级数前缀和来解决这个问题。

令 $F_i$ 表示调和级数前缀和，即 $F_i=\sum\limits_{j=1}^i\frac{1}{j}$。则求和式子

$$=\frac{F_{x-1}}{p(p+1)}-\frac{F_{y-1}-F_p}{p}+\frac{F_y-F_{p+1}}{p+1}$$

这个预处理一下 $F$ 数组，就可以做到 $\Theta(\log P)$ 查询了。

要特判 $x=y$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=5e6+5;
int M;
namespace math{
    int fac[N],ifac[N],inv[N],f[N];
    int qpow(int a,int b){
        int x=a,rs=1;
        while (b){
            if (b&1) rs=rs*x%M;
            b>>=1,x=x*x%M;
        }
        return rs;
    }
    void init(){
        fac[0]=ifac[0]=fac[1]=ifac[1]=1;
        inv[1]=f[1]=1;
        fo(i,2,N-1){
            inv[i]=((-(M/i)*inv[M%i])%M+M)%M;
            f[i]=(f[i-1]+inv[i])%M;
            fac[i]=fac[i-1]*i%M;
            ifac[i]=ifac[i-1]*inv[i]%M;
        }
    }
}
using namespace math;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin>>T>>M;
    init();
    while (T--){
        int n,x,y;
        cin>>n>>x>>y;
        if (x==y)
            cout<<fac[n]<<'\n';
        else{
            if (x>y)
                swap(x,y);
            int d=y-x;
            cout<<fac[n]*(inv[x]*inv[y]%M+f[x-1]*inv[d]%M*inv[d+1]%M
                    -(f[y-1]-f[d]+M)*inv[d]%M+(f[y]-f[d+1]+M)*inv[d+1]%M+M)%M<<'\n';
        }
    }
    return 0;
}
```
