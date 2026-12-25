### 思路

用状态

$$
(a_1,a_2,b_1,b_2,t)
$$

表示四名英雄的当前生命值以及轮到哪一方行动，其中生命值降到 $0$ 以下时统一记为 $0$，$t=0$ 表示 Alice 行动，$t=1$ 表示 Bob 行动。

定义 `dfs` 的返回值表示：从当前状态开始，双方都采用最优策略时，Alice 是否必胜。

如果 B1、B2 都已经阵亡，立即返回真；如果 A1、A2 都已经阵亡，立即返回假。每次行动至少会让一名英雄的生命值减少一个正数，因此四名英雄的生命值之和严格下降，状态之间不存在环，可以直接使用记忆化搜索。

Alice 行动时，只要存在一种攻击方式能进入 Alice 必胜的状态，她就会选择这种方式。因此 Alice 的回合对所有后继状态取逻辑或。Bob 行动时，只有当 Bob 的每一种行动都会进入 Alice 必胜状态，Alice 才能保证获胜，因此 Bob 的回合对后继状态取逻辑与：

$$
W(s,t)=
\begin{cases}
\displaystyle\bigvee_{s'\in\operatorname{next}(s)}W(s',1),
&t=0,\\[6pt]
\displaystyle\bigwedge_{s'\in\operatorname{next}(s)}W(s',0),
&t=1.
\end{cases}
$$

生成后继状态时，让己方每名存活英雄独立选择一名存活的敌方英雄。己方和敌方都各有两名英雄，所以每个状态最多生成 $4$ 个后继状态。完全相同的结果只保留一次。

还可以删去被另一种行动完全支配的结果。假设同一回合的两种行动分别使敌方生命值变成 $(x_1,x_2)$ 和 $(y_1,y_2)$，并且 $x_1\le y_1$、$x_2\le y_2$，那么第一种行动不会比第二种差：它让两名敌人的生命值都不更多。无论当前行动方是 Alice 还是 Bob，行动方都希望尽快击杀对方，所以只需保留生命值二元组中按坐标比较极小的结果。

即使这样，四个生命值各有约 $100$ 种取值，直接记忆化仍可能访问很多状态。进一步利用游戏的单调性：

- 增加 A1 或 A2 的生命值，不会让 Alice 从必胜变成必败；
- 减少 B1 或 B2 的生命值，也不会让 Alice 从必胜变成必败。

原因是 Alice 可以沿用原状态中的策略。Alice 的英雄更晚阵亡、Bob 的英雄更早阵亡，只会增加 Alice 的可行动英雄或减少 Bob 的可行动英雄，不会让原有的攻击策略失效。

将状态的四个生命值转换为

$$
z=(a_1,a_2,99-b_1,99-b_2).
$$

这样，任意一个坐标增大都表示状态变得对 Alice 更有利。固定另外三个坐标和当前行动方后，胜负关于剩余坐标是单调的：较小的一段为 Alice 必败，较大的一段为 Alice 必胜。

对于每条这样的一维序列，维护：

- 已知必胜状态中最小的坐标；
- 已知必败状态中最大的坐标加一。

设当前坐标为 $z_k$。如果它不小于某个已知必胜坐标，可以直接判定当前状态必胜；如果它小于“最大已知必败坐标加一”，可以直接判定当前状态必败。只有落在两条已知边界之间的状态才继续搜索。

每次完整求出一个状态后，分别用它更新四个坐标方向上的胜负边界。这里的边界只使用已经被完整求出的状态，不把通过单调性推导出的状态再次加入边界，因此不会产生循环论证。

精确状态使用哈希表记忆化。因为同一个四元组可能分别在 Alice 回合和 Bob 回合出现，所以每个哈希表元素用四个二进制位记录两个行动方的“是否已经计算”和“计算结果”。

最后分别计算初始状态下 `turn=0` 与 `turn=1` 的结果：

- 两个结果都为真，Alice 无论先后手都获胜；
- 两个结果都为假，Bob 无论先后手都获胜；
- 两个结果不同，胜者取决于谁先手。

### 复杂度分析

设一组数据中实际被完整搜索并写入记忆化表的四维状态数为 $S$。

每个状态最多生成 $4$ 个行动，行动去重、支配判断和四个方向的单调性查询都是常数规模操作。使用开放寻址哈希表后，单组数据的期望时间复杂度为 $O(S)$。

不考虑剪枝时，四个生命值各有 $100$ 种取值，最坏状态数为 $O(100^4)$。单调性剪枝会跳过大片处于胜负区域内部的状态，只搜索胜负分界附近的状态。

单调性边界需要为两个行动方、四个坐标方向分别维护两个大小为 $100^3$ 的数组，因此占用 $O(100^3)$ 空间。记忆化哈希表占用 $O(S)$ 空间，总空间复杂度为 $O(100^3+S)$。

由于每次行动都会使四名英雄的总生命值至少减少 $1$，递归深度不超过初始总生命值，最大不超过 $396$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Solver {
    int da[2][2], db[2][2];
    unordered_map<uint32_t, unsigned char> mp;
    array<array<vector<unsigned char>, 4>, 2> win, lose;

    Solver() {
        mp.max_load_factor(0.7f);
        mp.reserve(1 << 16);
        for (int t = 0; t < 2; ++t)
            for (int k = 0; k < 4; ++k) {
                win[t][k].assign(1000000, 100);
                lose[t][k].assign(1000000, 0);
            }
    }

    static uint32_t enc(int a1, int a2, int b1, int b2) {
        return ((a1 * 100 + a2) * 100 + b1) * 100 + b2;
    }

    static int cut(const int z[4], int p) {
        int s = 0;
        for (int i = 0; i < 4; ++i)
            if (i != p) s = s * 100 + z[i];
        return s;
    }

    // 四个坐标均处理成越大越有利于 Alice。
    int ask(int a1, int a2, int b1, int b2, int t) {
        int z[4] = {a1, a2, 99 - b1, 99 - b2};
        for (int k = 0; k < 4; ++k) {
            int s = cut(z, k);
            if (z[k] >= win[t][k][s]) return 1;
            if (z[k] < lose[t][k][s]) return 0;
        }
        return -1;
    }

    void add(int a1, int a2, int b1, int b2, int t, bool w) {
        int z[4] = {a1, a2, 99 - b1, 99 - b2};
        for (int k = 0; k < 4; ++k) {
            int s = cut(z, k);
            if (w)
                win[t][k][s] = min<int>(win[t][k][s], z[k]);
            else
                lose[t][k][s] = max<int>(lose[t][k][s], z[k] + 1);
        }
    }

    // 枚举攻击分配，并删去被其他结果完全支配的状态。
    int go(int x1, int x2, int y1, int y2, int d[2][2],
           array<pair<int, int>, 4> &res) {
        int at[2], tg[2], ac = 0, tc = 0;
        if (x1 > 0) at[ac++] = 0;
        if (x2 > 0) at[ac++] = 1;
        if (y1 > 0) tg[tc++] = 0;
        if (y2 > 0) tg[tc++] = 1;

        int ways = 1, cnt = 0;
        for (int i = 0; i < ac; ++i) ways *= tc;
        for (int s = 0; s < ways; ++s) {
            int cur = s, hp[2] = {y1, y2};
            for (int i = 0; i < ac; ++i) {
                int j = cur % tc;
                cur /= tc;
                hp[tg[j]] = max(0, hp[tg[j]] - d[at[i]][tg[j]]);
            }

            pair<int, int> now = {hp[0], hp[1]};
            bool same = false;
            for (int i = 0; i < cnt; ++i)
                if (res[i] == now) same = true;
            if (!same) res[cnt++] = now;
        }

        int n = 0;
        for (int i = 0; i < cnt; ++i) {
            bool bad = false;
            for (int j = 0; j < cnt; ++j)
                if (i != j && res[j].first <= res[i].first
                           && res[j].second <= res[i].second)
                    bad = true;
            if (!bad) res[n++] = res[i];
        }

        sort(res.begin(), res.begin() + n, [](auto x, auto y) {
            return x.first + x.second < y.first + y.second;
        });
        return n;
    }

    // 返回当前状态下 Alice 是否必胜，t=0 表示 Alice 行动。
    bool dfs(int a1, int a2, int b1, int b2, int t) {
        if (b1 == 0 && b2 == 0) return true;
        if (a1 == 0 && a2 == 0) return false;

        uint32_t s = enc(a1, a2, b1, b2);
        int sh = t * 2;
        auto it = mp.find(s);
        if (it != mp.end() && ((it->second >> sh) & 1))
            return (it->second >> (sh + 1)) & 1;

        int k = ask(a1, a2, b1, b2, t);
        if (k != -1) return k;

        array<pair<int, int>, 4> nxt;
        bool ans = (t == 1);
        if (t == 0) {
            int n = go(a1, a2, b1, b2, da, nxt);
            for (int i = 0; i < n; ++i)
                if (dfs(a1, a2, nxt[i].first, nxt[i].second, 1)) {
                    ans = true;
                    break;
                }
        } else {
            int n = go(b1, b2, a1, a2, db, nxt);
            for (int i = 0; i < n; ++i)
                if (!dfs(nxt[i].first, nxt[i].second, b1, b2, 0)) {
                    ans = false;
                    break;
                }
        }

        auto &v = mp[s];
        v |= 1 << sh;
        if (ans) v |= 1 << (sh + 1);
        add(a1, a2, b1, b2, t, ans);
        return ans;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T;
    cin >> T;
    while (T--) {
        int a1, a2, b1, b2;
        Solver s;
        cin >> a1 >> a2 >> b1 >> b2;
        cin >> s.da[0][0] >> s.da[0][1]
            >> s.da[1][0] >> s.da[1][1];
        cin >> s.db[0][0] >> s.db[0][1]
            >> s.db[1][0] >> s.db[1][1];

        bool x = s.dfs(a1, a2, b1, b2, 0);
        bool y = s.dfs(a1, a2, b1, b2, 1);
        if (x && y) cout << "Alice wins\n";
        else if (!x && !y) cout << "Bob wins\n";
        else cout << "It depends\n";
    }
    return 0;
}
```
