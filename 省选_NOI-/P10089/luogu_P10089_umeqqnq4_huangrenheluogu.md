发现回文，不是很会，考察差分数组的性质。

如果知道了 $[2,l-1]$ 是回文的，那推断 $[1,l]$ 是回文的只需要 $a_2-a_1+b_2-b_1=-a_l+a_{l-1}-b_l+b_{l-1}$。

相当于是把差分数组对称相减之后要求相等。

于是可以二分答案，然后把 $a$ 的这个序列的哈希值放到 unordered_map 里，判断 $b$ 的序列的哈希值是否在这里即可。但是根据生日悖论，单哈希碰撞概率十分大，因此需要使用双哈希。

对于偶数的点，需要多维护一维表示中间的点的差，因为有额外的中间两个点相等的限制。

于是有 $\mathcal{O}(n\log ^2n)$ 的做法，但是需要卡常。

卡常技巧：

- 把 long long 换成 int。
- 可以选取不太大的模数，这样可以把一个二或者三维（看判断的是奇数还是偶数）的状态压缩成 long long，就可以使用 unordered_map 代替 map，省掉一只 $\log$。
- 可以只进行一次二分，奇数、偶数一起判断，加快速度。
- 因为我代码里先判断偶数，如果判断失败但是答案增大，说明下次不用判断偶数。
- 更改哈希值，多交几遍。

代码如下，即使使用了上面所有优化之后，仍然有较大概率 TLE。~~同时，代码中的模数是同学的生日。~~

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mid (l + r >> 1)
using namespace std;
const int N = 1e5 + 5, bas = 131;
const int mod1 = 19491001, mod2 = 20090723;
int n, m, a[N], b[N], ans, l, r, buc[N];
ll val;
bool flg0, flg1;
struct pii{
    int fi, se;
};
pii pa[N], pb[N], sa[N], sb[N], qp[N];
unordered_map<ll, bool> f;
unordered_map<ll, bool> g;
pii tmp, tem;
inline void add(int &x, int y, int p){
    x += y;
    if(x >= p) x -= p;
}
inline int pls(int x, int y, int p){
    x += y;
    if(x >= p) x -= p;
    return x;
}
inline pii operator + (pii x, pii y){
    return {pls(x.fi, y.fi, mod1), pls(x.se, y.se, mod2)};
}
inline pii operator - (pii x, pii y){
    return {pls(x.fi, mod1 - y.fi, mod1), pls(x.se, mod2 - y.se, mod2)};
}
inline pii operator * (pii x, pii y){
    return {1ll * x.fi * y.fi % mod1, 1ll * x.se * y.se % mod2};
}
inline pii operator * (pii x, int y){
    return {1ll * x.fi * y % mod1, 1ll * x.se * y % mod2};
}
inline pii getpre(int l, int r, pii *a){
    return a[r] - a[l - 1] * qp[r - l + 1];
}
inline pii getsuf(int l, int r, pii *a){
    return a[l] - a[r + 1] * qp[r - l + 1];
}
inline bool checkodd(int stp){
    f.clear();
    for(int i = stp + 1; i <= n - stp; i++){
        tmp = getpre(i - stp + 1, i, pa);
        tem = getsuf(i, i + stp - 1, sa);
        tmp = tmp - tem;
        val = 1ll * tmp.fi * (mod2 + 1) + tmp.se;
        f[val] = 1;
    }
    for(int i = stp + 1; i <= m - stp; i++){
        tmp = getpre(i - stp + 1, i, pb);
        tem = getsuf(i, i + stp - 1, sb);
        tmp = tem - tmp;
        val = 1ll * tmp.fi * (mod2 + 1) + tmp.se;
        if(f[val]) return 1;
    }
    return 0;
}
inline bool checkeven(int stp){
    g.clear();
    for(int i = stp + 1; i <= n - stp - 1; i++){
        tmp = getpre(i - stp + 1, i, pa);
        tem = getsuf(i + 1, i + stp, sa);
        tmp = tmp - tem;
        val = 1ll * (1ll * tmp.fi * (mod2 + 1) + tmp.se) * 201 + a[i + 1] - a[i] + 100;
        g[val] = 1;
    }
    for(int i = stp + 1; i <= m - stp - 1; i++){
        tmp = getpre(i - stp + 1, i, pb);
        tem = getsuf(i + 1, i + stp, sb);
        tmp = tem - tmp;
        val = 1ll * (1ll * tmp.fi * (mod2 + 1) + tmp.se) * 201 + b[i] - b[i + 1] + 100;
        if(g[val]) return 1;
    }
    return 0;
}
inline void read(int &x){
    x = 0;
    char c = getchar_unlocked();
    while(c > '9' || c < '0') c = getchar_unlocked();
    while('0' <= c && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar_unlocked();
    }
}
signed main(){
    // freopen("ivy.in", "r", stdin);
    // freopen("ivy.out", "w", stdout);
    read(n), read(m);
    for(int i = 1; i <= n; i++){
        read(a[i]);
    }
    for(int i = 1; i <= m; i++){
        read(b[i]);
    }
    qp[0] = {1, 1};
    for(int i = 1; i <= n || i <= m; i++){
        qp[i] = qp[i - 1] * bas;
    }
    for(int i = 2; i <= n; i++){
        pa[i] = pa[i - 1] * bas + (pii){a[i] - a[i - 1], a[i] - a[i - 1]};
    }
    for(int i = n - 1; i; i--){
        sa[i] = sa[i + 1] * bas + (pii){a[i] - a[i + 1], a[i] - a[i + 1]};
    }
    for(int i = 2; i <= m; i++){
        pb[i] = pb[i - 1] * bas + (pii){b[i] - b[i - 1], b[i] - b[i - 1]};
    }
    for(int i = m - 1; i; i--){
        sb[i] = sb[i + 1] * bas + (pii){b[i] - b[i + 1], b[i] - b[i + 1]};
    }
    ans = 1;
    for(int i = 1; i < n; i++){
        buc[a[i + 1] - a[i] + 100] = 1;
    }
    for(int i = 1; i < m; i++){
        if(buc[b[i] - b[i + 1] + 100]) ans = 2;
    }
    l = 1, r = n / 2;
    flg0 = flg1 = 1;
    while(l <= r){
        if(flg0 && checkeven(mid)){
            ans = 2 * mid + 2;
            l = mid + 1;
        }
        else{
            if(checkodd(mid)){
                flg0 = 0;
                ans = 2 * mid + 1;
                l = mid + 1;
            }
            else r = mid - 1;
        }
    }
    printf("%d\n", ans);
    return 0;
}
```
