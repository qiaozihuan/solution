细节不会数数。

---
#### 1
你先对 $(x+a_i)-(x \oplus a_i)$ 考虑。

不妨只看一位，考虑 ```00```，```01```，```10```，```11``` 这四种情况，发现只有 ```11``` 可以产生进位 $1$ 的贡献。

所以容易证明上式等价于 $2(x \land a_i)$。

#### 2

发现序列 $n$ 如果大于 $\log s$，$f(a)$ 必然为 $0$。所以下文视 $n$ 和 $\log s$ 同阶。

不妨拆位，考虑答案包含 $2^i$ 的方案数。

发现这相当于钦定 $a_1,\cdots,a_n$ 的某个二进制位强制为 $1$，剩下任意。而这些二进制位构成了连续的区间 $[i-n,i-1]$。

相当于有 $n$ 个随机变量，其中第一个变量的 $[l,r]$ 位钦定为 $1$，求总和等于 $s$ 方案数。可以先将 $s$ 减去钦定为 $1$ 部分，然后数位 $dp$，记录一下进位，转移就枚举当前有多少个随机变量该位为 $1$，容易做到 $O(n^3)$。

总是时间复杂度 $O(qn^4)$。常数小能通过前 $6$ 个子任务。

#### 3
询问数变多了，考虑预处理一些东西。

发现我们会经过若干 $(len,n,s)$ 三元组，表示 $n$ 个随机变量，考虑 $len$ 位，和恰好等于 $s$ 的方案数。中间我们要维护进位 $x$ 的方案数。

不妨预处理对每个 $len \le B$ 的三元组，进位 $x \to y$ 的贡献系数。这样预处理的时间复杂度是 $O(2^BBn^4)$，空间复杂度是 $O(2^BBn^3)$。

查询的总复杂度就变成 $O(\dfrac{qn^4}{B})$。

限于空间，$B$ 只能开到 $4$。卡常后仍然无法通过。

#### 4

考虑数学一点的做法。

对于限制 $[l,r]$ 强制为 $0$。不妨枚举 $[r+1,\infty]$ 后的取值，然后将 $[0,l-1]$ 内最大值的限制容斥掉。

具体地，枚举用了 $k$ 个 $2^{r+1}$，我们需要计算 $n$ 个随机变量，和恰好等于 $s-k2^{r+1}$ 的方案数，其中第一个随机变量严格小于 $2^l$。

那么答案显然是 $\sum_{t=0}^{\lfloor \frac{s}{2^{r+1}}\rfloor}\binom{s-k2^{r+1}+n-1}{n-1}-\sum_{t=0}^{\lfloor \frac{s-2^l}{2^{r+1}}\rfloor}\binom{s-2^l-k2^{r+1}+n-1}{n-1}$。

注意到 $\binom{kx+b}{a}$ 是关于 $x$ 的 $a$ 次多项式。对这个做前缀和则是关于 $x$ 的 $a+1$ 次多项式。所以插一下 $0$ 到 $n$ 的点值即可。

注意到组合数需要 $lucas$ 定理。

时间复杂度 $O(qn(n+\log s))$。

代码：
```cpp
#include <cstdio>
#include <cstdlib>
#include <cctype>
#include <cmath>
#include <algorithm>
#include <cassert>
#include <cstring>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
#define ll long long
#define __ __int128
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
const int N = 6e5+10,M = 70,mo = 599999;
inline void adx(int &x,int y){
    if((x+=y)>=mo)x-=mo;
}
static ll n,s;
static int fac[N],dfac[N];
inline int ksm(int a,int b){
    if(a==1)return 1;
    int c = 1;for(;b;b>>=1,a = 1ll*a*a%mo)if(b&1)c = 1ll*c*a%mo;return c;
}
inline void init_fac(int n){
    fac[0] = dfac[0] = 1;
    FOR(i,1,n)fac[i] = 1ll*fac[i-1]*i%mo;
    dfac[n] = ksm(fac[n],mo-2);
    REP(i,n,1)dfac[i-1] = 1ll*dfac[i]*i%mo;
}
inline int C(ll n,ll r){
    if(r<0||r>n)return 0;
    if(n<mo)return 1ll*fac[n]*dfac[n-r]*dfac[r]%mo;
    return 1ll*C(n/mo,r/mo)*C(n%mo,r%mo);
}
static int y[M],g[M];
inline void init_f(ll s,int n,int r){
    ll tv = 1ll<<r+1;
    y[0] = C(s+n-1,n-1);
    FOR(i,1,n){
        if(s-i*tv+n-1<0){
            FOR(j,i,n)y[j] = y[j-1];
            break;
        }
        else (y[i]=C(s-i*tv+n-1,n-1))+=y[i-1];
    }
    FOR(i,0,n){
        g[i] = 1ll*dfac[i]*dfac[n-i]%mo;
        if((n-i)&1)g[i] = mo-g[i];
        g[i] = 1ll*g[i]*y[i]%mo;
    }
}
static int pv[N],sv[N];
inline int get0(ll s,int n,int r){
    if(s<0)return 0;
    init_f(s,n,r);
    s/=(1ll<<r+1);
    pv[0] = s%mo;sv[n+1] = 1;
    int tmp = s%mo;
    FOR(i,1,n)pv[i] = 1ll*pv[i-1]*(tmp-i)%mo;
    REP(i,n,0)sv[i] = 1ll*sv[i+1]*(tmp-i)%mo;
    ll ans = 0;
    FOR(i,0,n)ans+=1ll*(i?pv[i-1]:1)*sv[i+1]*g[i]%mo;
    return ans%mo;
}
inline int cal(int n,int l,int r,ll s){
    return get0(s,n,r)-get0(s-(1ll<<l),n,r);
}
inline void solve(){
    readx(n),readx(s);
    if(n>60)return output(0),putchar(10),void();
    ll ans = 0;
    FOR(i,0,1000){
        __ ts = ((1ll<<n+i-1+1)-1)^((1ll<<i)-1);
        if(s<ts)break;
        ans = (ans+(1ll<<(n+i))%mo*cal(n,i,n+i-1,s-ts));
    }
    output((0ll+ans%mo+mo)%mo),putchar(10);
}
signed main(){
    init_fac(mo-1);
    int T;for(readx(T);T--;solve());
    return 0;
}
```
