## 思路
观察这个 $f(x)$ 的形式，显然是相当刻意的，考虑到：

$$f(x)+1=x(x+2)+1=(x+1)^2-1+1=(x+1)^2$$

也就是说，如果我们维护的东西是 $a_i+1$ 的话，一次操作相当于区间所有数进行 $2^k$ 次幂。

再观察查询的东西，你会发现它正好是：

$$\prod_{i=l}^r(a_i+1)-1$$

因为这个连乘式展开恰好是 $[l,r]$ 的每一个子集的 $a_i$ 乘积之和，再减去空集的乘积 $1$ 即可。

所以，问题转化为：

动态区间 $2^k$ 次幂，查询区间积。

显然 $O(q\log^2 n)$ 可以做到，但无法通过。

使用神奇科技——基于值域预处理的快速离散对数（见 [P11175](https://www.luogu.com.cn/problem/P11175)），维护 $a_i+1$ 以 $g=5$ 为底的离散对数，每次操作相当于区间乘 $2^k$ 和区间和，可以直接线段树维护，时间复杂度 $\displaystyle O(\frac{p^{\frac{3}{4}}}{\log p}+q\log n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#define ll long long

using namespace std;

const int maxn = 1e6 + 5, g = 5, p = 1e9 + 7;

int a[maxn];

static inline ll qpow(ll a, int x, int m){
    ll res = 1;
    while(x){
        if(x & 1) res = res * a % m;
        a = a * a % m;
        x >>= 1;
    }
    return res;
}
using namespace __gnu_pbds;
gp_hash_table<int, int> mp;
int sp = sqrt(p) + 1, bas = qpow(g, sp, p);
void init(){
    ll y = 1;
    for(int i = 0; i <= sp; i ++) mp[y] = i, y = y * g % p;
}
static inline int BSGS(int b){
    ll y = qpow(b, p - 2, p);
    for(int i = 0; i <= sp; i ++){
        int B = mp.find(y) != mp.end() ? mp[y] : -1;
        if(B >= 0 && 1ll * i * sp - mp[y] >= 0) return 1ll * i * sp - mp[y];
        y = y * bas % p;
    }
    return -1;
}
int pr[maxn], isp[maxn], cnt = 0;
ll ind[maxn];
static inline void prime(int m){
    for(int i = 2; i <= m; i ++){
        if(!isp[i]) pr[++ cnt] = i, ind[i] = BSGS(i);
        for(int j = 1; j <= cnt && i * pr[j] <= m; j ++){
            isp[i * pr[j]] = 1, ind[i * pr[j]] = (ind[i] + ind[pr[j]]) % (p - 1);
            if(!(i % pr[j])) break;
        }
    }
}
ll p_1 = 0;
static inline ll IND(int x){
    if(x <= sp) return ind[x];
    int r = p % x, k = p / x;
    if(r * 2 <= x) return (IND(r) + p_1 - ind[k] + p - 1) % (p - 1);
    else return (IND(x - r) - ind[k + 1] + p - 1) % (p - 1);
}
namespace seg{
#define l(x) (x << 1)
#define r(x) (x << 1 | 1)
ll sum[maxn << 2], tag[maxn << 2];
static inline void up(int x){
    sum[x] = (sum[l(x)] + sum[r(x)]) % (p - 1);
}
static inline void down(int x){
    sum[l(x)] = sum[l(x)] * tag[x] % (p - 1), sum[r(x)] = sum[r(x)] * tag[x] % (p - 1);
    tag[l(x)] = tag[l(x)] * tag[x] % (p - 1), tag[r(x)] = tag[r(x)] * tag[x] % (p - 1);
    tag[x] = 1;
}
static inline void build(int x, int l, int r){
    tag[x] = 1;
    if(l == r){
        sum[x] = a[l];
        return;
    }
    int mid = l + r >> 1;
    build(l(x), l, mid), build(r(x), mid + 1, r);
    up(x);
}
static inline void update(int x, int l, int r, int ql, int qr, int k){
    if(ql <= l && r <= qr){
        sum[x] = sum[x] * k % (p - 1), tag[x] = tag[x] * k % (p - 1);
        return;
    }
    down(x);
    int mid = l + r >> 1;
    if(ql <= mid) update(l(x), l, mid, ql, qr, k);
    if(qr > mid) update(r(x), mid + 1, r, ql, qr, k);
    up(x);
}
static inline int query(int x, int l, int r, int ql, int qr){
    if(ql <= l && r <= qr) return sum[x];
    down(x);
    int mid = l + r >> 1, res = 0;
    if(ql <= mid) res = (res + query(l(x), l, mid, ql, qr)) % (p - 1);
    if(qr > mid) res = (res + query(r(x), mid + 1, r ,ql, qr)) % (p - 1);
    return res;
}}
#define IOSIZE (1 << 20)
char buf[IOSIZE], *p1 = buf, *p2 = buf;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, IOSIZE, stdin), p1 == p2) ? EOF : *p1++)
inline int read() { int x = 0; char c = '%'; while (c < '0' || c > '9') c = gc(); while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc(); return x; }

int main(){
    init();
    prime(sp);
    p_1 = BSGS(p - 1);
    int n = read(), q = read(), tp = read();
    for(int i = 1; i <= n; i ++){
        a[i] = read();
        a[i] = IND(a[i] + 1);
    }
    seg::build(1, 1, n);
    int ans = 0;
    while(q --){
        int op = read(), l = read(), r = read(), k;
        if(op == 1){
            k = read();
            seg::update(1, 1, n, l, r, qpow(2, k, p - 1));
        }else{
            int res = (qpow(g, seg::query(1, 1, n, l, r), p) + p - 1) % p;
            if(tp == 0) printf("%d\n", res);
            else ans ^= res;
        }
    }
    if(tp) printf("%d\n", ans);
    return 0;
}
```
