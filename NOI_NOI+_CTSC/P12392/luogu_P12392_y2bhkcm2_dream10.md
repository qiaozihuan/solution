## Hint

先做 T1，再做 T2。

## Solution

### Step 1

对于 $m=2$ 的情况，是简单的，枚举奇数位的 $1$ 个数和偶数位的 $1$ 个数，用组合数计算。

### Step 2

对于 $m>2$ 的情况，是复杂的。首先将答案重新表述为枚举所有的可能的序列，再枚举可能的最小操作方案，使得最小操作方案的次数恰好是 $i$。那么就可以拆分成颜色连续段，每一段枚举序列和方案。

### Step 3

用 $0$ 表示不改，用 $1$ 表示改。

对于奇数长度的串，就是 $010\cdots1010$。

对于偶数长度的串，就是 $010\cdots101,1010\cdots1010,010\cdots011\cdots1010$。（长度为 $n$，第三种有 $\frac{n}{2}-1$ 种可能。）

### Step 4

进行上述计数的 dp，因为两个 $1$ 相邻会影响数数，所以记录 $dp(i,j,k\in \{0,1\})$ 表示前 $i$ 位的序列和方案计算过了，方案中改变了 $j$ 个位置，以及最后一个位置是否改变。

枚举 $i,j,k$ 还有最后一段连续颜色长度可以做到 $O(n^3)$，见代码。

进行 dp 的时候的 trick：（强烈推荐对 Ri 的代码阅读理解，很好懂）

1. 用 $i \bmod 2,\lfloor \frac{i}{2} \rfloor$ 表示 $i$。
2. $k=1$ 的时候最后一个位置的选择暂时先不选，这个也记进状态里。

```
ll dp[MAXN][2][MAXN][2];

void main(){
    cin>>n>>m;
    init();
    if(m==2){
        for(int i=0;i<=(n+1)/2;++i)
            for(int j=0;j<=n/2;++j){
                madd(ans[min(i+j,n-i-j)],C((n+1)/2,i)*C(n/2,j)*(2*(i+j)==n?2:1));
            }
    }else{
        //初始化
        for(int i=1;i<=n;++i){
            if(i&1){
                dp[i>>1][i&1][i/2][0]=m * pw[i/2]%P;//01010
            }else{
                dp[i>>1][i&1][i/2][0]=m * (pw[i/2-1]*(m-2)%P*(i/2-1)%P + pw[i/2])%P;
                dp[i>>1][i&1][i/2][1]=m * (pw[i/2-1])%P;
            }
        }
        for(int i=1;i<=n;++i){
            for(int j=0;j<=i/2;++j){
                for(int k=0;k<=j;++k){
                    //odd

                    if(i&1){
                        madd(dp[i>>1][1][j][0],(m-1) * dp[(i>>1)-k][0][j-k][0]%P *pw[k]);
                        madd(dp[i>>1][1][j][0],(m-1) * dp[(i>>1)-k][0][j-k][1]%P * (m-2)%P * pw[k]);
                    }else{
                        if((i>>1)-k-1>=0){
                            madd(dp[i>>1][0][j][0],(m-1) * dp[(i>>1)-k-1][1][j-k][0]%P *pw[k]);
                            madd(dp[i>>1][0][j][0],(m-1) * dp[(i>>1)-k-1][1][j-k][1]%P * (m-2)%P * pw[k]);
                        }
                    }
                    if(k>0){
                        //even
    
                        //case 1: 10101010
                        madd(dp[i>>1][i&1][j][0],(m-1) * dp[(i>>1)-k][i&1][j-k][0]%P * 1 * pw[k-1] %P * (m-2));
                        madd(dp[i>>1][i&1][j][0],(m-1) * dp[(i>>1)-k][i&1][j-k][1]%P * ((m*m-3*m+3)%P)%P * pw[k-1] %P);
                        
                        //case 2: 01010101
    
                        madd(dp[i>>1][i&1][j][1],(m-1) * dp[(i>>1)-k][i&1][j-k][0]%P * 1 * pw[k-1]);
                        madd(dp[i>>1][i&1][j][1],(m-1) * dp[(i>>1)-k][i&1][j-k][1]%P * (m-2)%P * pw[k-1]);
    
                        //case 3: 01101010
                        madd(dp[i>>1][i&1][j][0],(m-1) * dp[(i>>1)-k][i&1][j-k][0]%P * pw[k-1]%P * (m-2) %P * (k-1));
                        madd(dp[i>>1][i&1][j][0],(m-1) * dp[(i>>1)-k][i&1][j-k][1]%P *(m-2)%P * pw[k-1]%P * (m-2)%P * (k-1));
                    }
                }
            }
        }
        for(int j=0;j<=n/2;++j){
            ans[j]=(dp[n>>1][n&1][j][0]+dp[n>>1][n&1][j][1] * (m-1))%P;
        }
    }
    for(int i=0;i<=n/2;++i)printf("%lld ",(ans[i]+P)%P);
    puts("");
}
```

### Step 5

需要优化时间复杂度。

对于从 $dp(x,i,\ast)$ 到 $dp(y,j,\star)$ 的转移，奇数长度，满足：

$$
i+(\frac{y}{2}-\frac{x}{2}+\circ)=j\\
\quad\\
i-\frac{x}{2}+\circ=j-\frac{y}{2}\\
\quad\\
\frac{x}{2}-i-\circ=\frac{y}{2}-j\\
$$

找到不变量，设置辅助数组，是 dp 优化的常用技巧，使用即可。

这里不变量就是 $\frac{x}{2}-i$。

于是根据这个不变量设计数组。

转移的时候有一个 $\cdots\times(x-y)\quad (y<x)$ 的项，需要拆成 $x,-y$ 然后使用两个辅助数组，分别记录乘不乘 $-x$ 的前缀和就可以做到 $O(n^2)$。

```
#include<bits/stdc++.h>
using namespace std;
template<typename T>
void read(T &a){
    #define gc getchar()
    char c;a=0;int f=1;
    while(!isdigit(c=gc))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=gc));
    a*=f;
}
template<typename T>
void write(T a){
    if(a<0)putchar('-'),a=-a;
    if(a>=10)write(a/10);
    putchar('0'+a%10);
}
char GC(){
    char c=getchar();
    while(c<=32)c=getchar();
    return c;
}
template<typename T>
void chmin(T &x,T y){if(x>y)x=y;}
template<typename T>
void chmax(T &x,T y){if(x<y)x=y;}
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;
typedef __int128 lll;
mt19937 rng(chrono::system_clock::now().time_since_epoch().count());
int RRand(int n){return (ull)rng()*n>>32;}
namespace GENSOKYO{
int n;ll m;
const int P=1000000007;
const int MAXN=5010;
ll fac[MAXN],ifac[MAXN];
ll qpow(ll a,ll b){
    ll c=1;for(;b;b>>=1,a=a*a%P)if(b&1)c=c*a%P;return c;
}
ll C(int n,int m){
    if(n<0||n<m)return 0;
    return fac[n]*ifac[m]%P*ifac[n-m]%P;
}
ll ans[MAXN];
void madd(ll &x,ll y){x=(x+y)%P;}
ll pw[MAXN],ipw[MAXN];
void init(){
    fac[0]=1;
    for(int i=1;i<=5000;++i)fac[i]=fac[i-1]*i%P;
    ifac[5000]=qpow(fac[5000],P-2);
    for(int i=4999;i>=0;--i)ifac[i]=ifac[i+1]*(i+1)%P;
    pw[0]=ipw[0]=1;
    pw[1]=m-1;
    ipw[1]=qpow(m-1,P-2);
    for(int i=2;i<=5000;++i){
        pw[i]=pw[i-1]*pw[1]%P;
        ipw[i]=ipw[i-1]*ipw[1]%P;
        assert(pw[i]*ipw[i]%P==1);
    }
}
ll dp[MAXN][2][MAXN][2];
ll f[2][MAXN][2];//去掉第一维
ll g[2][MAXN][2];//乘下标
void main(){
    cin>>n>>m;
    init();
    if(m==2){
        for(int i=0;i<=(n+1)/2;++i)
            for(int j=0;j<=n/2;++j){
                madd(ans[min(i+j,n-i-j)],C((n+1)/2,i)*C(n/2,j)*(2*(i+j)==n?2:1));
            }
    }else{
        //初始化
        for(int i=1;i<=n;++i){
            if(i&1){
                dp[i>>1][i&1][i/2][0]=m * pw[i/2]%P;//01010
            }else{
                dp[i>>1][i&1][i/2][0]=m * (pw[i/2-1]*(m-2)%P*(i/2-1)%P + pw[i/2])%P;
                dp[i>>1][i&1][i/2][1]=m * (pw[i/2-1])%P;
            }
        }
        for(int i=1;i<=n;++i){
            for(int j=0;j<=i/2;++j){
                //odd
                if(i&1){
                    madd(dp[i>>1][1][j][0],(m-1) * f[0][i/2-j][0]%P *pw[i>>1]);
                    madd(dp[i>>1][1][j][0],(m-1) * f[0][i/2-j][1]%P * (m-2)%P * pw[i>>1]);
                }else{
                    if(i/2-j-1>=0){
                        madd(dp[i>>1][0][j][0],(m-1) * f[1][i/2-j-1][0]%P * pw[i>>1]%P *ipw[1]);
                        madd(dp[i>>1][0][j][0],(m-1) * f[1][i/2-j-1][1]%P * (m-2)%P * pw[i>>1]%P * ipw[1]);
                    }
                }
                //even

                //case 1: 10101010

                madd(dp[i>>1][i&1][j][0],(m-1) * f[i&1][i/2-j][0]%P * 1 * pw[i>>1] %P * ipw[1]%P * (m-2));
                madd(dp[i>>1][i&1][j][0],(m-1) * f[i&1][i/2-j][1]%P * ((m*m-3*m+3)%P)%P * pw[i>>1]%P *ipw[1]);

                //case 2: 01010101

                madd(dp[i>>1][i&1][j][1],(m-1) * f[i&1][i/2-j][0]%P * 1 * pw[i>>1]%P *ipw[1]);
                madd(dp[i>>1][i&1][j][1],(m-1) * f[i&1][i/2-j][1]%P * (m-2)%P * pw[i>>1]%P *ipw[1]);

                //case 3: 01101010
                madd(dp[i>>1][i&1][j][0],(m-1) * f[i&1][i/2-j][0]%P * pw[i>>1]%P *ipw[1]%P * (m-2) %P * (i/2+P-1));
                madd(dp[i>>1][i&1][j][0],(m-1) * f[i&1][i/2-j][1]%P *(m-2)%P * pw[i>>1]%P *ipw[1]%P * (m-2)%P * (i/2+P-1));

                madd(dp[i>>1][i&1][j][0],(m-1) * g[i&1][i/2-j][0]%P * pw[i>>1]%P *ipw[1]%P * (m-2) %P);
                madd(dp[i>>1][i&1][j][0],(m-1) * g[i&1][i/2-j][1]%P *(m-2)%P * pw[i>>1]%P *ipw[1]%P * (m-2)%P );

                madd(f[i&1][i/2-j][0],dp[i>>1][i&1][j][0]*ipw[i>>1]);
                madd(f[i&1][i/2-j][1],dp[i>>1][i&1][j][1]*ipw[i>>1]);
                madd(g[i&1][i/2-j][0],dp[i>>1][i&1][j][0]*ipw[i>>1]%P*(P-(i>>1)));
                madd(g[i&1][i/2-j][1],dp[i>>1][i&1][j][1]*ipw[i>>1]%P*(P-(i>>1)));
            }
            // for(int j=0;j<=i/2;++j){
            //     printf("dp[%d][%d][0]=%lld\n",i,j,dp[i>>1][i&1][j][0]);
            //     printf("dp[%d][%d][1]=%lld\n",i,j,dp[i>>1][i&1][j][1]);
            // }
        }
        for(int j=0;j<=n/2;++j){
            ans[j]=(dp[n>>1][n&1][j][0]+dp[n>>1][n&1][j][1] * (m-1))%P;
        }
    }
    for(int i=0;i<=n/2;++i)printf("%lld ",(ans[i]+P)%P);
    puts("");
}
}
signed main(){
    int T=1;//cin>>T;
    while(T--)GENSOKYO::main();
    return 0;
}
```

## Thanks & Reference

感谢 Register_int 的高质量题目和题解，受益匪浅。

尝试多加了点空格，让码风更舒服呢。
