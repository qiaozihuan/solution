对大佬 [\_Kenma\_](https://www.luogu.com.cn/user/750163) 的[题解](https://www.luogu.com.cn/article/duy2uww1)的 ```dp``` 的思路和具体定义及转移进行更具体地阐释，帮助和我一样对第一个 ```dp``` 过程有疑问的人。

--------

### 前置知识

容斥。

### 简要题意

给定字符集大小 $n$ 和每种字符出现次数 $a_i$，求满足不存在长度为 $k$ 的子串满足【所有字符相同】的字符串数。  

### 思路

容易想到对【不存在不合法子串】容斥，但是发现同种字符的不合法字串可部分重叠。  

考虑**弱化限制**，如果不考虑重叠怎么做。  

定义 $f_i$ 为钦定有 $i$ 个不合法子串方案数，则答案就是 $\sum_{i=0}(-1)^{i}if_i$。  

考虑第种 $t$ 字符贡献 $i$ 个不合法子串，其会产生 $a_t-ik+i$ 个连续段，其内部排列方案数为 $\binom{a_t-ik+i}{i}$，容斥系数为 $(-1)^{a_t-ik+i}$。  

然后考虑归并不同字符的连续段。定义 $h_{i,j}$ 表示考虑了前 $i$ 种字符，贡献了 $i$ 个的带容斥系数的方案数，枚举第 $i$ 种字符贡献的连续段 $j$，则转移为 $h_{i,j'+j} \gets \binom{j+j'}{a_i-jk+j}(-1)^{a_i-jk+j}\binom{a_i-jk+j}{j}h_{i-1,j'}$。  

考虑重叠限制，其实就是允许两个被钦定的有交的不合法子串作为一个连续段。

所以最后归并不同字符的连续段的部分不变，考虑如何求出第 $i$ 种字符贡献 $j$ 个连续段的带容斥系数的方案数。  

发现我们其实只关心一种字符贡献的不合法子串数及其长度，进一步发现其与字符种类无关，可以直接普适地 ```dp```。  

定义 $f_{i,j}$ 为有 $i$ 个不合法连续段，长度为 $j$ 的带容斥系数的方案数，则有转移：$f_{i,j} = -(f_{i-1,j-k}+\sum_{t=j-k+1}^{j-1}f_{i,t})$，意义是考虑最后一个被钦定的不合法子串是否是一个不合法连续段的段首。  

定义 $g_{i,j}$ 为第 $i$ 种字符贡献 $j$ 个连续段的带容斥系数的方案数，则有转移： $g_{t,a_t-j+i} \gets \binom{a_t-j+i}{i}f_{i,j}$。  

最后归并：$h_{i,j+j'} = \binom{j+j'}{j}g_{i,j}h_{i-1,j'}$。  

### 代码
```cpp
#include <cstdio>
#include <cstdlib>
#include <cctype>
#include <cmath>
#include <algorithm>
#include <vector>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
#define GO(x) for(int i = h[x],y = e[i];i;y = e[i=ne[i]])
#define ve std::vector
static char stkk[200];
template<typename T>inline void output(T x){
    if(!x)return putchar('0'),void();
    if(x<0)x = ~x+1,putchar('-');
    int top = 0;
    for(;x;stkk[++top]=x%10^48,x/=10);
    for(;top;putchar(stkk[top--]));
}
template<typename T>inline void readx(T &x){
    x = 0;int y = 1;char c = getchar();
    for(;c<48||c>58;c = getchar())if(c=='-')y = -1;
    for(;c>=48&&c<=58;c = getchar())x = (x<<1)+(x<<3)+(c^48);
    x *= y;
}
const int N = 5e3+10,mo = 998244353;
static int a[N],n,m,k;
struct work1{
    int f[N][N],g[N][N],h[N][N];
    int fac[N],inv[N];
    inline int ksm(int a,int b){
        int c = 1;for(;b;b>>=1,a = 1ll*a*a%mo)if(b&1)c = 1ll*c*a%mo;return c;
    }
    inline void init_fac(int n){
        fac[0] = inv[0] = 1;
        FOR(i,1,n)fac[i] = 1ll*fac[i-1]*i%mo;
        inv[n] = ksm(fac[n],mo-2);
        REP(i,n-1,1)inv[i] = 1ll*inv[i+1]*(i+1)%mo;
    }
    inline int C(int n,int r){
        if(n<r||r<0)return 0;
        return 1ll*fac[n]*inv[r]%mo*inv[n-r]%mo;
    }
    void main(){
        init_fac(m);
        int mx = m/k;
        //forall i,j f_{i,j} = -f_{i-1,j-1}-\sum_{t=1}^{k-1}f_{i,i-t}
        f[0][0] = 1;
        FOR(i,1,mx){
            FOR(j,1,m){
                FOR(t,1,std::min(k-1,j))f[i][j] = (f[i][j]+f[i][j-t])%mo;
                if(j>=k&&i)f[i][j] = (f[i][j]+f[i-1][j-k])%mo;
                f[i][j] = (mo-f[i][j])%mo;
            }
        }
        //forall t,i,j g_{t,a_t-j+i} \gets f_{i,j}\binom{a_t-j+i}{i}
        FOR(t,1,n){
            FOR(i,0,a[t]/k){
                FOR(j,i,a[t]){
                    g[t][a[t]-j+i] = (g[t][a[t]-j+i]+1ll*f[i][j]*C(a[t]-j+i,i))%mo;
                }                
            }
        }
        //forall i,j,t h_{i,j} \gets h_{i-1,j-t}g_{i,t}\binom{j}{t}
        h[0][0] = 1;
        FOR(i,1,n){
            FOR(j,1,m){
                FOR(t,1,std::min(a[i],j)){
                    h[i][j] = (h[i][j]+1ll*h[i-1][j-t]*g[i][t]%mo*C(j,t))%mo;
                }
            }
        }
        //output
        int ans = 0;
        FOR(i,1,m)ans = (ans+h[n][i])%mo;
        output((ans+mo)%mo),putchar(10);
    }
}A;
signed main(){
    //rd
    readx(n),readx(k);
    FOR(i,1,n)readx(a[i]),m+=a[i];
    //solve
    A.main();
    return 0;
}
```
