先特判 $k=0$。

可以从大到小枚举数，然后把数字变成 $0$，显然变成 $0$ 的数字是负数是不优的，因为剩下的也是负数。

因为变成 $0$ 的数是正数，因此只关注有 $k$ 个删除位置的区间，可以发现一个点删除之后影响了 $k$ 个区间，于是有 $\mathcal{O}(nk\log n)$ 的做法。多的 $\log$ 在于每次都重新求前缀、后缀最大值等。

发现我们关注的是一段区间的前缀最大值、后缀最大值、总和。然后扫 $\mathcal{O}(k)$ 个点即可。于是 $\mathcal{O}(nk+n\log n)$。

corner case : $k=0$ 的时候所有数字是负数的情况。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid (l + r >> 1)
using namespace std;
const int N = 2e5 + 5;
int n, k, a[N], id[N], nxt[N], pre[N], ans;
int x, cnt, y, sum, maxn = -0x3f3f3f3f3f3f3f3f;
set<int> s;
struct node{
    int lmax, rmax, maxn, sum;
}t[N << 2], aa[N];
inline node operator + (node x, node y){
    node z;
    z.lmax = max(x.lmax, x.sum + y.lmax);
    z.rmax = max(x.rmax + y.sum, y.rmax);
    z.maxn = max(max(x.maxn, y.maxn), x.rmax + y.lmax);
    z.sum = x.sum + y.sum;
    return z;
}
inline void build(int p, int l, int r){
    if(l == r){
        t[p].lmax = t[p].rmax = t[p].maxn = max(a[l], 0ll);
        t[p].sum = a[l];
        return ;
    }
    build(ls, l, mid);
    build(rs, mid + 1, r);
    t[p] = t[ls] + t[rs];
}
inline void upd(int p, int l, int r, int x, int v){
    if(l == r){
        t[p].lmax = t[p].rmax = t[p].maxn = max(v, 0ll);
        t[p].sum = v;
        return ;
    }
    if(mid >= x) upd(ls, l, mid, x, v);
    else upd(rs, mid + 1, r, x, v);
    t[p] = t[ls] + t[rs];
}
inline node query(int p, int l, int r, int x, int y){
    if(x <= l && r <= y) return t[p];
    if(mid >= x && mid < y){
        return query(ls, l, mid, x, y) + query(rs, mid + 1, r, x, y);
    }
    if(mid >= x) return query(ls, l, mid, x, y);
    return query(rs, mid + 1, r, x, y);
}
inline void ins(int l, int x, int r){
    nxt[x] = r, pre[x] = l;
    nxt[l] = x, pre[r] = x;
    upd(1, 1, n, x, 0ll);
    aa[l] = query(1, 1, n, l + 1, x);
    aa[x] = query(1, 1, n, x, r - 1);
    s.insert(x);
}
inline void chkmax(int &x, int y){
    if(x < y) x = y;
}
signed main(){
    // freopen("cute.in", "r", stdin);
    // freopen("cute.out", "w", stdout);
    scanf("%lld%lld", &n, &k);
    for(int i = 1; i <= n; i++){
        scanf("%lld", &a[i]);
        maxn = max(maxn, a[i]);
    }
    for(int i = 1; i <= n; i++) id[i] = i;
    sort(id + 1, id + n + 1, [&](int x, int y){
        return a[x] > a[y];
    });
    build(1, 1, n);
    aa[0] = query(1, 1, n, 1, n);
    if(k == 0){
        if(maxn < 0) printf("%lld\n", maxn);
        else printf("%lld\n", t[1].maxn);
        return 0;
    }
    nxt[0] = n + 1, pre[n + 1] = 0;
    s.insert(0), s.insert(n + 1);
    for(int i = 1; i < k; i++){
        auto it = s.lower_bound(id[i]);
        ins(*(prev(it)), id[i], *it);
        // cerr << (*prev(it)) << ' ' << id[i] << ' ' << (*it) << endl;
    }
    for(int I = k; I <= n; I++){
        if(a[id[I]] < 0) break ;
        auto it = s.lower_bound(id[I]);
        ins(*(prev(it)), id[I], *it);
        for(x = id[I], cnt = 1; cnt <= k; cnt++, x = pre[x]);
        y = x;
        for(int i = 1; i <= k; i++) y = nxt[y];
        sum = 0ll;
        for(int i = nxt[x]; i ^ y; i = nxt[i]) sum += aa[i].sum;
        chkmax(ans, sum + aa[x].rmax + aa[y].lmax);
        for(int i = nxt[x], j = nxt[y]; (j ^ (n + 1)) && i <= id[I]; i = nxt[i], j = nxt[j]){
            sum -= aa[i].sum, sum += aa[pre[j]].sum;
            chkmax(ans, sum + aa[i].rmax + aa[j].lmax);
        }
    }
    printf("%lld\n", ans);
    return 0;
}
```
