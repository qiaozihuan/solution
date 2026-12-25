## 题意简述
在一条有 $n$ 个节点、$n - 1$ 条边的链上，连 $m$ 条额外边。初始边的权值均为 $0$。你可以任选两条边，使其权值变为 $1$。最大化 $\displaystyle\sum_{x = 1}^{n} \sum_{y = 1}^{n} dis(x, y)$。

以下称原来的 $n - 1$ 条边为“链边”，$m$ 条边为“额外边”。

## 思路
首先，至少要给原链上的一条边赋值。

因为如果不这样做，那么任意两点之间都可以通过链上的边直接相连，答案就是 $0$，显然不优。

对于第二条边的位置，我们可以进行分类讨论：

### 1. 另一条边也是链边，且两条边去掉后原图分为三个连通块
什么意思，就是像这样：
```text
┌---┐   ┌---┐   ┌---┐
|   |   |   |   |   |
O---i-+-O---j-+-O---O
```
（下面的边表示链边，上面的边表示额外边，`+` 表示赋值的边）

容易看出两条边都是原图的桥。

设断开的两条边的左端点分别是 $i$ 和 $j$，则这样的答案是：
$$
2[i(j - i) + (j - i)(n - j) + 2i(n - j)]
$$
（乘两倍是因为 $x$ 到 $y$ 有贡献，$y$ 到 $x$ 也有贡献，下同）

展开合并同类项就是
$$
2(ni - i^2) + 2(nj - j^2) = 2i(n - i) + 2j(n - j)
$$
所以我们只需要对于所有的桥，求出 $2i(n - i)$，取最大的两项相加更新答案即可。

### 2. 另一条边是额外边
这种情况比较好想：
```text
┌-----+-----┐
|           |
O---O-+-O---O
```
如果点 $i$ 和点 $i + 1$ 之间的链边只被一条额外边“跨越”，那么断开这两条边就可以把原图分成两个连通块。

为什么要求“只被一条额外边跨越”呢？考虑这种情况：
```text
┌-----+-----┐
|   |```````|```|
x---O-+-O---O---y
```
即使我们把这两条边的权值都赋为 $1$，还是可以通过另外一条额外边连同两边的 $x$、$y$ 节点，无法把图分成两个连通块，贡献为 $0$。

### 3. 另一条边是链边，但去掉这两条边后原图只分为两个连通块
之所以把这种情况放在最后面，是因为它最复杂，如图：
```text
┌-----------┐
|   |```|   |
p-+-O---q-+-O
```
去掉两条边后，原图分成两个连通块。

令 $siz = q - p$，则两个连通块大小分别为 $siz$、$n - siz$。

答案为：
$$
2siz(n - siz)
$$
若枚举 $p$、$q$ 则肯定超时，所以我们考虑优化。

注意到答案为关于 $siz$ 的二次函数，当 $siz = \frac{n}{2}$ 时取到最大值，所以对于每个 $p$，二分出右边最接近 $p + \frac{n}{2}$ 的 $q$，更新答案即可。

---

至此，三种基本情况就已经分讨完毕，现在留给我们的问题就是如何判断这三种情况了。

这时我们引入一个集合 $E_i$，定义为“跨越链边 $(i, i + 1)$ 的额外边的集合”，即 $E_i = \{(x, y) \in G \mid x \le i < y \}$，其中 $G$ 表示原图所有边的集合。

情况 1 即为 $|E_i| = 0$ 的边，情况 2 即为 $|E_i| = 1$ 的边，情况 3 就是说跨越 $p$ 和 $q$ 的边是一样的，即 $E_p = E_q$。

$E_i$ 的大小好统计，用一个差分数组对每条边的起始位置 `+1`，结束位置 `-1`，最后再做前缀和即可，但难点在于如何判断 $E_p = E_q$。

如果暴力去加入、比对，则肯定超时，这里给出一个哈希的做法。

对于每条额外边，给其赋一个随机 64 位无符号整数权值，每次加入边 $(x, y)$ 时对差分数组上的 $x$、$y$ 位置分别异或这个权值，最后再对这个差分数组做前缀异或，记作 $H_i$，若 $H_p = H_q$，则认为 $E_p = E_q$。

对于所有的 $H_i$ 相等的点，我们可以开一个 `unordered_map<ull, vector<int>>`，把哈希值相等的点存下来，遍历每个哈希值的每个元素，二分查找出后面距离最接近 $\frac{n}{2}$ 的节点，更新答案即可。

## 一些实现细节
1. 哈希值一定要开 `ull`，`unsigned int` 会被卡。
2. 二分注意边界问题。
3. 实际上，$O(n \log n)$ 的二分查找可以用 $O(n)$ 的双指针法代替，但因为常数原因，跑得还不一定有二分快。

## 代码实现
::::success[AC 代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<unsigned long long> diff_hash;               // E_i 的哈希值
vector<int> diff_cnt;                               // |E_i|
unordered_map<unsigned long long, vector<int>> mp;  // 哈希值 -> 节点集合
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
long long findEdges(int n, vector<int> a, vector<int> b) {
    diff_hash.resize(n + 1);
    diff_cnt.resize(n + 1);
    int m = a.size();
    for (int i = 0; i < m; ++i) {
        int x = a[i], y = b[i];
        if (x > y) swap(x, y);
        unsigned long long w = rng();          // 随机权值
        diff_hash[x] ^= w, diff_hash[y] ^= w;  // 差分
        ++diff_cnt[x], --diff_cnt[y];
    }
    for (int i = 1; i < n; ++i) {
        diff_hash[i] ^= diff_hash[i - 1];
        diff_cnt[i] += diff_cnt[i - 1];
        mp[diff_hash[i]].push_back(i);
    }
    long long ans = 0;

    // 情况 1：
    vector<long long> bridge;
    for (int i = 1; i < n; ++i)
        if (!diff_cnt[i]) bridge.push_back(2LL * i * (n - i));
    sort(bridge.begin(), bridge.end(), greater<long long>());
    if (bridge.size() >= 2) ans = max(ans, bridge[0] + bridge[1]);

    // 情况 2：
    for (int i = 1; i < n; ++i)
        if (diff_cnt[i] == 1) ans = max(ans, 2LL * i * (n - i));

    // 情况 3：
    for (auto& it : mp) {
        const vector<int>& v = it.second;
        int sz = (int)v.size();
        for (int r = 1; r < sz; ++r) {
            long long t = 2LL * v[r] - n;
            int pos = lower_bound(v.begin(), v.begin() + r, (t + 1) / 2) - v.begin();
            if (pos < r) {
                long long siz = v[r] - v[pos];
                ans = max(ans, 2LL * siz * (n - siz));
            }
            if (pos > 0) {
                long long siz = v[r] - v[pos - 1];
                ans = max(ans, 2LL * siz * (n - siz));
            }
        }
    }

    return ans;
}
```
::::
