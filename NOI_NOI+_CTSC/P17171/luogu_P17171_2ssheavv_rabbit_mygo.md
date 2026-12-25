被差分字典序的左端点不能取到和 $0$ 的 $cornercase$ 干爆了。

---
#### 1

先考虑计算 $cnt(A)$。

正向考虑是有多少 $B$ 能生成 $A$，不妨**逆向考虑**。

考虑对 $B$ 进行一轮冒泡排序的过程。发现等价于求出 $B$ 的前缀最大值，然后依次将每个前缀最大值移到下一个前缀最大值之前。

所以对 $A$ 求出前缀最大值序列 $p$，只有这些位置可能成为 $B$ 的前缀最大值。如果 $A$ 的最后一位不是全局最大值，则 $cnt(A) = 0$；否则考虑逆向 $B$ 生成 $A$ 的过程，假如我们钦定了 $p$ 中的一些位置是 $B$ 的前缀最大值，则每个被钦定位置要移到上一个被钦定位置之后。容易发现这和 $B$ 生成 $A$ 的过程构成双射。

考虑刻画上述过程。

我们可以钦定位置 $0$ 有一个前缀最大值。这样钦定位置的限制变成【头尾必须钦定，其余位置任意】（最后一个位置必须钦定是因为在 $B$ 生成 $A$ 的过程中 $A$ 最后一个前缀最大值必然是由 $B$ 的某个前缀最大值向后移动得到的（即全局最大值））。所以 $i$ 个前缀最大值恰好有 $2^{i-1}$ 种钦定位置方案。

或者考虑另一种刻画。

考虑计算 $i$ 个全局最大值的答案。先钦定位置 $0$ 有一个前缀最大值，然后我们将【$p_r$ 移到 $p_l$ 之后】刻画成区间 $[l,r]$。则钦定位置和一组相邻区间左右端点两两重合且恰好覆盖 $[0,i]$ 的钦定区间构成双射。

则定义 $f_i$ 表示 $i$ 个前缀最大值的区间覆盖方案，转移就枚举最后一个区间：$f_i = \sum_{j=0}^{i-1}f_j$。初始化：$f_0 = 1$。易得 $f_i = 2^i$。而 $i$ 个前缀最大值的方案数是 $f_{i-1} = 2^{i-1}$。

所以 $L \le cnt(A) \le R$ 可以被刻画成 $l \le f(A) \le r$，其中 $f(A)$ 表示 $A$ 的前缀最大值数。

#### 2

注意到前缀最大值数是 $O(\log V)$ 的。因此可以通过 $dp$ 求 $f_{i,j}$ 表示 $i$ 个数的前缀最大值为 $j$ 的方案数。转移就类似插入式生成排列。

考虑刻画字典序。先进行一个差分。问题转化成计算字典序小于等于排列 $P$ 的合法排列 $A$ 数。

特判相等，变成字典序严格小于。我们显然会枚举一个前缀 $[1,i-1]$ 满足 $A$ 和 $P$ 相等，然后 $A_i \lt P_i$。枚举 $f(A)$ 的值，然后考虑 $A_i$ 和当前前缀最大值 $pmx$ 的关系。如果 $A_i \lt pmx$，的情况是平凡的。$A_i \gt pmx$ 时，考虑枚举 $A_i$ 在 $S = \{x|x \text{be not used},x \gt pmx\}$ 的相对大小关系。写出来拆拆式子发现可以前缀和优化。

时间复杂度 $O(n(\log n+\log V))$。


#### 3

首先注意对 $\operatorname{lex}(P) \le \operatorname{lex}(A) \le \operatorname{lex}(Q)$ 差分时，$P$ 是取不到的。

其次当 $0 \in [L,R]$，我们需要考虑 $cnt(A) = 0$ 的情况。发现这等价于 $A_n \neq n$，这是平凡的。

最后我人傻常数大，所以我的前缀和数组和原数组不能同时开下，并且还需减少取模。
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
#define ll long long
#define __ __int128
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
const int N = 1e6+10,M = 70,mo = 998244353;
inline int ksm(int a,int b){
    int c = 1;for(;b;b>>=1,a = 1ll*a*a%mo)if(b&1)c = 1ll*c*a%mo;return c;
}
static int fac[N],dfac[N];
inline void init_fac(int n){
    fac[0] = dfac[0] = 1;
    FOR(i,1,n)fac[i] = 1ll*fac[i-1]*i%mo;
    dfac[n] = ksm(fac[n],mo-2);
    REP(i,n,1)dfac[i-1] = 1ll*dfac[i]*i%mo;
}
inline ll C(int n,int r){
    if(n<0||n<r)return 0;
    return 1ll*fac[n]*dfac[r]%mo;
}
static int n,tl,tr;
static ll L,R;
static int f[N][M],a[N],b[N];
inline void adx(int &x,int y){
    if((x+=y)>=mo)x-=mo;
}
inline void init_f(int n,int m){
    f[0][0] = 1;
    FOR(i,1,n){
        int tv;
        FOR(j,0,std::min(i-1,m))if((tv=f[i-1][j])){
            adx(f[i][j],1ll*tv*(i-1)%mo);
            adx(f[i][j+1],tv);
        }
    }
}
struct D0{
    int tr[N];
    void my(int x,int d){
        for(;x<=n;tr[x]+=d,x+=x&-x);
    }
    int qy(int x){
        if(x<=0)return 0;
        int c = 0;for(;x;c+=tr[x],x&=x-1);return c;
    }
    int qy(int l,int r){
        if(l>r)return 0;
        return qy(r)-qy(l-1);
    }
    void init(){
        FOR(i,1,n)tr[i] = 0;
    }
}t0;
inline void init_tf(int n,int m){
    FOR(i,0,n)FOR(j,0,m){
       adx(f[i][j]=1ll*f[i][j]*dfac[i]%mo,i-1>=0?f[i-1][j]:0);
    }
}
inline int cal0(int *a,bool flg){
    t0.init();
    FOR(i,1,n)t0.my(i,1);
    __ ans = 0;
    int pmx = -1,tot = 0;
    FOR(i,1,n){
        int a0 = t0.qy(std::min(pmx,a[i]-1));
        int a3 = t0.qy(pmx,a[i]-1);
        int a5 = n-i+1-t0.qy(pmx);
        FOR(j,std::max(1,tl-tot),tr-tot){
            ans+=(__)(f[a5-1][j-1]-(a5-2>=0?f[a5-2][j-1]:0))*fac[a5-1]*C(n-i-1,a5-1)*a0;
            if(a3){
                if(j>=2)
                    ans+=(__)(f[a5-2][j-2]-(a5-a3-2>=0?f[a5-a3-2][j-2]:0))*fac[n-i-1];
            }
        }
        
        if(a[i]>pmx)pmx = a[i],++tot;
        // printf("i:%d tot:%d\n",i,tot);
        if(i==n&&a[i]==n){
            if(flg&&tl<=tot&&tot<=tr)++ans;
        }
        if(a[i]==n||tot>tr)break;

        t0.my(a[i],-1);
    }

    return ans%mo;
}

inline int cal1(int *a,bool flg){
    t0.init();
    FOR(i,1,n)t0.my(i,1);
    __ ans = 0;
    bool tmp = 0;
    FOR(i,1,n){
        int a0 = t0.qy(a[i]-1);
        if(!tmp&&i!=n)ans+=(__)a0*(n-i-1)*fac[n-i-1];
        else ans+=1ll*a0*fac[n-i];
        
        if(a[i]==n)tmp = 1;
        if(i==n){
            if(flg&&a[n]!=n)++ans;
        }

        t0.my(a[i],-1);
    }
    return ans%mo;
}
signed main(){
    readx(n);readx(L),readx(R);
    FOR(i,1,n)readx(a[i]);
    FOR(i,1,n)readx(b[i]);
    tr = R>0?std::__lg(R):-1;
    --L;
    tl = L>0?std::__lg(L):-1;
    ++tl;
    ++tl,++tr;
    FOR(i,1,n)if(a[i]!=b[i]){
        if(a[i]>b[i])return output(0),putchar(10),0;
        break;
    }
    init_fac(n);
    int ans = 0;
    init_f(n,tr),init_tf(n,tr);
    if(tl<=tr)ans = (0ll+ans+cal0(b,1)-cal0(a,0))%mo;
    ++L;
    if(L<=0&&0<=R){
        ans = (0ll+ans+cal1(b,1)-cal1(a,0))%mo;
    }
    output((0ll+ans+mo)%mo),putchar(10);
    
    return 0;
}
```
