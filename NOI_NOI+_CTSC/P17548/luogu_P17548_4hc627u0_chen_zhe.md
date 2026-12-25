### 思路

如果知道所有边，本题就是拓扑序上的最长路 DP：令 $dp_v$ 为以顶点 $v$ 结尾的最长路径顶点数，并记录取得最优值的前驱。我们仍按这个方向求解，只是把“枚举全部入边”改为集合询问。黑点可以直接询问入边：把编号更小的白点按 $dp$ 从大到小排序，再二分“前多少个候选中已经存在一条入边”。第一个出现入边的位置，对应一个 $dp$ 最大的前驱。把不存在入边的情况作为虚拟的最后一个位置一并二分，最多需要 $\lceil\log_2(m+1)\rceil$ 次询问。

困难在于白点不能主动询问多个黑点的入边。我们反过来，让一批已经确定的黑点向一批白点更新状态。将这些黑点按 $dp$ 降序处理，对当前黑点询问所有尚未处理的白点：如果没有出边，就换下一个黑点；如果有，就把候选集合二分，每次询问其中一半，保留一定含有邻点的一半，最终定位一个白点。用当前黑点更新它，随后把它从这一批候选中删去，再继续找下一个邻点。由于黑点按 $dp$ 降序处理，每个白点第一次被找到时，得到的已经是这一批黑点中的最佳转移，所以删去它是安全的。

为了在状态确定后及时完成这些批量转移，对编号区间进行分治。处理 $[l,r)$ 时，先递归求出左半段的 DP，再用左半段黑点批量更新右半段白点，最后递归右半段。到达叶子时，如果顶点是黑点，就执行前面介绍的入边二分；如果是白点，它需要的黑点转移已经在祖先分治区间中全部收到。整个递归的处理顺序与拓扑序一致，因此黑点询问的白点状态都已确定，每条黑到白的边也会在两个端点第一次分到左右两边时被考虑。更新时始终取最大值，记录的前驱又都经过真实边的询问确认，所以最后还原出的路径合法且最长。

询问次数需要单独证明，不能只看渐近复杂度。程序将编号范围固定补齐到 $512=2^9$，超过 $N$ 的位置全部忽略，因为题目保证 $N\le500$。每个黑点收集入边最多花 $9$ 次；向白点分发时，每一层最多有一次“当前集合中没有邻点”的回答，也就是再花至多 $9$ 次。于是这两部分合计至多为每个黑点 $18$ 次。

所有肯定的出边询问以及随后的二分，则记在最终找到的那个白点上。若这一层右半区间的容量为 $2^{j-1}$，查找至多需要 $1+(j-1)=j$ 次询问；同一白点在该层只会被找到一次，而且它必须位于右半区间。对一个从零开始的编号 $s$，设其第 $j$ 位二进制为 $b_j(s)$，那么白点贡献不超过 $\sum_{j=0}^8(j+1)b_j(s)$。不管每个位置是什么颜色，总询问数都至多为

$$
\sum_{s=0}^{511}\max\left(18,\sum_{j=0}^{8}(j+1)b_j(s)\right)=12348<15000.
$$

这个数可以直接枚举 $512$ 个九位二进制编号复算；等价地，求出 $\prod_{j=1}^9(1+x^j)$ 的系数 $c_t$，再计算 $\sum_t c_t\max(18,t)$。因此上界对所有隐藏图都成立。程序每次使用 `endl` 输出并刷新缓冲区，接收到非法或结束响应时停止，输出最终答案后立即结束。

### 复杂度分析

记补齐后的分治范围为 $M$，本实现固定 $M=512$。询问次数为 $O(N\log^2M)$，每次构造并输出一个长度为 $N$ 的字符串，故这部分时间为 $O(N^2\log^2M)$；黑点收集转移时对候选排序共需 $O(N^2\log N)$ 时间，也被前者覆盖。加上递归开销，总时间为 $O(N^2\log^2M+M)$，空间为 $O(N+\log M)$。若把 $M$ 取为不小于 $N$ 的最小二次幂，可写成 $O(N^2\log^2N)$ 时间和 $O(N)$ 空间。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int n;
vector<int> color, dp, pre;

int ask(const string &type, int u, const vector<int> &v, int l, int r) {
    if (l == r) return 0;
    string s(n, '0');
    for (int i = l; i < r; ++i) s[v[i]] = '1';
    cout << type << ' ' << u + 1 << ' ' << s << endl;
    int ans;
    if (!(cin >> ans) || ans < 0) exit(0);
    return ans;
}

void solve(int l, int r) {
    if (l >= n) return;
    if (r - l == 1) {
        if (color[l] == 0) return;
        vector<int> v;
        for (int i = 0; i < l; ++i) if (color[i] == 0) v.push_back(i);
        sort(v.begin(), v.end(), [](int x, int y) { return dp[x] > dp[y]; });
        // 查找第一个使前缀包含入边的下标，v.size() 表示不存在入边。
        int lo = 0, hi = v.size();
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            if (ask("in", l, v, 0, mid + 1)) hi = mid;
            else lo = mid + 1;
        }
        if (lo < (int)v.size()) {
            dp[l] = dp[v[lo]] + 1;
            pre[l] = v[lo];
        }
        return;
    }
    int mid = (l + r) / 2;
    solve(l, mid);
    vector<int> black, white;
    for (int i = l; i < min(mid, n); ++i) if (color[i] == 1) black.push_back(i);
    for (int i = mid; i < min(r, n); ++i) if (color[i] == 0) white.push_back(i);
    sort(black.begin(), black.end(), [](int x, int y) { return dp[x] > dp[y]; });
    for (int u : black) {
        while (!white.empty() && ask("out", u, white, 0, white.size())) {
            int lo = 0, hi = white.size();
            while (hi - lo > 1) {
                int m = (lo + hi) / 2;
                if (ask("out", u, white, lo, m)) hi = m;
                else lo = m;
            }
            int v = white[lo];
            if (dp[v] < dp[u] + 1) {
                dp[v] = dp[u] + 1;
                pre[v] = u;
            }
            // 黑点按 dp 降序处理，此白点无需再由当前左半区间更新。
            white[lo] = white.back();
            white.pop_back();
        }
    }
    solve(mid, r);
}

int main() {
    cin >> n;
    color.resize(n);
    dp.assign(n, 1);
    pre.assign(n, -1);
    for (int &x : color) cin >> x;
    solve(0, 512);
    int u = max_element(dp.begin(), dp.end()) - dp.begin();
    vector<int> ans;
    for (; u != -1; u = pre[u]) ans.push_back(u + 1);
    reverse(ans.begin(), ans.end());
    cout << "! " << ans.size();
    for (int v : ans) cout << ' ' << v;
    cout << endl;
}
```
