出题人题解。此题更像是启发式算法试题，如果对您造成困扰，出题人在此表示歉意。 

## 思路

若任意两个输出的四元环至多共享两个顶点，则它们不会共享一个三元组。

对每个选中环的四个三元组排序后建立哈希表：

$$
\{\text{三元组}\}\longrightarrow\{\text{输出编号}\}
$$

第二次运行即可唯一回答。

因而任务变成：从所有诱导 $C_4$ 中选 $200000$ 个，且四个三元组均不与已选环冲突。

枚举 $u$，找到所有从 $u$ 开始且长度为 $2$ 的路径。如果存在终点相同的路径，说明四元环存在。然后判断另外两条边是否不存在即可。用邻接矩阵可 $O(1)$ 判边。

对每个三元组统计被多少四元环拥有，定义四元环的冲突度为：它 $4$ 个三元组各自被多少个其他四元环共享之和。

按冲突度升序扫描，当前四元环的 $4$ 个三元组都空闲就选它，并占用这 $4$ 个三元组。

最后，考虑对答案进行增广。如果一个未选择的环与已选择的环只有一个三元组冲突，则将其替换。替换一轮之后再检测是否有新的可加入的环，将这些环加入。

进行一轮增广即可通过。

## 复杂度

图的平均度数为 $d \approx \frac{2|E|}{|V|}$，图中诱导四元环的总数为 $C$，时间复杂度为 $O(|V|^2 + |V|d^2 + C \log C)$。

出题组在本地进行了 $1000$ 组随机图测试。若将该做法能找到的四元环数量近似看作正态分布，则此做法无法通过的概率在 $10^{-10}$ 量级。若采用更多轮增广，通过率还会更高。

有趣的事实：GPT Astra 和验题人独立发现了以下做法：更精细地实现贪心策略，用优先队列动态维护冲突数最小的环。这比静态排序效果更优，以至于不需要增广就可以通过全部测试点。当然，对于该做法在随机图上能通过的置信度，出题组不作保证。

## 代码

```cpp
#include <bits/extc++.h>
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
#define vec vector
#define pb push_back
typedef array<int, 2> aii;
typedef array<int, 3> aiii;
typedef array<int, 4> a4i;
const vec<aiii> dir = {{0, 1, 2}, {0, 1, 3}, {0, 2, 3}, {1, 2, 3}};

struct chash
{
    static uint64_t u64(uint64_t x)
    {
        x += 0x9e3779b97f4a7c15;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
        return x ^ (x >> 31);
    }

    size_t operator()(uint64_t x) const
    {
        static const uint64_t rg = chrono::steady_clock::now().time_since_epoch().count();
        return u64(x + rg);
    }

    template <typename Range>
    size_t operator()(const Range &arr) const
    {
        static const uint64_t rg = chrono::steady_clock::now().time_since_epoch().count();
        uint64_t hash = 0;
        for (auto x : arr)
            hash ^= u64(x + rg) + 0x9e3779b97f4a7c15 + (hash << 6) + (hash >> 2);
        return hash;
    }
};

vec<vec<int>> g;
bitset<2001> vis[2001];
__gnu_pbds::gp_hash_table<a4i, aii, chash> mp2;
__gnu_pbds::gp_hash_table<aiii, aii, chash> mp1;
vec<a4i> rev{{0, 0, 0, 0}};
vec<array<aiii, 4>> tri;
vec<int> ans, idx;
int N = 200000, n, m;

void Thirstarfish()
{
    int cnt = 0;
    vec<vec<int>> gtemp(2001);
    vec<int> touched(2001);
    for (int u = 1; u <= n; u++)
    {
        for (auto x : g[u])
        {
            if (x <= u)
                continue;
            for (auto v : g[x])
            {
                if (v == u)
                    continue;
                if (gtemp[v].empty())
                    touched.pb(v);
                gtemp[v].pb(x);
            }
        }
        for (int v : touched)
        {
            if (v > u)
            {
                auto &gv = gtemp[v];
                int sz = (int)gv.size();
                for (int i = 0; i < sz; i++)
                    for (int j = i + 1; j < sz; j++)
                    {
                        if (vis[u][v] || vis[gv[i]][gv[j]])
                            continue;
                        a4i temp = {u, gv[i], gv[j], v};
                        sort(temp.begin(), temp.end());
                        mp2[temp] = {0, ++cnt};
                        rev.pb(temp);
                    }
            }
            gtemp[v].clear();
        }
        touched.clear();
    }

    tri.assign(cnt + 1, {});
    for (int i = 1; i <= cnt; i++)
    {
        auto &c4 = rev[i];
        tri[i][0] = {c4[0], c4[1], c4[2]};
        tri[i][1] = {c4[0], c4[1], c4[3]};
        tri[i][2] = {c4[0], c4[2], c4[3]};
        tri[i][3] = {c4[1], c4[2], c4[3]};
    }

    for (int i = 1; i <= cnt; i++)
        for (auto &t : tri[i])
            mp1[t][0]++;
    for (auto &[a, _] : mp2)
        for (auto d : dir)
            _[0] += mp1[{a[d[0]], a[d[1]], a[d[2]]}][0];

    vec<int> order(cnt);
    iota(order.begin(), order.end(), 1);
    sort(order.begin(), order.end(), [&](int i, int j)
         { return mp2[rev[i]][0] < mp2[rev[j]][0]; });

    ans.assign(cnt + 1, 0);

    for (auto idx : order)
    {
        bool f = 1;
        for (auto &t : tri[idx])
        {
            if (mp1[t][1])
                f = 0;
        }
        if (f)
        {
            ans[idx] = 1;
            for (auto &t : tri[idx])
                mp1[t][1] = idx;
        }
    }

    for (auto idx : order)
    {
        if (ans[idx])
            continue;
        int old = 0;
        bool f = 1;
        for (auto &t : tri[idx])
        {
            if (mp1[t][1])
                if (!old)
                    old = mp1[t][1];
                else
                {
                    f = 0;
                    break;
                }
        }
        if (f && old)
        {
            ans[old] = 0;
            for (auto &t : tri[old])
                mp1[t][1] = 0;
            ans[idx] = 1;
            for (auto &t : tri[idx])
                mp1[t][1] = idx;
        }
    }
    for (auto idx : order)
    {
        bool f = 1;
        for (auto &t : tri[idx])
        {
            if (mp1[t][1])
            {
                f = 0;
                break;
            }
        }
        if (f)
        {
            ans[idx] = 1;
            for (auto &t : tri[idx])
                mp1[t][1] = idx;
        }
    }

    idx.assign(N + 1, 0);
    int tot = 0, cur = 1;
    while (tot < N)
    {
        if (ans[cur])
        {
            idx[++tot] = cur;
            ans[cur] = tot;
        }
        ++cur;
    }
}

void Liuguang_Ji()
{
    cin >> N >> n >> m;
    g.assign(n + 1, {});
    for (int i = 1; i <= m; i++)
    {
        int u, v;
        cin >> u >> v;
        g[u].pb(v);
        g[v].pb(u);
        vis[u][v] = vis[v][u] = 1;
    }
    Thirstarfish();
    for (int i = 1; i <= N; i++)
    {
        for (auto b : rev[idx[i]])
            cout << b << ' ';
        cout << endl;
    }
}

void rev_retah()
{
    cin >> n >> m;
    g.assign(n + 1, {});
    for (int i = 1; i <= m; i++)
    {
        int u, v;
        cin >> u >> v;
        g[u].pb(v);
        g[v].pb(u);
        vis[u][v] = vis[v][u] = 1;
    }
    Thirstarfish();
    int q;
    cin >> q;
    while (q--)
    {
        aiii temp;
        for (auto &b : temp)
            cin >> b;
        sort(temp.begin(), temp.end());
        cout << ans[mp1[temp][1]] << endl;
    }
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    string s;
    cin >> s;
    int _ = 1;
    // cin >> _; 
    if (s == "send")
        while (_--)
            Liuguang_Ji();
    else
        while (_--)
            rev_retah();
    return 0;
}
```
