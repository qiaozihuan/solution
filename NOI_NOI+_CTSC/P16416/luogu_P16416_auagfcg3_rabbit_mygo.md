细节坐牢两小时只会这道。

---

#### 1

相当于任意重排 $c$ 数组（值相同的 $c_i$ 视为不同元素），求权值和。

#### 2

考虑求一个已经确定顺序的 $c$ 数组的权值。从前往后考虑。假设考虑到位置 $i$，并且此前选择的景区恰好覆盖了 $[1,i-1]$ 这一段前缀。

如果 $c_i \neq i$，那么 $t_i = i$，选择的景区仍然是一段前缀 $[1,i]$。

否则求出以位置 $i$ 为左端点的 $c_i$ 极长连续段 $[i,r]$，这一段选择的景区是从 $i+1$ 开始递增的（即 $\forall j \in [i+1,r],t_j = j+1$），并且从 $r+1$ 开始 $t_{r+1} = i$，选择的景区又是一段前缀 $[1,r+1]$。

#### 3

考虑一个比较暴力的 $dp$。记 $f_{i,S}$ 表示考虑了前 $i$ 个位置，已选择的景区是前缀 $[1,i]$，已选择的 $c$ 集合为 $S$ 的权值和。

考虑主动转移。从不在 $S$ 中的 $c_j$ 选一个。

如果 $c_j \neq i$，则：$f_{i,S}(a_ii+b_i) \to f_{i+1,S \cup \{j\}}$。

如果 $c_j = i$，则枚举 $c_j$ 极长连续段的右端点，即枚举 $p$ 表示一次性用了多少个 $c_j = i$，则：$f_{i,S}(\prod_{j=1}^{p}(a_{i-1+p}(i+p)+b_{i-1+p}))V \to tmp$，其中 $V$ 是选择 $p$ 个 $c_j=i$ 的方案数。

然后如果 $i-1+p=n$，则：$tmp \to f_{i-1+p,S \cup T}$；否则枚举位置 $i+p$ 放置的 $c_j$，由于连续段是极长的，所以这里的 $c_j$ 强制不等于 $i$，然后将 $tmp \to f_{i+p,S \cup T \cup \{j\}}$。

记 $ct_i = \sum_{j=1}^{n}[c_j=i]$，由于 $\sum_{i=0}^{\infty}ct_i = n$，所以时间复杂度是 $O(n 2^n)$ 的。

#### 4

我们每次选择一个 $c_j$，可以将其分成三类：$c_j \lt i$，$c_j = i$，$c_j \gt i$。

对第一类，随着 $i$ 的增加，满足条件的 $c_j$ 集合只增不降；对第二类的总和是 $O(n)$ 的；第三类考虑**容斥**一下变成 $\text{任意}-[c_j \leq i]$，这里的任意要满足不能重复出现。因此对于任意的位置我们可以先空着，等最后放（这里涉及**延迟贡献**的思想）。

因此定义 $f_{i,j}$ 表示考虑前 $i$ 个位置，已选择的景区是前缀 $[1,i]$，已经钦定了 $j$ 个位置放置 $c_j \le i$ 的权值和。

考虑 $f_{i,j}$ 主动转移。

记 $s_i= \sum[c_j \le i]$。

1. $c_j \lt i$。有：$(s_{i-1}-j)f_{i,j}(a_ii+b_i) \to f_{i+1,j+1}$。

2. $c_j \gt i$。任意：$f_{i,j}(a_ii+b_i) \to f_{i+1,j}$；容斥：$-(s_i-j)f_{i,j}(a_ii+b_i) \to f_{i+1,j+1}$。

3. $c_j = i$。枚举 $p \in [1,ct_i]$。记 $tmp = \binom{ct_i}{p}p!f_{i,j}\prod_{j=1}^{p}(a_{i-1+p}(i+p)+b_{i-1+p})$。然后根据 $i+p-1$ 是否等于 $n$ 再决定是将 $tmp$ 转移到 $f_{n,j+p}$，还是类似 $1,2$ 的转移再枚举 $c_j \neq i$。

时间复杂度 $O(n^2)$。

注意转移 $3$ 中枚举 $p$ 时要保证 $i-1+p \le n$ 了，不然容易 RE。

```cpp
#include <cstdio>
#include <cstdlib>
#include <cctype>
#include <cmath>
#include <algorithm>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
#define ll long long
#define ve std::vector
#define pb push_back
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
static int n,a[N],b[N],c[N];
static int ct[N],s[N];
static int f[N][N];
static int fac[N],C[N][N];
inline void init(int n){
    fac[0] = 1;
    FOR(i,1,n)fac[i] = 1ll*fac[i-1]*i%mo;

    FOR(i,0,n){
        C[i][0] = 1;
        FOR(j,1,i)C[i][j] = (0ll+C[i-1][j-1]+C[i-1][j])%mo;
    }
}
signed main(){
    //file
    //rd
    readx(n);
    FOR(i,1,n){
        readx(c[i]);
        if(c[i]>n+2)c[i] = n+2;
        ++ct[c[i]];
    }
    FOR(i,1,n)readx(a[i]);FOR(i,1,n)readx(b[i]);
    s[0] = ct[0];FOR(i,1,n+2)s[i] = s[i-1]+ct[i];
    //init ct,s,init_fac
    init(n+1);
    //dp
    int ans = 0;
    f[0][0] = 1;
    FOR(i,1,n){
        int tv,p0 = (1ll*a[i]*i+b[i])%mo;
        FOR(j,0,i-1)if((tv=f[i-1][j])){
            f[i][j+1] = (f[i][j+1]+1ll*(s[i-1]-j)*tv%mo*p0)%mo;

            f[i][j] = (f[i][j]+1ll*tv*p0)%mo;
            f[i][j+1] = (f[i][j+1]-1ll*(s[i]-j)*tv%mo*p0)%mo;

            int tw = 1;
            FOR(p,1,ct[i]){
                if(i+p-1>n)break;
                tw = 1ll*tw*((1ll*a[i-1+p]*(i+p)+b[i-1+p])%mo)%mo;

                int tmp = 1ll*C[ct[i]][p]*fac[p]%mo*tv%mo*tw%mo;
                if(i-1+p==n)f[i-1+p][j+p] = (0ll+f[i-1+p][j+p]+tmp)%mo;
                else{
                    int p1 = (1ll*a[i+p]*i+b[i+p])%mo;
                    f[i+p][j+p+1] = (f[i+p][j+p+1]+
                    1ll*(s[i+p]-(j+ct[i]))*tmp%mo*p1)%mo;
                    f[i+p][j+p] = (f[i+p][j+p]+1ll*tmp*p1)%mo;
                    f[i+p][j+p+1] = (f[i+p][j+p+1]-1ll*(s[i+p]-(j+p))*tmp%mo*p1)%mo;
                }
            }
        }
    }

    FOR(j,0,n)if(f[n][j])ans = (ans+1ll*f[n][j]*fac[n-j])%mo;

    output((0ll+ans+mo)%mo),putchar(10);
    return 0;
}
```
