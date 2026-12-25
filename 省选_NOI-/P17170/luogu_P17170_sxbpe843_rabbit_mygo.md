爆标爽。

---
#### 1
考虑如何对 $A$ 操作得到 $B$。显然操作是对称的。

#### 2
先考虑一行异或上界为 $mx$ 的局部情况。记 $x$ 为若干次操作这一行的异或和。我们希望对所有的 $x$，得到异或出 $x$ 的最小操作次数。

特判一下 $mx=0$。记 $l$ 表示 $mx$ 二进制最高位的 $1$ 所处位置。当 $x = 0$ 时，最小操作数为 $0$；当 $0 \lt x \le mx$ 时，最小操作数为 $1$；当 $mx \lt x \le 2^{l+1}-1$ 时，最小操作数为 $2$。易证 $x \gt 2^{l+1}-1$ 无法通过任何操作得到。

问题转化成每行每列恰好异或一个数，最小化得到全 $0$ 矩阵的操作数。
#### 3
比如先枚举第 $n$ 行的异或数 $x$。发现每列的异或就唯一确定了，第 $j$ 列的异或数必须是 $a_{n,j} \oplus x$。

这样第 $i$ 行就会变成 $a_{i,j} \oplus a_{n,j} \oplus x$。我们只剩下 $n-1$ 次行操作，所以同行所有元素必须相同。所以易得 $\forall j,k \in [1,n],a_{i,j} \oplus a_{n,j} = a_{i,k} \oplus a_{n,k}$。

不满足上述条件必然无解。否则记 $ga_i = a_{i,1} \oplus a_{n,1},gc_j = a_{n,j}$。易得第 $n$ 行的异或数为 $x$ 时，第 $i$ 行的异或数为 $ga_i \oplus x$，第 $j$ 列的异或数为 $gc_j \oplus x$。我们要最小化每行每列的异或数操作数之和。

不妨考虑 $(a_i \oplus x,l,r,v)$ 的局部情况。对于 $a_i \oplus x \in [l,r]$ 的情况，会增加 $v$ 次操作。现在对同一个 $x$ 有多个上述限制。

显然这可以在字典树上打 $tag$。

时间复杂度 $O((n+m)\log V+nm)$。

```cpp
#include <cstdio>
#include <cstdlib>
#include <cctype>
#include <cmath>
#include <algorithm>
#include <vector>
#include <map>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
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
const int N = 4e5+10,G = 1e7+10,nf = 1e9+10;
static ve<int> a[N],ta[N];
static int r[N],c[N],tr[N],tc[N],ga[N],gc[N],n,m;
static std::map<int,int> count;
inline void ckmin(int &x,int y){
    x>y&&(x=y);
}
struct D0{
    int sn[G][2],sgct,ct[G];
    void ins(int d,int g,int tv,bool flg){
        int x = 1;
        REP(i,30,0){
            bool ch0 = (d>>i)&1,ch1 = (g>>i)&1;
            bool t;
            if(ch0&&ch1){
                int &y = sn[x][1];
                if(!y)y = ++sgct;
                ct[y]+=tv;
                t = 0;
            }
            else if(ch0&&!ch1){
                int &y = sn[x][0];
                if(!y)y = ++sgct;
                if(flg)ct[y]+=2*n+2*m+10;
                t = 1;
            }
            else if(!ch0&&ch1){
                int &y = sn[x][0];
                if(!y)y = ++sgct;
                ct[y]+=tv;
                t = 1;
            }
            else{
                int &y = sn[x][1];
                if(!y)y = ++sgct;
                if(flg)ct[y]+=2*n+2*m+10;
                t = 0;
            }
            int &y = sn[x][t];
            if(!y)y = ++sgct;
            x = y;
        }
        ct[x]+=tv;
    }
    int dfs(int x){
        if(!x)return 0;
        return std::min(dfs(sn[x][0]),dfs(sn[x][1]))+ct[x];
    }
    void init(){
        FOR(i,1,sgct)ct[i] = sn[i][0] = sn[i][1] = 0;
        sgct = 1;
    }
}t0;
inline int cal(int x){
    if(!x)return x;
    return (1<<(int)std::__lg(x)+1)-1;
}
inline void solve(){
    readx(n),readx(m);
    FOR(i,1,n)a[i].resize(m+10);
    FOR(i,1,n)readx(r[i]);
    FOR(j,1,m)readx(c[j]);
    FOR(i,1,n)FOR(j,1,m)readx(a[i][j]);
    FOR(i,1,n){
        int now = a[i][1]^a[n][1];
        FOR(j,2,m){
            int tx = a[i][j]^a[n][j];
            if(tx!=now)return puts("-1"),void();
        }
        ga[i] = now;
    }
    FOR(j,1,m)gc[j] = a[n][j];
    t0.init();
    FOR(j,1,m){
        int g = cal(c[j]);
        t0.ins(gc[j],g,2,1);
        t0.ins(gc[j],c[j],-1,0);
        t0.ins(gc[j],0,-1,0);
    }
    FOR(i,1,n){
        int g = cal(r[i]);
        t0.ins(ga[i],g,2,1);
        t0.ins(ga[i],r[i],-1,0);
        t0.ins(ga[i],0,-1,0);
    }

    int ans = t0.dfs(1);
    output(ans<=2*(n+m)?ans:-1),putchar(10);
}
signed main(){
    int T;for(readx(T);T--;solve());
    return 0;
}
```
