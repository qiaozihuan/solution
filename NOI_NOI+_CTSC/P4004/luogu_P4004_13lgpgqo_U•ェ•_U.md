[我的 CSDN 文章链接（转载请标明！）](https://lsm2024.blog.csdn.net/article/details/134836946)
## **【思路要点】**

一个 $10^{13}$ 以内的数开根 $6$ 次后一定会变成 $1$，因此有效的修改次数不会超过 $6N$。
        
设定一个阈值 $\alpha$，若 $k\ge\alpha$，则暴力进行询问或修改，借助长链剖分求 $k$ 级祖先，单次操作时间复杂度为 $O(\frac{N}{\alpha})$。
        
考虑 $k\lt\alpha$ 的修改，用并查集维护每个点向上 $k$ 的整数倍步第一个能够到达的非 $1$ 的位置，再进行修改，就可以保证找到的位置上的修改有效。并查集大小为 $O(N\times\alpha)$。
        
考虑 $k\lt\alpha$ 的询问，用 $\alpha$ 棵树状数组维护子树和即可快速查询。

时间复杂度 $O(\frac{Q\times N}{\alpha}+N\log N\times\alpha)$。

## 【代码】

```cpp
// 根据跳跃表查询父节点
inline int get_fa(int x, int k) {
    if (k <= s) return jp[x][k];
    Rep(i, W, 0) if (k >= (1 << i)) {
        x = fa[x][i];
        k -= (1 << i);
    }
    return x;
}

// 查询x和y的最低公共祖先(LCA)
int get_lca(int x, int y) {
    if (dep[x] != dep[y]) {
        if (dep[x] < dep[y]) swap(x, y); // 保证x的深度不小于y
        Rep(i, W, 0) if (dep[fa[x][i]] >= dep[y]) x = fa[x][i]; // 逐层提升x到与y同一深度
    }
    if (x == y) return x; // 如果此时x和y相同，则它们的LCA是它们自己
    Rep(i, W, 0) if (fa[x][i] != fa[y][i]) { // 从上至下逐层查找第一个不同的祖先
        x = fa[x][i];
        y = fa[y][i];
    }
    return fa[x][0]; // 返回它们的共同祖先
}

// 修改节点x的值
void chge(int x) {
    if (a[x] == 1) return; // 如果节点值已经为1，则不做处理
    a[x] = floor(sqrt(a[x])); // 将节点值修改为其平方根的下界
    if (a[x] == 1) f[x] = find(fa[x][0]); // 如果修改后节点值为1，则更新其find值
}

// 查询x到y路径上距离y为k的节点
int q(int x, int y, int lca, int k) {
    if (dep[y] - dep[lca] >= k) return get_fa(y, k); // 如果y到lca的距离大于等于k，则直接在y的路径上查找
    k -= dep[y] - dep[lca]; // 否则，计算x到lca还需要跳跃的距离
    y = lca;
    return get_fa(x, dep[x] - dep[y] - k); // 在x的路径上进行查找
}

// 查找最后一个满足条件的节点
inline int lst(int x, int k) {
    if (k > s) return get_fa(x, k);
    int y = find(fa[x][0]);
    int p = (dep[x] - dep[y]) % k;
    if (p) p = k - p;
    return jp[y][p];
}

// 对x到y的路径进行修改，每k个节点进行一次修改
void get_chge(int x, int y, int k) {
    int lca = get_lca(x, y), len = dep[x] + dep[y] - 2 * dep[lca];
    if (len % k) chge(y), y = q(x, y, lca, len % k), lca = get_lca(x, y); // 如果路径长度不是k的倍数，先对y进行修改
    while (dep[x] >= dep[lca]) { // 从x开始，向上逐节点检查并修改
        chge(x);
        x = lst(x, k);
    }
    while (dep[y] > dep[lca]) { // 从y开始，向上逐节点检查并修改
        chge(y);
        y = lst(y, k);
    }
}
```
### 仅显示部分代码！
