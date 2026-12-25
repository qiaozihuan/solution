由于我滴[好大儿](https://www.luogu.com.cn/user/812736)说不会线段树，强迫我写分块，所以这是一份分块的代码。

维护的是一个区间的左前缀最大值，左颜色，右前缀最大值，右颜色，中间的最大连续值。也就最对应 `lc, ll, rc, rl, ml`。

修改的操作直接 `rebuild`。

然后好像就是分块的模板啊。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
struct Node {
    int lc, ll, rc, rl, ml, l, r;
    Node operator + (Node b) const {
        Node res; res.lc = lc, res.rc = b.rc;
        res.ll = ll, res.rl = b.rl; res.ml = max(ml, b.ml);
        if (rc == b.lc) res.ml = max(res.ml, rl + b.ll);
        if (ll == r - l + 1 && lc == b.lc) res.ll = ll + b.ll;
        if (b.rl == b.r - b.l + 1 && b.rc == rc) res.rl = rl + b.rl;
        res.ml = max({res.ml, res.ll, res.rl}); res.l = l, res.r = b.r;
        return res;
    }
} f[N];
int bl[N], pl[N], pr[N], B, a[N], tag[N];
Node rebuild(int l, int r, int tag = 0) {
    if (tag == 0) {
        Node res; res.ml = 0; res.ll = res.rl = 0;
        res.lc = a[l]; res.rc = a[r];
        for (int i = l ; i <= r ; i ++) 
            if (a[i] == res.lc) res.ll ++; else break;
        for (int i = r ; i >= l ; i --) 
            if (a[i] == res.rc) res.rl ++; else break;
        int u = 1;
        for (int i = l + 1 ; i <= r ; i ++) {
            if (a[i] == a[i - 1]) u ++;
            else {res.ml = max(res.ml, u); u = 1;}
        }
        res.ml = max(res.ml, u); res.l = l, res.r = r;
        return res;
    } else {
        return (Node){
            tag, r - l + 1, tag, r - l + 1, r - l + 1, l, r
        };
    }
}
void update(int l, int r, int x) {
    if (bl[l] == bl[r]) {
        if (tag[bl[l]] != 0) 
            for (int i = pl[bl[l]] ; i <= pr[bl[l]] ; i ++) a[i] = tag[bl[l]];
        for (int i = l ; i <= r ; i ++) a[i] = x;
        f[bl[l]] = rebuild(pl[bl[l]], pr[bl[r]]);
        tag[bl[l]] = 0;
        return;
    } 
    update(l, pr[bl[l]], x); update(pl[bl[r]], r, x);
    for (int i = bl[l] + 1 ; i < bl[r] ; i ++) {
        tag[i] = x;
        f[i] = rebuild(pl[i], pr[i], x);
    }
}
Node query(int l, int r) {
    if (bl[l] == bl[r]) return rebuild(l, r, tag[bl[l]]);
    Node res = query(l, pr[bl[l]]);
    for (int i = bl[l] + 1 ; i < bl[r] ; i ++) 
        res = res + f[i];
    res = res + query(pl[bl[r]], r); return res;
}
signed main() {
    ios::sync_with_stdio(0); cin.tie(0), cout.tie(0);
    int n, m; cin >> n >> m; for (int i = 1 ; i <= n ; i ++) cin >> a[i];
    B = sqrt(n);
    for (int i = 1 ; i <= n ; i ++) {
        bl[i] = i / B + (bool)(i % B);
        if (!pl[bl[i]]) pl[bl[i]] = i;
        pr[bl[i]] = i;
    }
    for (int i = 1 ; i <= bl[n] ; i ++) f[i] = rebuild(pl[i], pr[i]);
    while (m --) {
        char op; cin >> op; 
        if (op == 'R') {
            int l, r, x; cin >> l >> r >> x;
            update(l, r, x);
        } else {
            int l, r, k; cin >> l >> r >> k;
            Node res = query(l, r); 
            if (k == 0) cout << res.ml << '\n';
            else {
                if (res.lc == res.rc && res.ll != res.r - res.l + 1) 
                    res.ml = max(res.ml, res.ll + res.rl);
                cout << res.ml << '\n';
            }
        }
    }
    return 0;
}
```
个人感觉还是线段树好，然后这篇题解主要是看实现的。

证明就比较随便了。

这是一个序列：
```cpp
ABCD
```
我们反转一次：
```cpp
BADC
```
然后假如我们再反转一次：
```cpp
DABC
```
又等价于反转一次了。

所以 $k>1$ 与 $k=1$ 是等价的。
