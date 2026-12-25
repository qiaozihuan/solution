bitset 大法好！

先拆贡献。

$$
\begin{aligned}
k&=\sum_{1\leq i,j,\ell\leq n}\operatorname{popcount}(a_i \oplus a_j) + \operatorname{popcount}(a_j \oplus a_\ell) + \operatorname{popcount}(a_\ell \oplus a_i)\\
&=3n\sum_{1\leq i,j \leq n}\operatorname{popcount}(a_i \oplus a_j)\\
&=6n\sum_{i=1}^n\sum_{j=i+1}^n\operatorname{popcount}(a_i \oplus a_j)
\end{aligned}
$$

如果 $k$ 不是 $6n$ 的倍数一定无解。

接下来拆位，共有 $\lfloor \log_2 m\rfloor+1$ 位，每一位贡献独立。设 $M=\lfloor \log_2 m\rfloor,K=\dfrac k{6n}$，则：

$$
\begin{aligned}
K&=\sum_{i=1}^n\sum_{j=i+1}^n\operatorname{popcount}(a_i \oplus a_j)\\
&=\sum_{x=0}^M(\sum_{i=1}^n[a_i\operatorname{AND} 2^x\neq 0]\times \sum_{i=1}^n[a_i\operatorname{AND} 2^x= 0])
\end{aligned}
$$

设 $c_x=\sum_{i=1}^n[a_i\operatorname{AND} 2^x\neq 0])$，那么 $K=\sum_{x=0}^M c_x(n-c_x)$。

当一个 $c_x$ 变成 $n-c_x$，$c_x(n-c_x)$ 不变。因此，若存在解，一定存在满足 $2c_x\leq n$ 即 $c_x \leq \dfrac n 2$ 的解。

接下来考虑若找到符合要求的 $c_x$，如何构造。一种构造方案是，对于每一个二进制位 $x$，若 $x=M$ 将前 $c_x$ 个数第 $x$ 位设为 $1$，否则将后 $c_x$ 个数第 $x$ 位设为 $1$。这样因为 $c_x \leq \dfrac n 2$，若 $a_i$ 第 $M$ 位为 $1$，后面几位一定为 $0$。$\max a_i \leq 2^M \leq m$。

构造 $c_x$ 的问题可以看做一个背包问题。$\lfloor\dfrac n2\rfloor+1$ 样物品，第 $x(0\leq x\leq\lfloor\dfrac n2\rfloor)$ 样价值为 $x(n-x)$。问是否存在总价值为 $K$ 的方案。

用 bitset 优化 DP 时间复杂度为 $O(\dfrac{nK\log m}w)$，空间复杂度为 $O(\dfrac{K\log m}w)$。

注意到 $nK=\dfrac k6$。时间复杂度为 $O(\dfrac{k\log m}w)$，但是自带 $\dfrac 16$ 的常数，算一下复杂度大概是 $5\times 10^7$ 左右，可以通过。实现时，注意以上复杂度是当 bitset 大小恰好为 $K$ 得到。`std::bitset` 不能改变大小，因此使用手写 bitset，可控制 bitset 大小。

然后当 $K$ 很大时空间复杂度较大，此时 $k$ 很大 $n$ 很小，$K$ 有极大概率超过价值上限。因此计算以一下答案上限并判断 $K$ 是否超过上限，超过不开 bitset 直接输出可以减小空间消耗。实测空间只有 $2$ MB 左右。

:::info[AC code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ri int
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #if ONLINE_JUDGE
        #define getc() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #else
        #define getc() getchar()
    #endif
    inline int r(){
        int o=1,p=0;
        char c=getc();
        while(c<'0'||c>'9'){if(c=='-')o=-1;c=getc();}
        while(c>='0'&&c<='9'){p=(p<<1)+(p<<3)+(c^48);c=getc();}
        return o*p;
    }
    inline char gc(){char q=getc();while(q<=' ')q=getc();return q;}
    inline string gs(){string s="";char g=getc();while(g<=' ')g=getc();while(g>' '){s+=g;g=getc();}return s;}
    inline void Wi(int a){
        if(a==0)return;if(a<0){a=-a;putchar('-');}
        Wi(a/10);putchar((a%10)^48);
    }
    inline void wln(int a){if(a==0)putchar('0');else Wi(a);putchar('\n');}
    inline void w(int a){if(a==0)putchar('0');else Wi(a);}
    inline void ww(int a){if(a==0)putchar('0');else Wi(a);putchar(' ');}
}
using namespace IO;
const int N=1e6+3,inf=1e9;
namespace D1n0{
    int n,m,k,ans[N],Bcnt;
    #define ui unsigned int
    struct Bitset{
        vector<ui>a;
        inline void init(){
            a.resize(Bcnt,0);
        }
        inline bool pos(int k){
            int bid=k>>6,x=k&63;
            return a[bid]>>x&1;
        }
        inline void set(int k){
            int bid=k>>6,x=k&63;
            a[bid]|=1ull<<x;
        }
    };
    Bitset f[22];
    inline void OR(Bitset &x,Bitset y){//取或
        for(ri i=0;i<Bcnt;++i)x.a[i]|=y.a[i];
    }
    inline Bitset MOVE(Bitset x,int y){//右移
        Bitset ans;
        ans.init();
        int k1=y>>6,k2=y&63;
        for(ri i=0;i<Bcnt;++i){
            if(i+k1<Bcnt)ans.a[i+k1]|=x.a[i]<<k2;
            if(k2&&i+k1+1<Bcnt)ans.a[i+k1+1]|=x.a[i]>>64-k2;
        }
        return ans;
    }
    inline void _(){
        n=r();m=r();k=r();
        if(k%(6*n)!=0){puts("-1");return;}
        k/=6*n;
        m=__lg(m)+1;
        int mx=0;
        Bcnt=(k>>6)+2;
        for(ri i=1;i<=m;++i){
            int x=n/2;
            mx+=x*(n-x);
        }
        if(k>mx){puts("-1");return;}
        for(ri i=0;i<=m;++i)f[i].init();
        f[0].set(0);
        for(ri i=1;i<=m;++i){
            for(ri j=0;j<=n/2;++j){
                OR(f[i],MOVE(f[i-1],j*(n-j)));
            }
        }
        if(!f[m].pos(k)){puts("-1");return;}
        for(ri i=m;i;--i){
            for(ri j=0;j<=n/2;++j){
                if(j*(n-j)<=k&&f[i-1].pos(k-j*(n-j))){
                    for(ri x=1;x<=j;++x){
                        if(i==m)ans[x]|=(1<<i-1);
                        else ans[n-x+1]|=(1<<i-1);
                    }
                    k-=j*(n-j);
                    break;
                }
            }
        }
        for(ri i=1;i<=n;++i)ww(ans[i]);
    }
}
signed main(){
    D1n0::_();
}
```
:::
