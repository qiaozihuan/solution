该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

删去序列中的若干元素，使剩下的元素按原顺序不下降。每一段连续删除的位置单独计费，长度为 $d$ 的段产生 $d^2$ 的代价，求最小总代价。

# 思路

每保留一个位置，左边正在累积的删除段就结束了。因此可以在保留的位置上做 DP。设 $f_i$ 为处理完前 $i$ 个位置、恰好保留第 $i$ 个元素的最小代价。若 $i$ 是第一个保留的位置，代价是 $(i-1)^2$。否则设上一个保留的位置为 $j$。只要 $j<i$ 且 $h_j\le h_i$，就能在取得 $f_j$ 的方案后删除中间的 $i-j-1$ 个元素，再保留 $i$。反过来，任何保留了 $i$ 的方案都能在 $j$ 处分成这两部分。因此我们只需求所有合法 $j$ 的 $f_j+(i-j-1)^2$ 的最小值，再与 $(i-1)^2$ 取较小值。

展开平方后，可以把各个前驱的代价看作一组直线在同一个横坐标处取值。令 $x=i-1$，代价展开为 $x^2-2jx+(j^2+f_j)$。其中 $x^2$ 对所有前驱相同，直线 $j$ 的斜率是 $-2j$，截距是 $j^2+f_j$。此外，只允许使用身高不超过 $h_i$ 的直线。按身高建立树状数组，每计算完一个 $f_j$，就把直线插入更新 $h_j$ 会经过的结点。查询时把身高前缀拆成树状数组的若干结点区间，在各自的直线集合中取最小值。身高加一后作为树状数组下标，以容纳身高为零的元素。

结点收到直线的次序和原位置一致，所以斜率严格递减，可以用单调队列维护下凸包。对末尾三条直线 $a,b,c$，如果 $a,b$ 的交点在 $b,c$ 的交点右侧或与其重合，那么 $b$ 刚能追平 $a$ 时，$c$ 已经不比 $b$ 大了。往交点左边有 $a$ 可用，往右边有 $c$ 可用，因此可以移除 $b$。比较交点时直接交叉乘，斜率差中的公因子 $2$ 可以约去。截距至多为 $2n^2$，交叉乘的另一项至多为 $n$，这里用 64 位有符号整数即可。

各个结点的查询横坐标随 $i$ 递增。如果队首的下一条直线在当前横坐标处取值更小或相等，它的斜率更小，以后就一直能替代队首。跳过队首后继续比较，留下的第一条直线就是当前最优，因为凸包上相邻直线的交点从前往后严格递增。实现时直接用未展开的代价 $f_j+(x-j)^2$ 比较，省去了另加公共项的步骤。每次算出 $f_i$，也把 $i$ 当成最后一个保留位置，用 $f_i+(n-i)^2$ 更新答案。

实现中预先统计每种身高的出现次数，并按树状数组的更新方向汇总。每个结点最后得到会向它插入的直线总数。按这些总数在一块连续数组里为各队列分配空间。查询时前移队首，插入和删除直线时调整队尾，整个过程便无需为各队列反复扩容。

# 复杂度分析

设 $H=1+\max_i h_i$。每条直线插入 $O(\log(H+1))$ 个树状数组结点，在每个结点最多被跳过或弹出一次。时间复杂度为 $O(n\log(H+1)+H)$，空间复杂度为 $O(n\log(H+1)+H)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;

i64 sq(i64 x) {
    return x * x;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> h(n + 1);
    int H = 0;
    for (int i = 1; i <= n; ++i) {
        cin >> h[i];
        ++h[i];
        H = max(H, h[i]);
    }

    vector<int> cnt(H + 1), head(H + 1), tail(H + 1);
    for (int i = 1; i <= n; ++i) {
        ++cnt[h[i]];
    }
    // 将每种身高的出现次数沿树状数组向上汇总，给各队列连续分配空间。
    int capacity = 0;
    for (int p = 1; p <= H; ++p) {
        int up = p + (p & -p);
        if (up <= H) {
            cnt[up] += cnt[p];
        }
        head[p] = tail[p] = capacity;
        capacity += cnt[p];
    }
    vector<int> line(capacity);
    vector<i64> f(n + 1), intercept(n + 1);
    i64 ans = sq(n);

    for (int i = 1; i <= n; ++i) {
        int x = i - 1;
        auto cost = [&](int j) { return f[j] + sq(x - j); };
        f[i] = sq(x);
        for (int p = h[i]; p > 0; p -= p & -p) {
            int a = head[p], b = tail[p];
            if (a == b) {
                continue;
            }
            i64 best = cost(line[a]);
            while (a + 1 < b) {
                i64 next = cost(line[a + 1]);
                if (next > best) {
                    break;
                }
                best = next;
                ++a;
            }
            head[p] = a;
            f[i] = min(f[i], best);
        }
        ans = min(ans, f[i] + sq(n - i));

        intercept[i] = f[i] + sq(i);
        for (int p = h[i]; p <= H; p += p & -p) {
            int end = tail[p];
            while (end > head[p] + 1) {
                int a = line[end - 2], b = line[end - 1];
                // 比较 (a,b) 与 (b,i) 的交点，斜率差中的公因子 2 可以约掉。
                if ((intercept[b] - intercept[a]) * (i - b) <
                    (intercept[i] - intercept[b]) * (b - a)) {
                    break;
                }
                --end;
            }
            line[end] = i;
            tail[p] = end + 1;
        }
    }
    cout << ans << '\n';
    return 0;
}
```
