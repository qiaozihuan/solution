题意：给定一个树，你需要通过做如下操作：

1. 当前集合中插入一个节点 $x$。
2. 撤回上一次插入操作。
3. 保证当前点为 $u$ 的子树补的同时，标记点 $u$。

使得所有点都被标记。

$1\le n\le 10^5$，允许进行的操作一次数为 $4.5 \times 10^6$ 次。

利用 dfs 序，把子树转化成区间，则这个问题相当于对一些区间做一个比较奇怪的莫队。

子树所代表的区间有如下优良性质：任意两个区间要么不交，要么包含。同时没有一个区间的左端点相同。可以考虑如下事实：包括一个点的区间都是它祖先所代表的区间来证明这一点。

考虑序列分治：定义函数 `solve(L, R)` 表示要解决所有满足 $L \le l \le r \le R$ 的询问 $(l, r)$，同时当前信息为 $[L, R]$ 的补。为了后面写起来方便，我们要保证调用该函数结束后信息又回到 $[L, R]$ 的补的状态。

我们只需要处理跨过中点的询问，而这些区间一定形如下面这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/latd02vu.png)

那么求这些区间的补也是简单的：因为我们不需要删除。

处理完询问后也不难在 $O(R - L)$ 内把区间调整成能够递归左/右端点的形式：

+ 暴力弹栈直至回到最开始的状态。
+ push 右半边，处理左侧询问。
+ pop 右半边（此时栈顶都是右半边的）。
+ 同理，处理右半边的询问。
+ 把 $[L, R]$ 区间内的点弹出栈。

复杂度和正确性都显然。故操作一次数为 $O(n\log n)$。

代码很好写。

```c++
void solve(int n) {

    vi fa(n + 1); vla<vi> adj(n + 1);

    F (i, 2, n) {
        cin >> fa[i]; adj[fa[i]].pb(i);
    }

    vi L(n + 1), R(n + 1), id(n + 1); int tot = 0;

    auto dfs = [&](auto&& dfs, int u) -> void {
        L[u] = ++tot; id[tot] = u;
        for (int v : adj[u]) {
            dfs(dfs, v);
        }
        R[u] = tot;
    };

    vi stk(n + 1); int top = 0;
    
    // 没有必要显式维护出操作栈,但是写个这个东西很方便调试

    auto push = [&](int x) {
        cout << "+" << x;
    };

    auto pop = [&]() {
        cout << "-"; 
    };

    auto answer = [&](int x) {
        cout << "=" << x;
    };

    // id[x]: dfn 为 x 的点的编号

    auto solve = [&](auto&& solve, int l, int r) -> void {
        if (l == r) {
            if (R[ id[l] ] == l) {
                answer(id[l]);
            }
            return;
        }

        int mid = (l + r) / 2;

        int cur_L = l, cur_R = r; // 表示当前区间为 [cur_L, cur_R] 的补

        F (i, l, mid) { // 直接暴力枚举每个点的询问是否跨过中点
            if (R[ id[i] ] > mid and R[ id[i] ] <= r) {
                while (cur_L < L[ id[i] ]) push(id[cur_L++]);
                while (cur_R > R[ id[i] ]) push(id[cur_R--]);
                answer(id[i]);
            }
        }

        F (i, 1, cur_L - l + r - cur_R) pop();

        DF (i, r, mid + 1) push(id[i]);
        solve(solve, l, mid);
        DF (i, r, mid + 1) pop();

        F (i, l, mid) push(id[i]);
        solve(solve, mid + 1, r);
        F (i, l, mid) pop();

    };

    dfs(dfs, 1);

    solve(solve, 1, n); cout << "!\n";

}
```
