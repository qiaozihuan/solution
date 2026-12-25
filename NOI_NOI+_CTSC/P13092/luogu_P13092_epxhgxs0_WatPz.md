#### 题外话
受大神 [@黑影洞人](https://www.luogu.com.cn/user/285617) 邀请，写了下这道题

大神用的是换根 dp，本蒟蒻不会换根 dp，于是想了个更自然的做法

（ 常数略大，但依然是 $O(n)$，可以通过 CF, QOJ, Luogu 的数据点 ）
#### 分析题目
首先读题，本题会给出一颗特殊的树

该新树由两个 **满二叉树** 对应的两个连通块之间，再额外连 **一条特殊边** 得到

显然我们要从特殊结构下手，有两个关键词 **满二叉树** 和 **一条特殊边**

不妨先自己模拟一下这个构造过程，画两棵 **满二叉树**，然后用铅笔随便连一下试试
#### 分类讨论
在上述简单模拟的过程中，我们不难发现一些事实（真的很简单，随便画一下就好了）
##### 1. 若特殊边连向某个非根非叶节点，则原树会出现度数为 4 的点
非根非叶，就会有一个父亲和两个儿子，加上特殊边度数就为 4 了

又因为满二叉本身不存在度数为 4 的点，所以碰到度数为 4 的，就可以直接枚举检查特殊边了

直接暴力枚举四条边，每条边花费 $O(n)$ 的时间判断满二叉即可
##### 2. 不存在度数为 4 的点，则特殊边连向的只能是根或者叶
此时有根根，根叶，叶叶三种情况，对于画出来的图观察一下，我们会发现

(1) 当两个满二叉树高度差距不大时，此时原树的直径会取两个满二叉的各一段，经过特殊边（因为特殊边是桥嘛）

(2) 当两个满二叉树高度差距很大时，此时原树的直径是大满二叉的直径，不经过特殊边

---

###### (2) 直径不经过特殊边
比较好写，既然直径是大满二叉的直径，那么直径必然为奇数个点，直接取中点

此时中点肯定度数为 3，其中两条边位于直径，不位于直径的第三条边自然就是特殊边了

---

###### (1) 直径经过特殊边

如果暴力枚举这条直径的所有边，判断是否为特殊边，我们会得到 $O(n\log n)$ 的朴素复杂度

为什么是枚举次数是 $\log n$ 呢？因为原树是两个满二叉组成的，而满二叉的高度就是 $\log n$ 数量级

--- 

###### 优化: (1) 能否更快？

我们不难发现，假设两个满二叉的高度分别为 $c_{1},c_{2}$，有 $n=(2^{c_{1}}-1)+(2^{c_{2}}-1)$

若有解，则 $n+2$ 对应的二进制数，只能恰好有 $1$ 或 $2$ 个 $1$，可以直接解出 

既然知道了 $c_{1},c_{2}$，我们其实只用判断直径上的两个分界点即可，所以只用判断两条边

这样就是 $O(n)$ 了

当然了，考虑到这里，还有一个问题未解决：直径是怎么取这两个满二叉的部分呢？

我们定义：满二叉树从根到叶的一段对应这个满二叉树的一条**分支**

根根：两个满二叉树各取一条分支

根叶：两个满二叉树，一个取一条分支，一个取两条分支

叶叶：两个满二叉树各取两条分支

所以分界点可以 $O(1)$ 计算得到
#### 概括思路
把上面的一大坨内容整理一下，我们得到了一个实现码量较小的解决方法

1. 读入数据建图
2. 枚举每个点，若出现度数为 4 的点，必定某条边可作为答案，暴力 check
3. 计算直径以及直径包含的点，解方程得到 $c_{1},c_{2}$，然后两个分界点暴力 check 一次
4. 取直径的中点（此时 3. 还未找到答案，说明直径肯定不经过特殊边），找到第三条边，就是答案

---

找直径可以 dfs 跑两次最远点

知道直径端点，找直径包含的点也可以 dfs 搜一下

判单个子树以当前点为根，是否构成满二叉树可以 dfs 搜一下

这些都是 $O(n)$

---

至于一颗无根树是否存在满二叉，可以找到直径的中点，然后暴力判一下

该过程只是对上面三个小部分的整合，也是 $O(n)$

---

因此维护的部分全是 $O(n)$ 解决的，函数主体又是常数次调用，因此总时间复杂度为大常数的 $O(n)$
#### 代码时间
具体实现的话敲起来其实蛮快的，解释下我的代码吧

函数：
1. dfs：找到最远点，两次 dfs 就可以找直径的两个端点 $s_{1},s_{2}$ 了
2. dfs2：已知直径两个端点 $s_{1},s_{2}$，从 $s_{1}$ 出发去找 $s_{2}$，把路上经过的点放入栈 $st$ 中
3. force：暴力判断当前 $u$ 构成的子树是否是满二叉树
4. check：判断 $u$ 所位于的无根树是否是满二叉树

存图用的邻接表，由于我们遍历时，不能经过特殊边，输出的时候也要知道边序号

所以需要存一下边的序号 $id$

最终代码如下
```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;

#define fType int
#define foreach(x, a, b) for (fType x = a, _end_ = b; x <= _end_; x++)
#define foreach_sub(x, a, b) for (fType x = a, _end_ = b; x >= _end_; x--)

#define tpl make_tuple

constexpr ll N = (1ll << 17);
using pr = pair<int, int>;
using gt = vector<vector<pr>>;
gt gp;

constexpr int INF = 1000000000;
int dep[N], banID = -1, maxDep = -INF, maxID = -1;

void dfs(int u, int fa)
{
    for (auto [v, id] : gp[u])
    {
        if (id == banID) continue;
        if (v == fa) continue;

        dep[v] = dep[u] + 1;
        dfs(v, u);
    }

    if (dep[u] > maxDep) tie(maxDep, maxID) = tpl(dep[u], u);
}

vector<int> st;
bool dfs2(int u, int fa, const int &target)
{
    st.emplace_back(u);

    if (u == target) return 1;

    for (auto [v, id] : gp[u])
    {
        if (id == banID) continue;
        if (v == fa) continue;

        if (dfs2(v, u, target)) return 1;
    }

    st.pop_back();
    return 0;
}

int sz[N];
bool force(int u, int fa)
{
    int cnt = 0, d1 = -1, d2 = -1;

    sz[u] = 1;
    for (auto [v, id] : gp[u])
    {
        if (id == banID) continue;
        if (v == fa) continue;

        if (!force(v, u)) return 0;

        ++cnt;
        sz[u] += sz[v];

        if (~d1)
        {
            if (~d2) return 0;
            d2 = sz[v];
        }
        else
            d1 = sz[v];
    }

    if (cnt == 0) return 1;
    if (cnt == 2 && d1 == d2) return 1;

    return 0;
}

bool check(int u, int bid)
{
    banID = bid;

    tie(maxDep, maxID) = tpl(-INF, -1);
    dep[u] = 0;
    dfs(u, 0);
    int s1 = maxID;

    tie(maxDep, maxID) = tpl(-INF, -1);
    dep[s1] = 0;
    dfs(s1, 0);
    int s2 = maxID;

    // s1到s2: 构成直径
    st.clear();
    dfs2(s1, 0, s2);

    int cnt = st.size();
    if (cnt & 1) return force(st[cnt >> 1], 0);

    return 0;
}

int main()
{
    ios::sync_with_stdio(0), cin.tie(0);

    int _;
    cin >> _;

    while (_--)
    {
        int n;
        cin >> n;

        gp = gt(n + 1);
        foreach (id, 1, n - 1)
        {
            int u, v;
            cin >> u >> v;

            gp[u].emplace_back(v, id);
            gp[v].emplace_back(u, id);
        }

        // Case1: 有度数为 4 的, 肯定是答案

        int ans = -1;
        foreach (u, 1, n)
        {
            if (gp[u].size() == 4)
            {
                for (auto [v, id] : gp[u])
                {
                    if (check(u, id) && check(v, id))
                    {
                        ans = id;
                        break;
                    }
                }

                if (~ans) break;
            }
        }

        if (~ans)
        {
            cout << ans << "\n";
            continue;
        }

        // Case2: 在直径上找两个分界点

        banID = -1;

        tie(maxDep, maxID) = tpl(-INF, -1);
        dep[1] = 0;
        dfs(1, 0);
        int s1 = maxID;

        tie(maxDep, maxID) = tpl(-INF, -1);
        dep[s1] = 0;
        dfs(s1, 0);
        int s2 = maxID;

        st.clear();
        dfs2(s1, 0, s2);

        // 此时找到了直径经过的点, 存入 st 中
        // 需要复制到 st2, 这是因为后续 check 会覆盖掉 st
        auto st2 = st;
        int cnt = st2.size();

        // 计算 c1,c2
        int c1 = __builtin_ctz(n + 2), c2 = (n + 2 > (1 << c1)) ? __builtin_ctz(n + 2 - (1 << c1)) : (--c1);

        int sub = cnt - (c1 + c2); // 计算一下余量, 用于判断是 根根,根叶,叶叶的 哪一种

        int et1 = 0, et2 = 0; // 根根的情况, 无偏移量

        if (sub == c1 - 1) // 根叶
            et1 = c1 - 1;
        else if (sub == c2 - 1) // 根叶
            et2 = c2 - 1;
        else if (sub == c1 + c2 - 2) // 叶叶
            et1 = c1 - 1, et2 = c2 - 1;

        // 左半部分是不是 c1 对应的满二叉?
        {
            int i = c1 + et1; // et1 是偏移量, 取 0 或者 c1-1

            const int &u = st2[i - 1];
            const int &v = st2[i];

            for (auto [t, id] : gp[u])
            {
                if (t == v)
                {
                    if (check(u, id) && check(v, id))
                    {
                        ans = id;
                        break;
                    }
                }
            }
        }

        // 左半部分是不是 c2 对应的满二叉?
        {
            int i = c2 + et2; // et2 是偏移量, 取 0 或者 c2-1

            const int &u = st2[i - 1];
            const int &v = st2[i];

            for (auto [t, id] : gp[u])
            {
                if (t == v)
                {
                    if (check(u, id) && check(v, id))
                    {
                        ans = id;
                        break;
                    }
                }
            }
        }

        if (~ans)
        {
            cout << ans << "\n";
            continue;
        }

        // Case3: 直径不包含特殊边, 此时就是大满二叉的直径
        int rt = st2[cnt >> 1];
        for (auto [v, id] : gp[rt])
        {
            if (v != st2[(cnt >> 1) - 1] && v != st2[(cnt >> 1) + 1])
            {
                ans = id;
                break;
            }
        }

        cout << ans << "\n";
    }

    return 0;
}
```
