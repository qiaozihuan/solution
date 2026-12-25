~~赛时觉得自己思路太逆天直接否了，没想到真是正解，神秘~~

## 题面
对于一个 $[l,r]$ 区间内的所有非负整数  $a_l,a_{l+1},\dots ,a_r$，将其划分为若干非空组，记每个组内所有元素的异或和为 $b_1,b_2,\dots ,b_k$，最大化 $b_1 \times b_2 \times \dots \times b_k$ 并求这个值

## 思路
首先这个题并不需要处理异或。

注意到对于任意非负整数 $x,y$ 有 $x \oplus y \le x + y$，其中 $\oplus$ 表示异或。
又有对于任意非负整数 $x,y$ 且 $x,y \ge 2$，有 $x + y \le x \times y$。

所以对于满足 $x,y \ge 2$ 的非负整数 $x,y$，直接将它们相乘一定更优，只需要处理 $x = 0,1$ 的情况。

$x = 0$ 的情况非常简单，任意非负整数异或 $0$ 等于自身，所以可以直接无脑将 $0$ 并入非 $0$ 组合中，特判一下全 $0$ 区间即可。

$x = 1$ 时也只会有一种情况会产生贡献，即 $y$ 为偶数，此时 $b_i \gets b_i+1$，这种操作对每个偶数只能进行一次（操作后会变成奇数）。

对于两个偶数 $x < y$，对 $x$ 操作的收益是 $\frac{x+1}{x} = 1+ \frac{1}{x}$，对 $y$ 操作的收益是 $\frac{y+1}{y} = 1+ \frac{1}{y}$，由于 $x<y$ 所以 $\frac{1}{x} > \frac{1}{y}$，于是我们得到最优策略是选尽量小的偶数操作。

**最优解**：考虑我们得到了区间内所有偶数的升序排序 $c_1 \le c_2 \le \dots \le c_k$，记 $h$ 为区间内 $1$ 的个数，则最优答案为 $(c_1+1) \times (c_2+1) \times \dots \times (c_h+1) \times c_{h+1} \times c_{h+2} \times \dots \times c_k$。
特别的，对于 $h \ge k$ 的情况，答案为$(c_1+1) \times (c_2+1) \times \dots \times (c_h+1)$。

## 实现
用前缀和维护区间内 $0$，$1$，偶数数量，分别记为 $h_0,h_1,h_e$。判断若 $r-l+1 = h_0$ 则区间为全 $0$ 区间，答案为 $0$。

求前 $h$ 小的偶数可以用主席树实现，维护区间偶数数量，所有数乘积及其逆元、所有偶数配对后的乘积（即$(c_1+1) \times (c_2+1) \times \dots \times (c_h+1)$的值）及其逆元，直接计算上面公式即可。

复杂度：建树 $O(n \log V)$，单次查询 $O(\log V)$，总复杂度 $O((n+m) \log V)$（$V$ 为值域）

**一些实现细节**：

1. 区间中可能出现值为 $998244353$ 的元素，取模后区间积应为 $0$，统计到区间有 $998244353$ 时直接将答案设为 $0$ 即可。
2. 若每次查询都用快速幂跑一遍，复杂度是 $O(n \log^2  n)$ 的。可以用哈希表缓存逆元的值，直接查哈希表即可。

code:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define fi first
#define se second
#define lowbit(x) (x&(-x))
#define mid ((l+r)>>1)
#define lc goc[u].ls
#define rc goc[u].rs

typedef pair<int,int> PII;
typedef long long ll;
const int N=5e5+10;
const int INF=1e9+10;
const int mod=998244353;

int a[N], h1[N], hf0[N], hmod[N];

inline int ksm(int x,int y,int p){
    int res=1%p;
    x%=p;
    while(y){
        if(y&1) res=(ll)res*x%p;
        x=(ll)x*x%p;
        y>>=1;
    }
    return res;
}

unordered_map<int,int> ic, fc, ifc;

struct siryessir{
    struct note{
        int ls=0, rs=0;
        int wh=1, iwh=1;
        int cnt=0;
        int osp=1, iosp=1;
    };
    vector<note> goc;
    int tot=0;
    int rt[N];

    inline int getinv(int x){
        x %= mod;
        if(x==0) return 0;
        auto it = ic.find(x);
        if(it != ic.end()){
            int res = it->second;
            return res;
        }
        int res = ksm(x, mod-2, mod);
        ic[x] = res;
        return res;
    }

    inline int getf(int x){
        x %= mod;
        auto it = fc.find(x);
        if(it != fc.end()){
            int res = it->second;
            return res;
        }
        int invx = getinv(x);
        int res = (ll)(x+1) * invx % mod;
        fc[x] = res;
        return res;
    }

    inline int getif(int x){
        x %= mod;
        auto it = ifc.find(x);
        if(it != ifc.end()){
            int res = it->second;
            return res;
        }
        int invx1 = getinv((x+1) % mod);
        int res = (ll)x * invx1 % mod;
        ifc[x] = res;
        return res;
    }

    siryessir(){
        goc.clear();
        tot=0;
        goc.push_back({0,0,1,1,0,1,1});
    }

    int zxpro(int u,int l,int r,int k,int v){
        if(k==0) return u;
        goc.push_back(goc[u]);
        u=++tot;

        int kmod = k % mod;
        goc[u].wh = (ll)goc[u].wh * kmod % mod;
        goc[u].iwh = (ll)goc[u].iwh * getinv(kmod) % mod;

        if((k & 1) == 0){
            goc[u].cnt += v;
            int inv_k = getinv(kmod);
            int inv_k1 = getinv((kmod + 1) % mod);
            int f = (ll)(kmod + 1) * inv_k % mod;
            int vf = (ll)kmod * inv_k1 % mod;
            goc[u].osp = (ll)goc[u].osp * f % mod;
            goc[u].iosp = (ll)goc[u].iosp * vf % mod;
        }

        if(l==r) return u;
        if(k <= mid) goc[u].ls = zxpro(goc[u].ls, l, mid, k, v);
        else goc[u].rs = zxpro(goc[u].rs, mid+1, r, k, v);

        int lu = goc[u].ls, ru = goc[u].rs;
        goc[u].wh = (ll)goc[lu].wh * goc[ru].wh % mod;
        goc[u].iwh = (ll)goc[lu].iwh * goc[ru].iwh % mod;
        goc[u].cnt = goc[lu].cnt + goc[ru].cnt;
        goc[u].osp = (ll)goc[lu].osp * goc[ru].osp % mod;
        goc[u].iosp = (ll)goc[lu].iosp * goc[ru].iosp % mod;
        return u;
    }

    int aliez(int p1,int p2,int l,int r,int k){
        if(k <= 0) return 1;
        int cntz = goc[p2].cnt - goc[p1].cnt;
        if(k > cntz) k = cntz;
        if(k == 0) return 1;
        if(l == r){
            return ksm(getf(l), k, mod);
        }
        int lu1 = goc[p1].ls, ru1 = goc[p1].rs;
        int lu2 = goc[p2].ls, ru2 = goc[p2].rs;
        int now = goc[lu2].cnt - goc[lu1].cnt;
        if(k <= now){
            return aliez(lu1, lu2, l, mid, k);
        } else {
            int cntl = (ll)goc[lu2].osp * goc[lu1].iosp % mod;
            int cntr = aliez(ru1, ru2, mid+1, r, k - now);
            return (ll)cntl * cntr % mod;
        }
    }
} hjt;

inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch< '0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x*f;
}
inline void write(int x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

int main(){
    int n, m;
    n = read(); m = read();
    for(int i=1;i<=n;i++){
        a[i] = read();
        h1[i] = h1[i-1] + (a[i] == 1);
        hf0[i] = hf0[i-1] + (a[i] != 0);
        hmod[i] = hmod[i-1] + (a[i] == mod);
        if(a[i] == mod){
            hjt.rt[i] = hjt.rt[i-1];
        } else {
            hjt.rt[i] = hjt.zxpro(hjt.rt[i-1], -INF, INF, a[i], 1);
        }
    }
    while(m--){
        int l, r;
        l = read(); r = read();
        if(hf0[r] - hf0[l-1] == 0){
            write(0); putchar('\n');
            continue;
        }
        if(hmod[r] - hmod[l-1] > 0){
            write(0); putchar('\n');
            continue;
        }
        int res = (ll)hjt.goc[hjt.rt[r]].wh * hjt.goc[hjt.rt[l-1]].iwh % mod;
        int cnt1 = h1[r] - h1[l-1];
        int cntj = hjt.goc[hjt.rt[r]].cnt - hjt.goc[hjt.rt[l-1]].cnt;
        int k = min(cnt1, cntj);
        if(k == 0){
            write(res); putchar('\n');
            continue;
        }
        int ans = hjt.aliez(hjt.rt[l-1], hjt.rt[r], -INF, INF, k);
        write((ll)res * ans % mod); putchar('\n');
    }
    return 0;
}
```
