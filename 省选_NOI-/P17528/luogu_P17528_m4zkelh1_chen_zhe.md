直接在圆上考虑匹配，会同时遇到相邻边和跨过半个圆的边。把相对的两个位置 $i,i+N$ 放成同一列，就得到宽度只有二的图：同列可以配对，同一行的相邻两列也可以配对。圆周首尾的连接则变成末列上方到首列下方、末列下方到首列上方的两条边。先枚举这两条边是否选中；选中边必须两端都有人，并将端点提前占用。这样剩下的部分可以从左到右逐列处理。

一列与前面发生联系的方式只有两条横边，因此用两位状态 `in` 表示从上一列接过来的匹配。确认这些端点有人且没有被首尾边占用后，再从本列剩余的人中枚举 `out`，表示向下一列接出的匹配。如果剩余两人都没向右接，就应当把他们在本列配成一对：对于相同的 `out`，这不会影响后面，却比留着不配多一对。其他情况没有可以再加入的同列配对。

DP 为每种状态维护“最多配了多少对”和“达到这个数量有多少种方案”。转移值更大时覆盖，相等时累加方案数。首尾边的对数放入初始状态，普通横边在左端列加入对数，同列边立即加入对数，最后一列只允许 `out=0`。所有选择都只使用剩余端点，因此产生的匹配合法；每个匹配又唯一决定首尾选择以及每列的 `in,out`，因此不会被重复统计。不同首尾选择的最终答案也用同样的取最大、相等求和规则合并。

有一个小规模例外需要提前处理：$N=1,2$ 时，某些不同类型的边实际是同一条边，不能作为不同方案。$N=1$ 只有一条无序边；$N=2$ 是四点完全图。设有人数为 $c$，答案的配对数为 $\lfloor c/2\rfloor$，方案数在 $c=3,4$ 时为三，其余为一。

### 复杂度分析

四种首尾选择下每列都只有常数个状态和转移，因此时间复杂度为 $O(N)$。保存字符串与每列人数状态需要 $O(N)$ 空间，滚动 DP 额外空间为 $O(1)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353, neg = -1000000000;
struct State { int val = neg, ways = 0; };
void update(State &a, int val, int ways) {
    if (val > a.val) a = {val, ways};
    else if (val == a.val) {
        a.ways += ways;
        if (a.ways >= mod) a.ways -= mod;
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    string s;
    cin >> n >> s;
    if (n <= 2) {
        int cnt = count(s.begin(), s.end(), 'o');
        cout << cnt / 2 << ' ' << (cnt >= 3 ? 3 : 1) << '\n';
        return 0;
    }
    vector<int> have(n);
    for (int i = 0; i < n; ++i) have[i] = (s[i] == 'o') | ((s[i + n] == 'o') << 1);
    int pc[4] = {0, 1, 1, 2};
    State ans;
    // cut 的第 t 位表示选择最后一列第 t 行通向首列另一行的边。
    for (int cut = 0; cut < 4; ++cut) {
        int first = ((cut & 1) << 1) | ((cut & 2) >> 1);
        if ((first & have[0]) != first || (cut & have[n - 1]) != cut) continue;
        array<State, 4> dp;
        dp[0] = {pc[cut], 1};
        for (int i = 0; i < n; ++i) {
            int mask = have[i];
            if (i == 0) mask ^= first;
            if (i == n - 1) mask ^= cut;
            array<State, 4> ndp;
            for (int in = 0; in < 4; ++in) if (dp[in].val != neg && (in & mask) == in) {
                int free = mask ^ in;
                for (int out = free;; out = (out - 1) & free) {
                    if (i != n - 1 || out == 0) {
                        int gain = pc[out] + (free == 3 && out == 0);
                        update(ndp[out], dp[in].val + gain, dp[in].ways);
                    }
                    if (out == 0) break;
                }
            }
            dp = ndp;
        }
        update(ans, dp[0].val, dp[0].ways);
    }
    cout << ans.val << ' ' << ans.ways << '\n';
}
```
