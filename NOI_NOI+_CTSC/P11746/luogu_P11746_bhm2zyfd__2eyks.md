依旧推柿子题。

博弈是假的，题意转化后是这样：

>有一个 $n\times m$ 大小的棋盘，求将每个格子黑白染色的方案，使得同色的行、列数之和为偶数。

先考虑 $\Theta(nm)$ 怎么做。

行、列数之和为偶数，这个条件比较难办。直接根据这个条件，枚举行数和列数，似乎不好容斥。

有一个神秘的转化：

假设行、列数之和为偶数的方案数为 $S_1$，奇数的方案数为 $S_2$，必然有 $S_1+S_2=2^{nm}$。如果我们知道 $S_1-S_2$ 的值，就可以得到 $S_1,S_2$ 的值了。

这个时候枚举行数 $i$ 和列数 $j$，钦定有至少 $i$ 行和 $j$ 列是同色的。这样容斥就比较好办了。需要考虑四种情况：

- $i,j>0$：此时这 $i$ 行、$j$ 列之间的颜色也相同。
- $i=0,j>0$：注意，此时这 $j$ 列之间的颜色是可以不同的，要单独讨论。
- $i>0,j=0$：类似第二种。
- $i=j=0$：~~这还要我讲吗~~。

令 $Ans_i$ 为第 $i$ 种情况的答案。显然 $Ans_4=2^{nm}$。

可以考虑先从第二种情况入手。

先求至少 $j$ 列同色的方案数。首先这 $j$ 列中每一列的颜色都有 $2$ 种选择，以及其余的每个格子各有 $2$ 种选择。还需要确定这 $j$ 列的位置。故方案数为 ${m\choose j}\cdot2^{j+(m-j)n}$。

而一个棋盘可能被重复计算多次。具体地，假设某个棋盘有恰好 $k$ 列同色，它的贡献应该是 $(-1)^k$，但实际上，它被计算的次数为 $\sum\limits_{j=1}^k{k\choose j}$。

考虑构造一个数列 $c$，使得 $\sum\limits_{j=1}^kc_j{k\choose j}=(-1)^k$。

不难从二项式定理的方向考虑，如果令 $c_j=(-2)^j$，则

$$(-1)^k=(1-2)^k=1+\sum_{j=1}^k(-2)^j{k\choose j}$$

这个多出来的常数项 $1$ 对应了 $i=j=0$ 的情况，直接扣掉。

所以这一部分的答案

$$Ans_2=\sum_{j=1}^m{m\choose j}(-2)^j2^{j+(m-j)n}=2^{nm}[(1-2^{2-n})^m-1]$$

~~其实没必要化简到最后那个式子~~。

同理，第三部分的答案

$$Ans_3=\sum_{i=1}^n{n\choose i}(-2)^i2^{i+(n-i)m}=2^{nm}[(1-2^{2-m})^n-1]$$

接下来是第一种情况了。

先求方案数，这 $i$ 行 $j$ 列的颜色必须是一样的，其余格子随便，所以是 ${n\choose i}{m\choose j}2^{(n-i)(m-j)+1}$。

容斥系数已经推过了，所以

$$Ans_1=\sum_{i=1}^n\sum_{j=1}^m{n\choose i}{m\choose j}(-2)^{i+j}2^{(n-i)(m-j)+1}$$

至此，$Ans_1+Ans_2+Ans_3+Ans_4=S_1-S_2$，我们得到了一个 $\Theta(nm)$ 的做法。

考虑优化，其实瓶颈只在于求 $Ans_1$，应对其化简

$$\begin{align*}
Ans_1&=\sum_{i=1}^n\sum_{j=1}^m{n\choose i}{m\choose j}(-2)^{i+j}2^{(n-i)(m-j)+1}\\
&=2\sum_{i=1}^n{n\choose i}(-2)^i\sum_{j=1}^m{m\choose j}(-2)^j2^{(n-i)(m-j)}\\
&=2\sum_{i=1}^n{n\choose i}(-2)^i\sum_{j=1}^m{m\choose j}(-2)^j(2^{n-i})^{m-j}\\
&=2\sum_{i=1}^n{n\choose i}(-2)^i[(2^{n-i}-2)^m-2^{(n-i)m}]
\end{align*}$$

至此，做到了 $\Theta(n)$ 求 $Ans_1$。

当然，要考虑快速幂复杂度，所以最终的复杂度是 $\Theta(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1e6+5,M=998244353,B=499122177;
namespace math{
    int fac[N],ifac[N],inv[N];
    int qpow(int a,int b){
        int x=a,rs=1;
        while (b){
            if (b&1)
                rs=rs*x%M;
            b>>=1,x=x*x%M;
        }
        return rs;
    }
    int C(int n,int m){
        if (n<0||m<0||n<m)
            return 0;
        return fac[n]*ifac[m]%M*ifac[n-m]%M;
    }
    void init(){
        fac[0]=ifac[0]=fac[1]=ifac[1]=1;
        inv[1]=1;
        fo(i,2,N-1){
            inv[i]=(M-M/i)*inv[M%i]%M;
            fac[i]=fac[i-1]*i%M;
            ifac[i]=ifac[i-1]*inv[i]%M;
        }
    }
}
using namespace math;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int T,n,m;
    cin>>T;
    init();
    while (T--){
        cin>>n>>m;
        if (!((n^m)&1)){
            cout<<"0\n";
            continue;
        }
        int rs=qpow(2,n*m)*(qpow((1-2*qpow(B,m-1)+M)%M,n)+qpow((1-2*qpow(B,n-1)+M)%M,m))%M*B%M;
        if (n>m)
            swap(n,m);
        fo(j,1,n)
            (rs+=C(n,j)*qpow(M-2,j)%M*(qpow((qpow(2,n-j)-2+M)%M,m)-qpow(2,(n-j)*m)+M)%M)%=M;
        cout<<rs<<'\n';
    }
    return 0;
}
```
