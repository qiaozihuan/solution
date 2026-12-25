T3，为了补这道题特意去学了线段树合并哈。

## 思路

因为保证了长度为偶数，那么肯定只需要维护左上角即可，答案最后 $\times 4$ 即为最终答案。

维护左上角还不够，因为一定是正方形，所以第 $i$ 行与第 $i$ 列同色，启示我们仅维护一行，大概长这样。

[![pZAYTrF.jpg](https://s21.ax1x.com/2025/11/25/pZAYTrF.jpg)](https://imgchr.com/i/pZAYTrF)

由小学数学可知若区间 $[l,r]$ 同色，则面积为 $r^2-(l-1)^2$，也就是大的正方形减去小的正方形。

而一个区间是否为黑色取决于大小 $\ge a_i$ 的正方形个数是否为奇数，这启示我们对于每个区间 $[l,r]$ 维护比 $r$ 大的位置个数和区间的黑色面积，因为非黑即白所以就算整个区间取反也是好计算的。

剩下的就是线段树合并的板子了，记得在递归中的叶子节点上更新答案即可。

## code

```c++
#include <bits/stdc++.h>
#define ll long long
#define mid (l + r >> 1)
using namespace std;
const int N = 2e5 + 7, logV = 21, V = 1e6;
int n, cnt, a[N], rt[N];
ll ans;
ll get(int l, int r) {return 1ll * r * r - 1ll * (l - 1) * (l - 1);}//得到区间[l,r]所对应的面积

struct Segtree {
    int ls[N * logV], rs[N * logV];//注意数组要开nlogV的空间
    ll res[N * logV];
    int tag[N * logV];
    void push_up(int u, int l, int r) {
        tag[u] = tag[ls[u]] + tag[rs[u]];
        res[u] = res[rs[u]];
        if (tag[rs[u]] & 1)
            res[u] += get(l, mid) - res[ls[u]];
        else
            res[u] += res[ls[u]];
    }
    int build(int u, int l, int r, int x) {
        if (!u)
            u = ++ cnt;
        if (l == r) {
            res[u] = get(l, r), tag[u] = 1;
            return u;
        }
        if (x <= mid)
            ls[u] = build(ls[u], l, mid, x);
        else
            rs[u] = build(rs[u], mid + 1, r, x);
        push_up(u, l, r);
        return u;
    }
    int merge(int u, int v, int l, int r, int utag, int vtag) {//utag,vtag分别是u,v中[r+1,V]的位置个数
        if (!u) {//不存在u此时要返回v，为一个叶子节点
            if (utag & 1 && vtag & 1)//u为空则u代表的区间一定要是黑色否则0贡献
                ans += get(l, r) - res[v];
            else if (utag & 1)
                ans += res[v];
            return v;
        }
        if (!v) {//同上
            if (vtag & 1 && utag & 1)//同上
                ans += get(l, r) - res[u];
            else if (vtag & 1)
                ans += res[u];
            return u;
        }
        if (l == r) {//l=r仅剩一个位置为一个叶子节点
            utag += tag[u], vtag += tag[v];
            if (utag & 1 && vtag & 1)
                ans += get(l, r);
            tag[u] += tag[v];
            if (tag[u] & 1)
                res[u] = get(l, r);
            else
                res[u] = 0;
            return u;
        }
        int tmpu = utag, tmpv = vtag;
        utag += tag[rs[u]], vtag += tag[rs[v]];
        if (ls[u] || ls[v])
            ls[u] = merge(ls[u], ls[v], l, mid, utag, vtag);
        else if (utag & 1 && vtag & 1)//不存在左部结点，此时为一个递归树叶子更新答案
            ans += get(l, mid);

        utag = tmpu, vtag = tmpv;
        if (rs[u] || rs[v])
            rs[u] = merge(rs[u], rs[v], mid + 1, r, utag, vtag);
        else if (utag & 1 && vtag & 1)//不存在右部节点同理
            ans += get(mid + 1, r);
        utag += tag[rs[u]], vtag += tag[rs[v]];
        push_up(u, l, r);
        return u;
    }
}tr;
int main() {
    cin >> n;
    for (int i = 1; i <= n; i ++) {
        cin >> a[i];
        a[i] /= 2;
        rt[i] = tr.build(rt[i], 1, V, a[i]);
    }
    for (int i = 1, x, y; i < n; i ++) {
        ans = 0;
        cin >> x >> y;
        rt[n + i] = tr.merge(rt[x], rt[y], 1, V, 0, 0);
        cout << 1ll * ans * 4 << '\n';
    }
    return 0;
}
```
