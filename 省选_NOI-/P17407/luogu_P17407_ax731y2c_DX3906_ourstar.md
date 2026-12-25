首先观察题目，发现两条引理。

$\operatorname{Lem}1.\forall i\in\big[1,\lfloor n/2\rfloor\big],a_i\in\big[1,\lfloor n/2\rfloor\big]\cup[n+1,m]$

::::info[证明]

由约束 $2,3$，这个是显然的。

::::

$\operatorname{Lem}2.\forall i\in\big[1,\lfloor n/2\rfloor\big],a_i<n\Rightarrow a_i=i$

::::info[证明]

由 $\operatorname{Lem1}$ 易得。

::::

可以发现，满足所有约束的序列会有一个形如 $1,2,3\dots$ 这样的连续的前缀（可以为空）。约束 $4$ 在这段前缀中是恒成立的，然后考虑把这一约束扩展到整个序列。于是可以继续挖掘出下面两条引理。

$\operatorname{Lem}3.a_i\notin[n+1,2n]$

::::info[证明]

考虑证明，使用反证法。假设 $\exists a_i\in[n+1,2n]$，那么设这个 $a_i=n+x$；$a_i\in\{a\}$，也就是 $n+x\in\{a\}$，那么由约束 $4$，有 $a_n+a_x\in\{a\}$。然而由约束 $1$，由 $a_n=\max\{a\}$，这与上述结论矛盾。于是得证。

::::

$\operatorname{Lem}4.a_i\notin[i+1,n]$

::::info[证明]

仍是反证法。当 $i\le\lfloor n/2\rfloor$ 时，由 $\operatorname{Lem}1$，这是成立的；考虑 $i>\lfloor n/2\rfloor$，设这样的满足 $a_i\in[i+1,n]$ 的最大的 $i$ 为 $x$，则有 $\lfloor n/2\rfloor<x<a_x\le n\le a_n$。

容易得到 $a_x-x<n-\lfloor n/2\rfloor$，即 $a_x-x\le \lfloor n/2\rfloor$。由 $x>\lfloor n/2\rfloor$ 和 $a_x-x<\lfloor n/2\rfloor$，有 $x>a_x-x$。

于是由约束 $1$，有 $a_{a_x-x}<a_x\le n$，又 $a_x-x\le\lfloor n/2\rfloor$，由 $\operatorname{Lem}2$，有 $a_{a_x-x}=a_x-x$。

那么 $a_x=(a_x-x)+x\in\{a\}$，由约束 $4$，有 $a_{a_x-x}+a_x\in\{a\}$。因为 $a_{a_x-x}=a_x-x$，可以得到 $2a_x-x\in\{a\}$。由传递性得 $2a_x-x\le\lfloor n/2\rfloor+n<2n$。

由 $\operatorname{Lem}3$，有 $2a_x-x\le n$。此时有 $2a_x-x>a_x$，也即前者是存在于序列中，且大于 $a_x$ 的一个数。由约束 $1$，这个数一定在 $a_x$ 后面，这和我们的假设矛盾，于是得证。

::::

于是所有约束变为，前面是一段值域上连续的前缀，后面都是 $[2n+1,m]$ 内的数。枚举一个分界点 $i$，区间 $[1,i]$ 就是那段前缀。前面 $i$ 个位置是确定的，后面的 $(n-i)$ 个位置可以在值域 $[2n+1,m]$ 中任选，方案数为 ${{m-2n}\choose{n-i}}$。对所有的 $i$ 求和，那么当前的 $m$ 的答案为 $\sum\limits_{i=0}^{n}{{m-2n}\choose{n-i}}$。

考虑化简，设 $k=m-2n,f(k)=\sum\limits_{i=0}^{n}{k\choose{n-i}}$，每个 $m$ 的答案就是 $f(m-2n)$。尝试推导：

$$
\begin{align*}
f(k)&=\sum\limits_{i=0}^{n}{k\choose{n-i}}\\
&=\sum\limits_{i=0}^{n}{k\choose{i}}\\
&=\sum\limits_{i=0}^{n}{{k-1}\choose{i}}+\sum\limits_{i=0}^{n}{{k-1}\choose{i-1}}\\
&=\sum\limits_{i=0}^{n}{{k-1}\choose{i}}+\sum\limits_{i=0}^{n}{{k-1}\choose{i}}-{{k-1}\choose n}\\
&=2f(k-1)-{{k-1}\choose n}
\end{align*}
$$

这个是可以 $O(r)$ 预处理的，这就解决了 $m\ge2n$。剩下的部分的答案，不难发现是 $[n\le m]$，于是整理出来得到：

$$
\operatorname{ans}_m
\begin{cases}
0&,m<n\\
1&,n\le m<2n\\
f(m-2n)&,m\ge 2n
\end{cases}
$$

于是做完了。注意有两个模数。

```
//#define LOCAL
//#ifdef LOCAL
//#pragma GCC optimize("O3,Ofast,unroll-loops")
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4,popcnt,abm,mmx,avx,avx2,tune=native")
//#else
//#pragma GCC target("avx512f,sse,sse2,sse3,ssse3,sse4,popcnt,abm,mmx,avx,avx2,tune=native")
//#endif
#include<iostream>
#define ll long long
using namespace std;

const int N=4e7+5;

ll n;int l,r;
int f[N];

namespace OIfast{
    
    char buf[1<<21],*p1,*p2,*top,buffer[1<<21];
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?0:*p1++)
    #define gc getchar()
    
    inline ll read(){
        ll n(0);char c(gc);
        while(!isdigit(c))c=gc;
        while(isdigit(c))n=(n<<3)+(n<<1)+(c^48),c=gc;
        return n;
    }
    
}using namespace OIfast;

namespace KeQing_Forever{
    
    int invjc[N],jc[N];
    
    inline int mul(int a,int b,int p=998244353){return 1LL*a*b%p;}
    inline void mult(int &a,int b,int p=998244353){return a=mul(a,b,p),void();}
    inline int add(int a,int b,int p=998244353){return a+b-(a+b>=p)*p;}
    inline void adt(int &a,int b,int p=998244353){return a=add(a,b,p),void();}
    inline int qpow(int a,int b,int p=998244353){int res=1;while(b){if(b&1)mult(res,a,p);mult(a,a,p),b>>=1;}return res;}
    inline int _inv(int x,int p=998244353){return qpow(x,p-2,p);}
    inline int mod(int x,int p=998244353){return x+(x<0)*p;}
    
    inline int C(int n,int m){
        if(n<m)return 0;
        return mul(jc[n],mul(invjc[m],invjc[n-m]));
    }
    
    inline void init(){
        jc[0]=1;for(int i=1;i<N;++i)jc[i]=mul(jc[i-1],i);
        invjc[N-1]=_inv(jc[N-1]);for(int i=N-1;i;--i)invjc[i-1]=mul(invjc[i],i);
        f[0]=1;
        for(int i=1;i<=r;++i){
            f[i]=add(mul(2,f[i-1]),mod(-C(i-1,n)));
        }
        return ;
    }
    
    
}using namespace KeQing_Forever;

signed main(){
    n=read(),l=read(),r=read();
    if(n>r)return printf("0\n"),0;
    init();
    int res=0;
    for(int m=max(1LL*l,n);m<=r;++m){
        int k=m-2*n;
        if(k<=0){res^=m;continue ;}
        int del=mul(m,f[k],1e9+7);
        res^=del;
    }
    return printf("%d\n",res),0;
}

```
