这是官方题解由 DeepSeek-Reasoner 转为简体中文后的文章。

## Subtask 1 : $$k=0$$

----

$$k=0$$ 也就是要检查两棵树是否相似，这里有两种做法，分别是
- Tree Hash 等树同构判断算法
- 直接构造一对一函数

两种做法都可以达到线性的时间复杂度。当然也可以尝试用最糟 $$\omega(n)$$ 等较慢的时间复杂度来通过本子任务，但对解决未来的子任务会有障碍，这里就略过不提。

----

### 做法一：Tree Hash

一般的[树同构](https://zh.wikipedia.org/zh-tw/%E6%A0%91%E5%90%8C%E6%9E%84)测试其实存在[决定性](https://en.wikipedia.org/wiki/Deterministic_algorithm)的 [AHU 算法](https://oi-wiki.org/graph/tree-ahu/)，但它的实现较为复杂，而本题又和树同构有微妙的差别（因为叶子的映射被固定住了），这里就简单介绍另一个笔者比较喜欢的树同构判断方法，也就是 Tree Hash。

----

Tree Hash 与一般 Hash 的概念相同，目的是把一个复杂的对象压缩成一个简单的数字。
- 我们用一个 Hash Function 来将一棵树压缩成一个数字，且若两棵树同构则压缩成的数字相同。在实现恰当的情况下，当两棵树不同构时，很难被压缩成同一个数字，可以用压缩成的数字是否相同，简单判断两棵树是否同构。
- 但是，Hash 的缺点是实际上存在两棵不同构的树被打到同一个数字，只是我们相信发生「碰撞」的概率非常低。
- 因此，简易的 Hash 实现其实是一个非决定性的做法。

----

给定一个固定的根，以下 `dfs` 递归函数可以给出有根树的 Tree Hash，让同构的有根树都打到同一个数字。

```cpp=
unsigned long long seed; // 初始成一个随机的数字
unsigned long long shift(unsigned long long x) { // 扰动函数，必须相当地没有规则才可以确保低碰撞概率
  x ^= x << 13; 
  x ^= x >> 7;
  x ^= x << 17;
  return x;
}
unsigned long long dfs(int u, int f) {
  unsigned long long sum = seed; // 一个点的初始 hash 是 seed
  for (int i : G[u])
    if (i != f)
      sum += shift(dfs(i, u)); // 直接加上每个子树扰动后的 hash 值当作该子树的 hash 值
  return sum;
}
```

----

前述的 Tree Hash 方式可以证明，若 `shift` 这个扰动函数是纯随机的，那 $$n$$ 棵树发生碰撞的次数期望值只有 $$O(\frac{n^2}{2^w})$$，其中 $$w$$ 是 hash 值的比特数，因此我们选用 `unsigned long long` 就能让碰撞次数降至非常小。
- 不过，并不存在真正纯随机的函数，因此网络上流传着各式各样的扰动函数，前述的函数是笔者惯用的。
- 当然，随意取例如 $$\text{shift}(x)$$ 是一个多项式的话是非常容易碰撞的，因为它太有规则了。

----

介绍完一般的树同构之后要怎么应用到本题呢？
- 首先，一般判断无根树同构需要找重心当根，但本题不用，我们可以指定一个叶节点并直接拿它当作根，这是因为叶子的映射是固定的。
- 既然叶子的映射是固定的，我们可以直接帮每个叶子先行赋予一个固定的随机 hash 值来取代原本的 `seed`。
- 最后，为了帮未来的子任务铺陈，对于那些 degree 2 的内节点（尽管 Subtask 1 没有），我们可以直接检查它子节点的数量来判断它需不需要被移除，若需要，则直接当作没有这个点，把子树的 Tree Hash 值原封不动地回传上去就好。

----

### 做法二：构造一对一函数

----

由于本题帮我们把叶子的映射都确定了，可以考虑直接构造这个一对一函数。
- 要先记得移除 degree 不到 3 的内节点，或是在实现过程中处理掉。

----

目标：不断地拔掉 degree 不超过 1 的点，并在拔掉点时尝试帮它的父节点赋予或检查映射值
- 维护一条 queue，里面装着所有 degree 不超过 1 的点，一开始装着 $$1, 2, \ldots, n$$。
- 每次拔点时，好好维护所有点的映射值：
    - 若有父节点且两棵树皆无映射值，则好好赋予。
    - 否则若有父节点，检查两边的映射值是否相同，若不相同则可直接判断两棵树不类似，即使是只有一边被赋予值也代表不类似。

若整个过程都没有产生问题，就能判断两棵树类似。

----

以下我们假定读者已经有办法将 Subtask 1 当作一个线性时间内判断两棵树相似的黑盒。
- 本题的 Subtask 1 非常重要。

----

## Subtask 2 : $$k\in\{0, 1\}$$
## Subtask 3 : $$k\leq 2$$、$$n+m_1 \leq 30$$ 且 $$n+m_2 \leq 30$$

----

这两个子问题的做法其实可以相同：考虑 $$O(n^k)$$ 枚举 $$T_1$$ 要切断哪 $$k$$ 条边、$$O(n^k)$$ 枚举 $$T_2$$ 要切断哪 $$k$$ 条边，再 $$O(n)$$ 判断剩下的演化森林是否相同即可。
- 总共的时间复杂度会是 $$O(n^{2k+1})$$。

----

## Subtask 4 : $$k\leq 2$$、$$n+m_1 \leq 300$$ 且 $$n+m_2 \leq 300$$

----

两边都花 $$O(n^k)$$ 枚举的代价非常之痛，因此我们考虑只枚举一边，另一边尝试直接检查并计算方法数来算出答案。

----

枚举完 $$F_1$$ 之后，我们其实可以先看看 $$T_2$$ 上有哪些点是一定要在同一块的。
- 这里，我们假定切割完后的 $$k+1$$ 棵树会被染成相异的 $$k+1$$ 种颜色。

----

一开始，将 $$T_2$$ 内的叶节点先染成对应的颜色。
- 对于每一种颜色，让这些颜色的叶节点按照其在 $$T_2$$ 内的预处理 DFS 序排序。
    - 若只有一个点，则不需再做任何动作。
    - 否则，最小 DFS 序点和最大 DFS 序的最低共同祖先会被染成同一个颜色，这个最低共同祖先同时也会是所有该颜色点的最低共同祖先。
- 找到这个最低共同祖先后，每个点可以暴力往上染色，并在遇到已经染色过的点时停下来
    - 这里其实可以做到线性，因为每个点至多被染一次，若有一个点被染上两种颜色，那么该次穷举的 $$F_1$$ 便不合法。

----

如此一来便检查完合法性了，接下来计算方法数有两种做法：
- 直接判断法
- 树 DP

----

### 做法一：直接判断法

----

其实可以观察到，染完色之后若还有没被着色的节点，则 $$F_2$$ 就有 $$3$$ 种；否则为 $$1$$ 种。
- 这个情况仅限于 $$k\leq 2$$，读者可以自行反过来进行将至多 $$3$$ 棵树的演化森林构造回一整棵树看看，再观察有几种切割回来的方法。

----

### 做法二：树 DP

----

若 $$k$$ 没有限制，则存在 $$O(nk)$$（或根据实现有可能是 $$O(nk^2)$$）的树 DP 方法数计算方法。
- 但本题因为已有 $$O(n^k)$$ 的瓶颈在，我们认为出到 $$k=3$$ 时已无太大意义。

----

首先我们先将问题对应成较简单的形式：
- 将染成同一颜色的点缩成一个点，并改统一标为黑色。
- 将未染色的点留成白色的点。

问题变成给定一个树，问有几种切 $$k$$ 条边的方法使得所有黑色点都在不同的连通块。

----

考虑以下树 DP 状态：
- $$\text{dp1}_{u, i}$$：$$u$$ 的子树切了 $$i$$ 条边都合法的情况下，且连接着 $$u$$ 的连通块**还有**黑色点。
- $$\text{dp2}_{u, i}$$：$$u$$ 的子树切了 $$i$$ 条边都合法的情况下，且连接着 $$u$$ 的连通块**没有**黑色点。

这里将转移式留给读者自行练习。

----

因此，整题可以在 $$O(n^{k+1})$$ 的时间内通过，若采用树 DP 的话可能是 $$O(kn^{k+1})$$ 或 $$O(k^2n^{k+1})$$，但都无伤大雅。

----

一份可以通过整题的解答，使用：
- Tree Hash 实现两棵树相似的检查。
- 并查集较为偷懒地进行染色。
- 树 DP 统计 $$F_2$$ 的种类数。

```cpp
#include <iostream>
#include <vector>
#include <utility>
#include <numeric>
#include <algorithm>
#include <random>
using namespace std;

const int MAXN = 305;

struct DSU 
{
    int boss[MAXN];
    void init(int n)
    {
        iota(boss + 1, boss + n + 1, 1);
    }
    int get_boss(int x)
    {
        if (boss[x] == x) return x;
        return boss[x] = get_boss(boss[x]);
    }
    bool Union(int x, int y)
    {
        x = get_boss(x), y = get_boss(y);
        if (x == y) return false;
        boss[x] = y;
        return true;
    }
} dsu1, dsu2;

unsigned long long seed;
unsigned long long shift(unsigned long long x) 
{
    x ^= x << 13; 
    x ^= x >> 7;
    x ^= x << 17;
    return x;
}

unsigned long long base[MAXN];
int vis[MAXN];

unsigned long long dfs(int u, int f, const vector<int> *G, const int &n, const int &boss) 
{
    vis[u] = 1;
    if (u <= n && u != f) 
    {
        if (boss) dsu1.Union(u, boss); 
        return base[u];
    }
    if (G[u].size() == 1 && u != f) return 0; 
    unsigned long long sum = 0;
    vector<unsigned long long> child;
    for (int i : G[u])
        if (i != f)
        {
            unsigned long long res = dfs(i, u, G, n, boss);
            if (res != 0)
                child.push_back(res);
        }
    if (int(child.size()) > 1) sum += seed;
    for (auto v : child)
    {
        if (int(child.size()) > 1)
            v = shift(v);
        sum += v;
    }       
    return sum;
}

vector<pair<int, int>> T1_edges;
vector<int> T2[MAXN], F1[MAXN], F2[MAXN], SG[MAXN];
int pa2[MAXN], in2[MAXN], out2[MAXN], dft2, stk[MAXN], stktp;
pair<int, int> dp[MAXN][5];

void cal(int u, int f, const int &k)
{
    for (int i = 0; i <= k; i++)
        dp[u][i] = make_pair(0, 0);
    if (vis[u]) dp[u][0].second = 1;
    else dp[u][0].first = 1;
    for (int i : SG[u])
        if (i != f) 
        {
            cal(i, u, k);
            for (int a = 0; a <= k + 1; a++)
                dp[0][a] = make_pair(0, 0);
            for (int a = 0; a <= k; a++)
                for (int b = 0; a + b <= k; b++)
                {
                    dp[0][a + b].first += dp[u][a].first * dp[i][b].first;
                    dp[0][a + b + 1].first += dp[u][a].first * (dp[i][b].first + dp[i][b].second);
                    dp[0][a + b].second += dp[u][a].first * dp[i][b].second;
                    dp[0][a + b].second += dp[u][a].second * dp[i][b].first;
                    dp[0][a + b + 1].second += dp[u][a].second * (dp[i][b].first + dp[i][b].second);
                }
            for (int a = 0; a <= k; a++)
                dp[u][a] = dp[0][a];
        }
}

void pre(int u, int f, const int &n)
{
    in2[u] = ++dft2, pa2[u] = f;
    if (u <= n)
        stk[++stktp] = u;
    for (int i : T2[u])
        if (i != f)
            pre(i, u, n);
    out2[u] = dft2;
}

bool ancestor2(int u, int v)
{
    return in2[u] <= in2[v] && out2[u] >= out2[v];
}

bool handle(vector<int> group)
{
    int lca = group[0];
    while (!ancestor2(lca, group.back()))
        lca = pa2[lca];
    if (vis[lca]) return false;
    vis[lca] = 1;
    for (int i : group)
        for (; i != lca; i = dsu2.get_boss(i))
        {
            if (vis[i]) return false;
            vis[i] = 1;
            F2[i].push_back(pa2[i]);
            F2[pa2[i]].push_back(i);
            dsu2.Union(i, pa2[i]);
        }
    return true;
}

unsigned long long val[MAXN];
vector<int> group[MAXN];

int solve(int n, int m1, int m2, int k)
{
    vector<int> mask(n + m1 - 1);
    for (int i = 1; i <= k; i++)
        mask[n + m1 - 1 - i] = 1;
    int ans = 0;

    auto check = [&]()
    {
        for (int i = 1; i <= n + m1; i++)
            F1[i].clear(), vis[i] = 0;
        for (int i = 1; i <= n; i++)
            group[i].clear();

        dsu1.init(n);
        for (int i = 0; i < n + m1 - 1; i++)
            if (!mask[i])
            {
                auto [u, v] = T1_edges[i];
                F1[u].push_back(v);
                F1[v].push_back(u);
            }
        for (int i = 1; i <= n; i++)
        {
            if (vis[i]) continue;
            val[i] = dfs(i, i, F1, n, i);
        }
        for (int i = 1; i <= n; i++)
        {
            group[dsu1.get_boss(stk[i])].push_back(stk[i]);
        }
        dsu2.init(n + m2);
        for (int i = 1; i <= n + m2; i++)
            vis[i] = 0, F2[i].clear();
        for (int i = 1; i <= n; i++)
        {
            if (dsu1.get_boss(i) == i)
            {
                if (!handle(group[i])) return 0;
                unsigned long long res = dfs(i, i, F2, n, 0);
                if (res != val[i]) return 0;
            }
        }
        for (int i = 1; i <= n + m2; i++)
            SG[i].clear(), group[i].clear(), vis[i] = 0;
        for (int i = 1; i <= n + m2; i++) 
            group[dsu2.get_boss(i)].push_back(i);
        for (int i = 1; i <= n + m2; i++)
        {
            if (dsu2.get_boss(i) != i) continue;
            vis[i] = 1;
            for (int j : group[i])
                for (int p : T2[j])
                    if (!vis[dsu2.get_boss(p)])
                    {
                        SG[i].push_back(dsu2.get_boss(p));
                        vis[dsu2.get_boss(p)] = 1;
                    }
            vis[i] = 0;
            for (int j : group[i])
                for (int p : T2[j])
                    vis[dsu2.get_boss(p)] = 0;
        }
        for (int i = 1; i <= n; i++)
            vis[dsu2.get_boss(i)] = 1;
        cal(dsu2.get_boss(1), dsu2.get_boss(1), k);
        return dp[dsu2.get_boss(1)][k].second;
    };

    do 
    {
        ans += check();
    } while (next_permutation(mask.begin(), mask.end()));
    return ans;
}

int main() 
{
    ios::sync_with_stdio(0), cin.tie(0);
    int n, m1, m2, k;
    cin >> n >> m1 >> m2 >> k;
    mt19937_64 rnd(20231208);
    seed = rnd();
    for (int i = 1; i <= n; i++)
        base[i] = rnd();
    for (int i = 1; i < n + m1; i++)
    {
        int u, v;
        cin >> u >> v;
        T1_edges.emplace_back(u, v);
    }
    for (int i = 1; i < n + m2; i++)
    {
        int u, v;
        cin >> u >> v;
        T2[u].push_back(v);
        T2[v].push_back(u);
    }
    pre(1, 1, n);
    for (int i = 0; i <= k; i++)
    {
        int res = solve(n, m1, m2, i);
        if (res > 0)
        {
            cout << i << "\n";
            if (i) cout << res << "\n";
            return 0;
        }
    }
    cout << "-1\n";
}
```
