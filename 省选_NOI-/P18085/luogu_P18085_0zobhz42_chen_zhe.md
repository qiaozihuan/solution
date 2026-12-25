该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定一串格子名，求这 $k$ 个格子从左到右的排列，使按给定顺序访问相邻两次落点的距离之和最小。题目允许给从未访问的格子另取名字。

# 思路

相邻格子之间恰好相隔 $1$ 米，所以一段跳跃的长度就是它跨过的分界线数。先处理从未访问的格子。把这种格子从排列中抽出来挪到末尾，只会减少跨过该格子的跳跃距离。挪完以后，出现过的 $m$ 个格子紧挨在一起。只要排好它们，再在右边补上互不相同的名字，就能达到原问题的最优值。

把出现过的名字编号。每读到一对相邻且不同的名字 $u,v$，就将无向边权 $w_{uv}=w_{vu}$ 增加 $1$。现在考虑排列中某条分界线。设线左边的名字集合为 $S$，每条跨线的边恰有一个端点在 $S$ 中。这条线被跨过的总次数是 $c(S)=\sum_{u\in S,\,v\notin S}w_{uv}$，只取决于 $S$。一段跳跃每跨过一条线就向这条线贡献一次，把各条线的 $c(S)$ 加起来便得到总距离。

从左到右放格子。每放一个格子，就结算它右边的分界线。令 $f(S)$ 为放完 $S$ 中的格子时，已结算部分的最小距离，初值 $f(\varnothing)=0$。枚举 $S$ 中最后一个放进去的名字 $u$。在放入它之前，已经结算的部分可以直接取 $f(S\setminus\{u\})$，因为新结算的分界线代价恒为 $c(S)$，与更早的排列顺序无关。因此取所有 $f(S\setminus\{u\})+c(S)$ 的最小值。每一种前缀排列都被其中一次转移覆盖，每次转移也确实能拼出一个前缀。在全集处，最右侧这条额外结算的线贡献为 $0$。

计算 $c(S)$ 时，取 $u\in S$，先看少了 $u$ 的集合 $T=S\setminus\{u\}$。将 $u$ 从右侧搬到左侧，$u$ 与 $T$ 之间的边权要删去，而 $u$ 与其余右侧格子之间的边权要加上。设 $d_u=\sum_v w_{uv}$，两项合起来便是 $c(S)=c(T)+d_u-2\sum_{v\in T}w_{uv}$。用二进制掩码表示集合，删掉任意一位后掩码都会变小，因此可以按掩码递增的顺序同时算出分界线代价和 DP 值。

记下每个状态选中的最后一个名字，从全集反向删去这些名字，就能还原最优顺序。空位用还没出现过的单字母名字补齐。输入用掉的不同单字母名字最多有 $m$ 个，而有 $26$ 个字母可选，足够补满 $k-m$ 个位置。

# 复杂度分析

设 $L$ 是名字的最大长度，$m$ 是实际出现的不同名字数。读入和用有序映射统计边权需要 $O(nL\log(m+1))$ 时间。预处理分界线代价和 DP 共需 $O(m2^m)$ 时间。空间复杂度为 $O(k^2+mL+2^m)$，输入只保留当前名字和上一次访问的编号。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int k, n;
    cin >> k >> n;
    vector<vector<int>> w(k, vector<int>(k));
    vector<int> deg(k);
    map<string, int> id;
    vector<string> name;
    string s;
    int last = -1;
    for (int i = 0; i < n; ++i) {
        cin >> s;
        auto [it, fresh] = id.emplace(s, static_cast<int>(name.size()));
        if (fresh) name.push_back(s);
        int u = it->second;
        if (last != -1 && last != u) {
            ++w[last][u];
            ++w[u][last];
            ++deg[last];
            ++deg[u];
        }
        last = u;
    }

    int m = name.size();
    int all = (1 << m) - 1;
    vector<int> cut(all + 1), f(all + 1), from(all + 1);
    for (int mask = 1; mask <= all; ++mask) {
        int rest = mask & (mask - 1);
        int u = __builtin_ctz(mask);
        // 把 u 从线的右侧移到左侧，更新跨线次数。
        cut[mask] = cut[rest] + deg[u];
        for (int bits = rest; bits; bits &= bits - 1) {
            int v = __builtin_ctz(bits);
            cut[mask] -= 2 * w[u][v];
        }
        f[mask] = numeric_limits<int>::max();
        for (int bits = mask; bits; bits &= bits - 1) {
            int v = __builtin_ctz(bits);
            int cand = f[mask ^ (1 << v)] + cut[mask];
            if (cand < f[mask]) {
                f[mask] = cand;
                from[mask] = v;
            }
        }
    }

    vector<string> ans;
    for (int mask = all; mask; ) {
        int u = from[mask];
        ans.push_back(name[u]);
        mask ^= 1 << u;
    }
    reverse(ans.begin(), ans.end());
    for (char c = 'a'; static_cast<int>(ans.size()) < k; ++c) {
        string filler(1, c);
        if (!id.count(filler)) ans.push_back(filler);
    }
    for (int i = 0; i < k; ++i) {
        cout << ans[i] << (i + 1 == k ? '\n' : ' ');
    }
    return 0;
}
```
