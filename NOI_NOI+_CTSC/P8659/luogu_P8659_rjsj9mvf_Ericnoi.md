# P8659 题解

可持久化平衡树经典运用。

# 分析

操作 1 和操作 3 可以用线段树方便的维护，然而线段树绝无可能处理操作 2。操作 2 这种涉及元素位置变换的操作（如循环移位，中间插入，区间翻转，区间交换等）一般应该用平衡树维护。但如果我们用平衡树维护操作 2，操作 1 和操作 3 也能用平衡树维护吗？幸运的是：可以。可参考[文艺平衡树](https://www.luogu.com.cn/problem/P3391)的维护方式，在此不赘述。

所以我们只用解决如何用平衡树维护操作 2 的问题就大功告成了。注意到，我们可以将 $[L_2, R_2]$ 这一段按下标分裂出来，复制一份，将平衡树拼回去之后再把 $[L_1, R_1]$ 分裂出来，用复制的区间代替 $[L_1, R_1]$ 将平衡树拼回去，这样就大功告成了。

但是相信你也能看出这个思路的问题所在：如果暴力复制区间，那么复杂度显然会炸。于是我们采取另一种思路：把每一个操作后的平衡树都看作一个版本，所谓的“复制”只是指向前一个版本已经有的子树罢了，自然不需要额外的时间来“复制”。

于是我们用可持久化平衡树就几乎可以通过这道题了，细节讲解参见[可持久化文艺平衡树](https://www.luogu.com.cn/problem/P5055)一题。

但是在本题中空间会炸，考虑到我们并不需要访问历史版本，也就不需要保存历史版本，所以当数组快被分配满的时候重建平衡树即可。

# 代码

（自认为）简洁优美的实现

```cpp
#include <bits/stdc++.h>
#define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define chkmax(a, b) (a = max(a, (b)))
#define chkmin(a, b) (a = min(a, (b)))
#define mid (((l) + (r)) >> 1)
#define lowbit(x) ((x) & (-(x)))
#define ls (tr[i].l)
#define rs (tr[i].r)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N = 1e5 + 5;
int n, m, rt, tot, a[N];
random_device seed;
mt19937 gen(seed());
struct {int l, r, key, siz; int val, tag, sum;} tr[N];
int newnode(int v) {
    tr[++tot] = {0, 0, (int)gen(), 1, v, 0, v};
    return tot;
}
void up(int i) {
    tr[i].siz = tr[ls].siz + tr[rs].siz + 1;
    tr[i].sum = tr[ls].sum + tr[rs].sum + tr[i].val;
}
void addtag(int i, int v) {
    tr[i].val += v;
    tr[i].tag += v;
    tr[i].sum += tr[i].siz * v;
}
void down(int i) {
    if(!tr[i].tag) return ;
    addtag(ls, tr[i].tag), addtag(rs, tr[i].tag);
    tr[i].tag = 0;
}
void split(int i, int k, int &l, int &r) {
    if(!i) return l = r = 0, void();
    down(i);
    if(k <= tr[ls].siz) r = i, split(ls, k, l, ls);
    else l = i, split(rs, k - tr[ls].siz - 1, rs, r);
    up(i);
}
int merge(int x, int y) {
    if(!x || !y) return x + y;
    int res = tr[x].key < tr[y].key ? x : y;
    down(res);
    if(tr[x].key < tr[y].key) tr[x].r = merge(tr[x].r, y);
    else tr[y].l = merge(x, tr[y].l);
    return up(res), res;
}
void update(int l, int r, int v) {
    int x, y, z;
    split(rt, l - 1, x, y);
    split(y, r - l + 1, y, z);
    addtag(y, v);
    rt = merge(merge(x, y), z);
}
int query(int l, int r) {
    int x, y, z, res;
    split(rt, l - 1, x, y);
    split(y, r - l + 1, y, z);
    res = tr[y].sum;
    return rt = merge(merge(x, y), z), res;
}
void solve() {
    cin >> n >> m;
    loop(i, 1, n) cin >> a[i], rt = merge(rt, newnode(a[i]));
    for(int i = 1, opt, l, r, v ; i <= m && cin >> opt >> l >> r ; i++) {
        if(opt == 1) cin >> v, update(l, r, v);
        else cout << query(l, r) << '\n';
    }
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    // int t; cin >> t; while(t--)
    solve();
    return 0;
}
```
