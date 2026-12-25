在学习完带花树后，结合了自己的理解与其他大佬的讲解，写出了自己的学习笔记，希望有帮助。

在阅读之前，请读者先确保已经学习完[匈牙利算法](https://www.luogu.com.cn/problem/P3386)。

同时对图片做了一些处理使得无论是浅色还是深色都有较好的阅读体验。

---

带花树，也称开花算法，由 Jack Edmonds 在 1961 年提出，得名于其算法过程很像在“开花”，专门用于在一般图上求最大匹配。

还是那张经典老图：

![p1](https://cdn.luogu.com.cn/upload/image_hosting/0qw6pubu.webp)

现在我们从 $S$ 节点出发寻找增广路，如图所示。但我们不能仅仅只是把匹配边和非匹配边全部反转，因为这样会导致不合法，图中一些点会与两条匹配边相连。

可见，匈牙利算法的局限性就是因为**奇环**，而带花树就是解决了奇环，将奇环缩成了一个点，也就是所谓的“缩花”，奇环也被称为“花”。

---

带花树算法的大致流程还是与匈牙利算法差不多：

- 枚举非匹配点当起始点；
- 寻找增广路，**同时处理奇环**。

首先我们会从起始点 $S$ 出发进行 BFS，对于搜索到的点轮流标记为“入口”或者“出口”，特别地，将 $S$ 标记为“出口”。

设当前这轮 BFS 中每个节点的到达情况为 $\operatorname{vis}$（$0$ 则表示没到达过，否则表示为“出口”或者为“入口”）；$\operatorname{match}$ 表示每个节点的配偶；$\operatorname{pre}$ 表示每个节点在当轮 BFS 树上的前驱。其中 $\operatorname{match}$ 是全局的，而 $\operatorname{vis}$ 和 $\operatorname{pre}$ 在每轮 BFS 前都会清空。

设当前点是 $u$（$u$ 一定是“出口”），目前搜索到了 $(u, v)$ 这条边，分为两种情况：

- $\operatorname{vis}(v) = 0$：此时 $v$ 节点没有遍历过，如果 $\operatorname{match}(v) = 0$，那么就说明找到增广路，否则将 $\operatorname{match}(v)$ 入队。
- $\operatorname{vis}(v) = 2$：说明 $v$ 已经被遍历过且是“入口”，此时遇到偶环，跳过。
- $\operatorname{vis}(v) = 1$：说明 $v$ 节点被遍历过且是“出口”，此时遇到奇环即“花”，需要进行“缩花”。

写一下代码就是如下这个样子：

```cpp
auto aug(int s) -> int {
    // 每轮 BFS 重置并查集、染色和前驱
	iota(fa + 1, fa + 1 + n, 1);
	memset(vis, 0, sizeof vis);
	memset(pre, 0, sizeof pre);
    while (q.size()) q.pop();
    q.push(s);	vis[s] = 1; // S 是出口
    while (q.size()) {
        int u = q.front(); q.pop();
        for (auto v : g[u]) {
            if (get(u) == get(v) || vis[v] == 2) continue; // 如果是入口就跳过
            if (!vis[v]) { // 没有遍历过
                vis[v] = 2; // 将 v 设为入口
                pre[v] = u; // 设置 pre 链
                if (!match[v]) {
                    // 找到增广路尽头 v，沿 pre 链一步一步往回跳并反转增广路。
                    // pre[x] 是 BFS 树上的前驱（非匹配边方向），match[pre[x]] 是 pre[x] 原来的配偶，
                    // 也就是反转后 x 的下一个要处理的点；起点 s 的 pre[s] = 0，所以 x 最终会变成 0 并终止。
                    int x = v, lst = 0;
					while (x) {
                        lst = match[pre[x]];
                        match[x] = pre[x];
                        match[pre[x]] = x;
						x = lst
                    }
                    return 1;
                }
                vis[match[v]] = 1, q.push(match[v]);
                // v 的匹配点变为出口
            } else { 
                // 缩花
            }
        }
    }
    return 0;
}
```

---

下面进行“缩花”讲解。

![p2](https://cdn.luogu.com.cn/upload/image_hosting/fewtn1yj.webp)

如图，此时蓝圈部分即为我们找到的“花”。设第一次进入这个“花”的节点为 $root$，$root$ 也是 BFS 树上这个“花”的根节点。

我们会发现，$u$ 和 $v$ 是当前 BFS 中闭合奇环的非匹配边两端，它们都是“出口”；它们到 $root$ 的路径构成奇环。由于 BFS 按层扩展，环上其余点已经被访问过，所以在搜索到 $u$ 和 $v$ 时“花”上的其他节点已经被搜索过了。

而且，能注意到的一点是，如果在 BFS 搜索的过程中发现了奇数环，$root$ 一定是“出口”节点，否则，这就不可能是奇环了。

花上除根外的节点都是通过匹配边进入 BFS 树的，因此花内是“出口—匹配边—入口—非匹配边—出口……”交替的奇环。缩花后，花内所有点都可以视作“出口”向外连非匹配边，所以把花缩成一个“出口”点继续 BFS。

![p3](https://cdn.luogu.com.cn/upload/image_hosting/p63hwjn9.webp)

如上图，此时我们把这个奇环缩成了一个点，然后保留了原来在奇环上其他点的连边，继续向外面搜索。缩花后花作为一个整体是“出口”，花内所有点都可以向外连非匹配边扩展；实现上并不真正删边，而是用并查集把花内点合并到 $root$ 上。

---

接下来考虑实现。

为了不让复杂度炸，我们并不能真的在图上进行真正意义上的“缩花”，解决方案就是开一个并查集维护每一个节点在哪一朵“花”里即可。

具体呢？

![p4](https://cdn.luogu.com.cn/upload/image_hosting/cmvxapgz.webp)

如上图，现在我们在 $(u, v)$ 发现奇环，那么我们就需要将 $u - root$ 和 $v - root$ 上的所有点都缩到 $root$ 上面去。此时我们通过 $\operatorname{pre}$ 链和 $\operatorname{match}$ 来跳，把路径上的所有节点视作和 $root$ 一样的“出口”节点，扔进 BFS 序列里面；同时更新并查集，代码中把集合根节点设为 $root$ 是为方便找到“花根”。单次 `blossom` 的 while 不是严格 $O(1)$，但由于并查集合并，每个点被缩进花后不会再作为独立点被反复跳，整轮 BFS 中这些跳转的总量是均摊线性的。

观看代码，发现在中途修改的 $\operatorname{pre}(u) = v$ 且 $\operatorname{pre}(v) = u$，会出现问题吗？实际上是不会的，在进行反转增广路的时候，我们在 $u$ 结点的时候我们是通过 $\operatorname{match}(u)$ 来跳转的，所以并不会指到 $v$ 导致死循环。

```cpp
auto blossom(int u, int v, int w) -> void {
    while (get(u) != w) {
        pre[u] = v, v = match[u]; // v 是上一轮 u 的 match[u]
        if (vis[v] == 2) { // 花内入口点也视为和 root 一样的“出口”，入队扩展
            vis[v] = 1;
            q.push(v);
        }
        // 只有当节点是所在集合的根时才直接挂到 w；否则它已经在别的花里，由那个花的根负责合并
        if (u == get(u)) fa[u] = w;
        if (v == get(v)) fa[v] = w;
        u = pre[v]; // 沿 pre 链继续跳
    }
}
```

那么，可以补全 BFS 的代码了：

```cpp
auto aug(int s) -> int {
    // 每轮 BFS 重置并查集、染色和前驱
	iota(fa + 1, fa + 1 + n, 1);
	memset(vis, 0, sizeof vis);
	memset(pre, 0, sizeof pre);
    while (q.size()) q.pop();
    q.push(s);	vis[s] = 1; // S 是出口
    while (q.size()) {
        int u = q.front(); q.pop();
        for (auto v : g[u]) {
            if (get(u) == get(v) || vis[v] == 2) continue; // 如果是入口就跳过
            if (!vis[v]) { // 没有遍历过
                vis[v] = 2; // 将 v 设为入口
                pre[v] = u; // 设置 pre 链
                if (!match[v]) {
                    // 找到增广路尽头 v，沿 pre 链一步一步往回跳并反转增广路。
                    // pre[x] 是 BFS 树上的前驱（非匹配边方向），match[pre[x]] 是 pre[x] 原来的配偶，
                    // 也就是反转后 x 的下一个要处理的点；起点 s 的 pre[s] = 0，所以 x 最终会变成 0 并终止。
                    int x = v, lst = 0;
					while (x) {
                        lst = match[pre[x]];
                        match[x] = pre[x];
                        match[pre[x]] = x;
						x = lst;
                    }
                    return 1;
                }
                vis[match[v]] = 1, q.push(match[v]);
                // v 的匹配点变为出口
            } else { // 缩花
                int w = lca(u, v);
                blossom(u, v, w);
                blossom(v, u, w);
            }
        }
    }
    return 0;
}
```

欸欸欸不对啊，是不是还没有讲如何求 BFS 树上两点的 LCA？

这个也很简单，同样的，根据 $\operatorname{pre}$ 和 $\operatorname{match}$ 链跳一跳，给经过的节点打上当前时间戳 `tot`；当某个节点第二次遇到同一个 `tot` 时，说明两条链相遇，该点就是 BFS 树上的 LCA。单次 `lca` 的 while 同样不是严格 $O(1)$，但由于并查集路径压缩，均摊下来不会破坏带花树的总复杂度。

```cpp
auto lca(int u, int v) -> int {
    // 下标从 1 开始，0 表示空节点；pre[0] = match[0] = 0，dfn[0] 不参与有效判断
	tim++;
	u = get(u), v = get(v); 
    while (dfn[u] != tim) { // 第二次遇到同一个时间戳，说明两点相遇
        dfn[u] = tim; // 给经过的节点打上当前时间戳
        u = get(pre[match[u]]); // 沿 pre/match 链跳，并用并查集找到当前花根
        if (v) swap(u, v); // 两条链轮流跳
    }
    return u;
}
```

补全代码，豁然开朗：

```cpp
#include "bits/stdc++.h"
#define ft first
#define sd second
#define pb push_back
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define per(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
using namespace std;
const int N = 1e3 + 5, INF = 0x3f3f3f3f;
int n, m;
int match[N], fa[N], vis[N], pre[N];
int dfn[N], tim, ans;
vector<int> g[N];
queue<int> q;
auto get(int x) -> int {
    return fa[x] == x ? x : fa[x] = get(fa[x]);
}
auto lca(int u, int v) -> int {
    // 下标从 1 开始，0 表示空节点；pre[0] = match[0] = 0，dfn[0] 不参与有效判断
	tim++;
	u = get(u), v = get(v); 
    while (dfn[u] != tim) { // 第二次遇到同一个时间戳，说明两点相遇
        dfn[u] = tim; // 给经过的节点打上当前时间戳
        u = get(pre[match[u]]); // 沿 pre/match 链跳，并用并查集找到当前花根
        if (v) swap(u, v); // 两条链轮流跳
    }
    return u;
}
auto blossom(int u, int v, int w) -> void {
    while (get(u) != w) {
        pre[u] = v, v = match[u]; // v 是上一轮 u 的 match[u]
        if (vis[v] == 2) { // 花内入口点也视为和 root 一样的“出口”，入队扩展
            vis[v] = 1;
            q.push(v);
        }
        // 只有当节点是所在集合的根时才直接挂到 w；否则它已经在别的花里，由那个花的根负责合并
        if (u == get(u)) fa[u] = w;
        if (v == get(v)) fa[v] = w;
        u = pre[v]; // 沿 pre 链继续跳
    }
}
auto aug(int s) -> int {
    // 每轮 BFS 重置并查集、染色和前驱
	iota(fa + 1, fa + 1 + n, 1);
	memset(vis, 0, sizeof vis);
	memset(pre, 0, sizeof pre);
    while (q.size()) q.pop();
    q.push(s);	vis[s] = 1; // S 是出口
    while (q.size()) {
        int u = q.front(); q.pop();
        for (auto v : g[u]) {
            if (get(u) == get(v) || vis[v] == 2) continue; // 如果是入口就跳过
            if (!vis[v]) { // 没有遍历过
                vis[v] = 2; // 将 v 设为入口
                pre[v] = u; // 设置 pre 链
                if (!match[v]) {
                    // 找到增广路尽头 v，沿 pre 链一步一步往回跳并反转增广路。
                    // pre[x] 是 BFS 树上的前驱（非匹配边方向），match[pre[x]] 是 pre[x] 原来的配偶，
                    // 也就是反转后 x 的下一个要处理的点；起点 s 的 pre[s] = 0，所以 x 最终会变成 0 并终止。
                    int x = v, lst = 0;
					while (x) {
                        lst = match[pre[x]];
                        match[x] = pre[x];
                        match[pre[x]] = x;
						x = lst;
                    }
                    return 1;
                }
                vis[match[v]] = 1, q.push(match[v]);
                // v 的匹配点变为出口
            } else { // 缩花
                int w = lca(u, v);
                blossom(u, v, w);
                blossom(v, u, w);
            }
        }
    }
    return 0;
}
auto init() -> void {}
auto solution() -> void {
	cin >> n >> m;
    rep(i, 1, m) {
        int u, v;
        cin >> u >> v;
        g[u].pb(v), g[v].pb(u);
    }
    per(i, n, 1) if (!match[i]) ans += aug(i); // 枚举起始点 S
    cout << ans << "\n";
    rep(i, 1, n) cout << match[i] << " ";
}
auto main() -> signed {
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T = 1;
	// cin >> T;
	while (T--) {
        init();
        solution();
    }
	return 0;
}
```

带花树总复杂度常见写作 $O(n^3)$（邻接矩阵）或 $O(nm\alpha(n))$ 级别。

---

顺带一提，实际上把染色称为“入口”和“出口”并不是标准叫法，只是作者为了方便读者理解而写的。

大概就是这样了，希望读者能多多纠错，作者在不久之前也是一个啥都不懂的读者。

:::info[AI 使用说明]{open}
使用 AI 修正错误并对代码增加一部分注释。

保证个人贡献严格大于 AI 贡献。
:::
