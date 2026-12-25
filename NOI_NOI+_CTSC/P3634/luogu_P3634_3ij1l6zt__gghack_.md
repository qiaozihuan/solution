## 前言：

上课讲的写下来加深印象。

## 分析：

首先你可以把绝对没有忍者的点抽出来。那么剩下的有忍者的区间可能会裂成几块，对仍然可能有忍者的点重新标号再建立区间，即可得到一系列连续的区间，且没有题面中没有忍者的区间干扰。

那么接下来注意到如果我们得到的新区间存在包含关系，那么我们可以只留下被包含的区间，因为被包含的区间满足了，大的区间一定满足，同时，长度为一的区间必定有有一个忍者，直接特判即可。

然后我们能得到一系列的左右端点都递增的区间，我们现在要求出必选点。

注意到将忍者放在一个区间的右端点是最好的，可以节省忍者，至于为什么详见 CSP-S2024 T2。

那么我们该如何判定一个右端点是否放置忍者呢？设右端点为 $x$，则次优的地方是 $x-1$。那么如果次优的地方放下去之后忍者数量会超标，这个地方就不能放。

设有 $n$ 个区间，完全在 $x-1$ 左边是第 $1$ 个到第 $i$ 个区间，完全在 $x-1$ 右边是第 $j$ 个到第 $n$ 个区间。那么只要找到覆盖第 $1$ 个到第 $i$ 个区间个最小点数 $f_i$ 与 覆盖第 $j$ 个到第 $n$ 个区间的最小点数 $g_j$，判断是否满足 $f_i+g_j\ge k+1$，如果是的，就说明 $x-1$ 不满足题意，则只能选择 $x$ 作为忍者放置点。然后枚举 $i$，二分求个 $j$ 就做完了。

```cpp
# include <bits/stdc++.h>
# define int long long
# define pb push_back
# define ins insert
using namespace std;
const int N = 1e5 + 5;
int n , k , m , D[N]  ,lst[N] , nxt[N] , cnt , id[N] , stk[N] , top , f[N] , g[N];
struct node {
    int l , r , v;
    bool operator < (const node & hh) const {return l == hh.l ? r < hh.r : l < hh.l;}
}a[N] , nrg[N];
vector <node> rg;
signed main () {
    ios::sync_with_stdio (false) ,cin.tie(0) , cout.tie(0);
    cin >> n >> k >> m;
    for (int i = 1;i <= m;++i) cin >> a[i].l >> a[i].r >> a[i].v;
    rg.pb (node{-1,-1,-1});
    for (int i = 1;i <= m;++i) {
        if (!a[i].v) D[a[i].l] ++ , D[a[i].r + 1] -- ;
        else rg.pb (node{a[i].l , a[i].r , -1});
    }
    for (int i = 1;i <= n;++i) {
        D[i] += D[i - 1];
        if (D[i] == 0) lst[i] = nxt[i] = ++cnt , id[cnt] = i;
    }
    for (int i = 1;i <= n;++i) if (!lst[i]) lst[i] = lst[i - 1];
    for (int i = n;i >= 1;--i) if (!nxt[i]) nxt[i] = nxt[i + 1];
    for (int i = 1;i < rg.size();++i) rg[i].l = nxt[rg[i].l] , rg[i].r = lst[rg[i].r];
    sort (rg.begin () , rg.end ());
    for (int i = 1;i < rg.size();++i) {
        if (rg[i].l > rg[i].r) continue;
        while (top && rg[stk[top]].r >= rg[i].r) -- top;
        stk[++top] = i;
    }
    for (int i = 1;i <= top;++i) nrg[i] = rg[stk[i]];
    if (cnt == k) {for (int i = 1;i <= cnt;++i) cout << id[i] << "\n"; return 0;}
    int pos = 0;
    for (int i = 1;i <= top;++i) {
        if (nrg[i].l > pos) pos = nrg[i].r , f[i] = f[i - 1] + 1;
        else f[i] = f[i - 1];
    }
    pos = 1e18;
    for (int i = top;i >= 1;--i) {
        if (nrg[i].r < pos) pos = nrg[i].l , g[i] = g[i + 1] + 1;
        else g[i] = g[i + 1];
    }
    bool exs = 0;
    for (int i = 1;i <= top;++i) {
        if (nrg[i].l == nrg[i].r) {cout << id[nrg[i].r] << "\n" ; exs = 1; continue;}
        if (f[i - 1] + 1 != f[i]) continue ;
        int l = i + 1 , r = top , gp = 0;
        while (l <= r) {
            int mid = l + r >> 1;
            if (nrg[i].r <= nrg[mid].l) gp = mid , r = mid - 1;
            else l = mid + 1;
        }
        if (f[i] + g[gp] > k) {cout << id[nrg[i].r] << "\n" ; exs = 1;}
    }
    if (!exs) return cout << "-1\n" , 0;
}
```
