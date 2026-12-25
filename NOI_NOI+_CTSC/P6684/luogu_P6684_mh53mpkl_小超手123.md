### 题意：

给定 $n$ 条边，$m$ 个点的无向图，每次询问如果删掉编号为 $[l,r]$ 的边，剩下的图是否含有奇环。

### 分析：

记 $f_{r}$ 表示最小的 $l$ 满足删去 $[l,r]$ 的边剩下的图有奇环。

对于询问一组 $l,r$，只需判断 $l \ge f_{r}$ 即可。

不难发现当 $r$ 增大时，$f_{r}$ 单调不降。因此可以使用决策单调性转移。注意如果删除 $[r,r]$ 的边仍然不存在奇环，记 $f_{r}$ 此时为 $r+1$，这样还能满足单调性。

记 $Sol(l,r,L,R)$ 表示当前正在计算 $f_{l},f_{l+1},\dots,f_{r}$ 且它们的值域都属于 $[L,R]$。

通常使用并查集来维护一个图是否有奇环，具体的，对于边 $(u,v)$：在并查集中 $merge(u,v+n)$ 和 $merge(u+n,v)$，然后判断 $u$ 和 $v$ 是否在一个连通块即可。

考虑计算 $f_{mid}$ 的值。假设当前已经把 $[1,L-1]$ 和 $[r+1,n]$ 的边加入了连通块。

然后加入 $[mid+1,r]$ 的边，若此时还没有奇环，再加入 $L$ 后面的边。这样确定出 $f_{mid}$（记为 $x$）的值后，使用可撤销并查集退回到计算 $f_{mid}$ 前（记录一个时间戳）。递归进入 $Sol(l,mid-1,L,x)$ 和 $Sol(mid+1,r,x,R)$。注意一些加边和回退操作。时间复杂度 $O(m \log m \log n + Q)$。

### 代码：

```cpp
#include<bits/stdc++.h>
#define N 400005
using namespace std;
int n, m, Q, top, flag, U[N], V[N], f[N], fa[2 * N], h[2 * N];
struct ljm { int fx, fy, opt; }G[N];
int find(int x) { return fa[x] == x ? x : find(fa[x]); }
void Merge(int x, int y) {
    int fx = find(x), fy = find(y);
    if(fx == fy) return; if(h[fx] < h[fy]) swap(fx, fy);
    G[++top] = ((ljm){fx, fy, 0});
    if(h[fx] == h[fy]) h[fx]++, G[top].opt = 1;
    fa[fy] = fx;
}
void work(int i) {
    Merge(U[i], V[i] + n); Merge(U[i] + n, V[i]);
    if(find(U[i]) == find(V[i])) flag = 1;
}
void Pop() { fa[G[top].fy] = G[top].fy, h[G[top].fx] -= G[top].opt; top--; }
void Sol(int l, int r, int L, int R) {
    if(l > r) return;
    int mid = (l + r) / 2, lst = top, ok = flag; f[mid] = mid + 1;
    for(int i = mid + 1; i <= r; i++) work(i); 
    for(int i = L; i <= min(R, mid); i++) {
        if(flag) {
            f[mid] = i;
            break;
        }
        work(i);
    }
    flag = ok; while(top > lst) Pop();
    for(int i = mid; i <= r; i++) work(i); 
    Sol(l, mid - 1, L, f[mid]);
    flag = ok; while(top > lst) Pop();
    for(int i = L; i < f[mid]; i++) work(i);
    Sol(mid + 1, r, f[mid], R);
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n >> m >> Q;
    for(int i = 1; i <= m; i++) cin >> U[i] >> V[i];
    for(int i = 1; i <= 2 * n; i++) fa[i] = i, h[i] = 1;
    Sol(1, m, 1, m + 1);
    while(Q--) {
        int l, r; cin >> l >> r;
        cout << (l > r ? "NO" : (l >= f[r] ? "YES" : "NO")) << endl;
    }
    return 0;
}
```
