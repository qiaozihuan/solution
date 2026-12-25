# 题意简述

有 $n$ 个位置，每个位置需要选择 `A/B/C` 中的一种。普通位置会禁止一种选择，另有 $d\le8$ 个位置允许任意选择。

给定 $m$ 条形如“第 $i$ 个位置选择 $h$，则第 $j$ 个位置必须选择 $k$”的限制，求任意一组合法方案，或判断无解。

# 思路

普通位置只有两种选择，可以直接用一个布尔变量表示。通常的做法是枚举每个 `x` 位置额外禁止哪种车型，将整个问题转化为 2-SAT，复杂度为 $O(2^d(n+m))$。

这些枚举之间，变化的限制只涉及 `x` 位置。因此，可以预处理普通位置对它们的影响，让整个搜索只在 $O(d)$ 个节点上进行。

**先建立一个暂时不要求 `x` 必须选车的 2-SAT。**

对于普通位置，将两种允许的车型分别表示为一个布尔变量的正、反文字。对于 `x` 位置，则为三种车型分别建立布尔变量 $A_i,B_i,C_i$，表示是否选择对应车型。对任意两种不同车型 $h,k$，加入 $h_i\to\neg k_i$，保证至多选择一种；“至少选择一种”稍后通过搜索补上。

题目的每条规则 $p\to q$ 按照以下方式处理：

- 如果前件对应的车型被地图禁止，那么前件恒假，这条规则可以忽略。
- 如果只有后件对应的车型被禁止，那么必须令前件为假，加入 $p\to\neg p$。
- 否则加入 $p\to q$ 和逆否边 $\neg q\to\neg p$。

记得到的蕴含图为 $G$。先跑一次 Tarjan，如果某个文字与其否定属于同一个强连通分量，那么即使尚未要求所有 `x` 选车也已经无解，直接输出 `-1`。

接下来，将 `x` 对应的 $6d$ 个正、反文字称为**特殊文字**，它们组成的集合记为 $T$。建立一张只包含 $T$ 的小图：当且仅当原图中存在路径 $u\leadsto v$ 时，在小图中加入 $u\to v$。以后搜索时加入的边，都只连接特殊文字。

**只在小图上判断新增限制是否可行，是充分且必要的。**

首先，新增限制后，任意两个特殊文字间的路径，都能拆成原图路径与新增边交替连接。把原图路径替换成小图中的一条边，就得到小图中的路径；反向展开也成立。因此，两张图在特殊文字之间的可达关系完全一致。

如果大图出现新的矛盾，即某个 $u,\neg u$ 进入同一个强连通分量，那么这个分量一定包含新增边，否则原图就已经无解。因此，其中包含某个特殊文字 $p$。蕴含图中每条路径都有对应的逆否路径，所以包含 $u,\neg u$ 的强连通分量也会同时包含 $p,\neg p$。于是，小图同样能够发现矛盾。反过来，小图中的矛盾显然也能在大图中展开。

现在需要求出初始小图的可达关系。因为 $6d\le48$，一个 `unsigned long long` 就能存下特殊文字的任意子集。对原图的每个强连通分量 $C$，记录它能到达的特殊文字集合 $R_C$。设 $B_C$ 为分量内部的特殊文字集合，则有 $R_C=B_C\cup\bigcup_{C\to D,\ C\ne D}R_D$。

Tarjan 按照缩点图的逆拓扑序弹出强连通分量，因此弹出 $C$ 时，它的所有后继分量都已经处理完毕。遍历 $C$ 内各点的出边，将后继集合按位或起来即可。这样，所有集合能在 $O(n+m)$ 时间内算出。对于每个特殊文字 $u$，令 $r[u]=R_{\operatorname{SCC}(u)}$，便得到了初始小图的传递闭包。这里包含长度为零的路径，即 $u\in r[u]$。

**然后对每个 `x` 只分两支。** 暂时省略位置下标，分别加入：

- $A\lor C$，即允许选择 `A/C`；
- $B\lor C$，即允许选择 `B/C`。

由于已经限制了至多选择一种，每一支都会使这个位置恰好选择一种车型。任何合法方案也至少属于一支：选择 `A` 时进入第一支，选择 `B` 时进入第二支，选择 `C` 时两支都可以。因此，搜索不会遗漏合法方案，搜索树共有 $O(2^d)$ 个节点。

每次分支只增加两条蕴含边，可以**增量维护传递闭包**。假设加入一条边 $u\to v$，新增的可达路径删去环后，只需要经过这条新边一次。因此，只需将所有原本能够到达 $u$ 的节点 $x$，更新为 $r[x]\gets r[x]\cup r[v]$，其他行保持不变。这只需扫描 $6d$ 行，耗时 $O(d)$。连续处理两条边后，检查是否存在互补文字互相可达；如果存在，当前分支无解，否则继续搜索。每层保存一份数组，供另一支恢复使用。

找到成功分支后，将对应的限制加入原图，再跑一次 Tarjan，按照普通 2-SAT 的方法恢复完整方案。若所有分支均失败，则原问题无解。对于 $d=0$，直接使用第一次 Tarjan 得到的方案即可。

# 复杂度分析

以下将一次 64 位按位运算视为 $O(1)$。本题 $6d\le48$，每个可达集合确实只占一个 64 位整数。

原图共有 $2n+4d$ 个节点、$O(m+d)$ 条边，两次 Tarjan 及可达集合预处理共耗时 $O(n+m)$。

搜索树共有 $O(2^d)$ 个节点，每个节点复制数组、增量加边、检查矛盾都需要 $O(d)$ 时间。因此，总时间复杂度为 **$O(n+m+d2^d)$**，空间复杂度为 **$O(n+m+d^2)$**。

# 参考代码

特殊文字按每组 `A、非 A、B、非 B、C、非 C` 编号；所有文字的互补节点均为其编号异或 $1$。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

using ull = unsigned long long;

const int N = 50000 + 5;
const int M = 100000 + 5;
const int V = N * 2 + 50;
const int E = M * 2 + 100;

int n, d, m, k, vc, mp[N][3], opt[10];
int head[V], to[E], ne[E], tot;
int dfn[V], low[V], id[V], stk[V], top, cdfn, cid;
ull reach[V], r[10][48];

inline void add(int u, int v) {
    to[++tot] = v;
    ne[tot] = head[u];
    head[u] = tot;
}

// -1 表示该车型不能在当前位置使用。
inline void imply(int u, int v) {
    if(u < 0 || u == v) return;
    if(v < 0 || v == (u ^ 1)) {
        add(u, u ^ 1);
    } else {
        add(u, v);
        add(v ^ 1, u ^ 1);
    }
}

bool tarjan(int u) {
    dfn[u] = low[u] = ++cdfn;
    stk[++top] = u;
    for(int e = head[u]; e; e = ne[e]) {
        int v = to[e];
        if(!dfn[v]) {
            if(!tarjan(v)) return false;
            low[u] = min(low[u], low[v]);
        } else if(!id[v]) {
            low[u] = min(low[u], dfn[v]);
        }
    }
    if(low[u] == dfn[u]) {
        ++cid;
        int last = top, v;
        ull mask = 0;
        do {
            v = stk[top--];
            id[v] = cid;
            if(id[v ^ 1] == cid) return false;
            if(v < k) mask |= 1ULL << v;
        } while(v != u);

        // 其他后继 SCC 的可达集合已经算好。
        for(int i = top + 1; i <= last; i++) {
            for(int e = head[stk[i]]; e; e = ne[e]) {
                int c = id[to[e]];
                if(c != cid) mask |= reach[c];
            }
        }
        reach[cid] = mask;
    }
    return true;
}

// r[p] 已是传递闭包，加入一条边后增量更新。
void addedge(int p, int u, int v) {
    if(r[p][u] >> v & 1ULL) return;
    ull mask = r[p][v];
    for(int i = 0; i < k; i++) {
        if(r[p][i] >> u & 1ULL) r[p][i] |= mask;
    }
}

bool bad(int p) {
    for(int i = 0; i < k; i += 2) {
        if((r[p][i] >> (i ^ 1) & 1ULL) &&
           (r[p][i ^ 1] >> i & 1ULL)) {
            return true;
        }
    }
    return false;
}

bool dfs(int p) {
    if(p == d) return true;
    int c = p * 6 + 4;
    for(int t = 0; t < 2; t++) {
        int a = p * 6 + t * 2;
        memcpy(r[p + 1], r[p], sizeof(ull) * k);

        // 分别加入 A 或 C、B 或 C。
        addedge(p + 1, a ^ 1, c);
        addedge(p + 1, c ^ 1, a);
        if(bad(p + 1)) continue;

        opt[p] = a;
        if(dfs(p + 1)) return true;
    }
    return false;
}

void main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> d;
    string s;
    cin >> s;
    s = " " + s;

    k = vc = 6 * d;
    int cnt = 0;
    for(int i = 1; i <= n; i++) {
        if(s[i] == 'x') {
            for(int c = 0; c < 3; c++) {
                mp[i][c] = cnt * 6 + c * 2;
            }
            ++cnt;
        } else {
            int c = s[i] - 'a';
            mp[i][c] = -1;
            mp[i][(c + 1) % 3] = vc++;
            mp[i][(c + 2) % 3] = vc++;
        }
    }

    // x 位置暂时只加入“至多选一种”的限制。
    for(int i = 0; i < d; i++) {
        for(int a = 0; a < 3; a++) {
            for(int b = a + 1; b < 3; b++) {
                int u = i * 6 + a * 2;
                int v = i * 6 + b * 2;
                add(u, v ^ 1);
                add(v, u ^ 1);
            }
        }
    }

    cin >> m;
    for(int i = 1; i <= m; i++) {
        int a, b;
        char x, y;
        cin >> a >> x >> b >> y;
        imply(mp[a][x - 'A'], mp[b][y - 'A']);
    }

    for(int i = 0; i < vc; i++) {
        if(!dfn[i] && !tarjan(i)) {
            cout << "-1\n";
            return;
        }
    }
    for(int i = 0; i < k; i++) r[0][i] = reach[id[i]];

    if(!dfs(0)) {
        cout << "-1\n";
        return;
    }

    if(d) {
        // 将成功分支的限制补回原图，恢复完整方案。
        for(int i = 0; i < d; i++) {
            int a = opt[i], c = i * 6 + 4;
            add(a ^ 1, c);
            add(c ^ 1, a);
        }

        memset(dfn, 0, sizeof(int) * vc);
        memset(id, 0, sizeof(int) * vc);
        top = cdfn = cid = 0;
        for(int i = 0; i < vc; i++) {
            if(!dfn[i] && !tarjan(i)) {
                cout << "-1\n";
                return;
            }
        }
    }

    string ans(n, ' ');
    for(int i = 1; i <= n; i++) {
        for(int c = 0; c < 3; c++) {
            int u = mp[i][c];
            if(u >= 0 && id[u] < id[u ^ 1]) {
                ans[i - 1] = char('A' + c);
                break;
            }
        }
    }
    cout << ans << '\n';
}

}

int main() {
    z::main();
    return 0;
}
```
