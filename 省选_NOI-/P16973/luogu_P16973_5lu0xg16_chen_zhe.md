> 本文由 AI 生成，但解法与代码的正确性已经过提交评测验证。

# 题意简述

照片原有 $n-1$ 个相邻位置。剪开若干位置后，可以任意调整各个连续片段的顺序，但不能改变片段内部的顺序。

等价地，我们要尽量多地保留原照片中的相邻关系，使保留下来的片段能够重新排列成非降序。若最多能保留 $K$ 个相邻位置，答案就是 $n-1-K$。

# 思路

## 哪些相邻关系可能保留

将所有出现过的不同身高排序并离散化为

$$
v_0<v_1<\cdots<v_{m-1}.
$$

考虑原照片中的一对相邻成员。

- 如果左边比右边高，这个相邻关系一定不能出现在最终照片中。
- 如果两人等高，那么这个相邻关系可以保留。
- 如果两人身高分别为 $v_x,v_y$，且 $y>x+1$，那么最终照片中一定有身高介于二者之间的人，所以二者不能保持相邻。
- 因此，不等高的相邻关系只有形如 $v_x\to v_{x+1}$ 时才可能保留。

在最终排好序的照片中，从 $v_x$ 到 $v_{x+1}$ 的过渡只有一次，因此对于每个 $x$，原照片中所有 $v_x\to v_{x+1}$ 的相邻位置至多保留一个。把这些可选位置称为第 $x$ 个身高分界上的候选连接。

## 等高连续段

把原序列划分成若干极大的等高连续段，设共有 $q$ 段。

如果暂时保留每个连续段内部的所有相邻关系，可以保留

$$
B=\sum(\text{段长}-1)=n-q
$$

个位置。

接下来考虑选择候选连接。每选择一个候选连接，通常可以额外保留一个相邻位置，但相邻两个身高分界上的选择可能发生冲突。

设在 $v_{x-1}\to v_x$ 上选择的候选连接进入了某个 $v_x$ 连续段，在 $v_x\to v_{x+1}$ 上选择的候选连接又从某个 $v_x$ 连续段离开。

- 如果进入和离开的是不同连续段，两部分可以分开摆放，不产生冲突。
- 如果进入和离开的是同一连续段，并且这个连续段包含了所有身高为 $v_x$ 的人，那么整个片段可以直接穿过 $v_x$，不产生冲突。
- 如果进入和离开的是同一连续段，但照片中还有其他身高为 $v_x$ 的人，就必须在该连续段内部再剪一刀，将进入部分和离开部分分开。
  - 若段长至少为 $2$，会少保留一个等高相邻位置。
  - 若段长为 $1$，段内无处可剪，这两个候选连接不能同时选择。

这就是相邻两个身高分界之间唯一需要考虑的影响。

## 动态规划

对于第 $x$ 个身高分界，即 $v_x\to v_{x+1}$：

- $f_x(c)$ 表示考虑完前 $x$ 个分界，且在当前分界选择候选连接 $c$ 时，相对于基础值 $B$ 最多能额外保留多少个位置。
- $s_x$ 表示考虑完前 $x$ 个分界，且当前分界不选择任何候选连接时的最大额外保留数。

设 $p$ 是上一个分界选择的候选连接。根据两个候选连接在身高 $v_x$ 处的连续段关系，定义代价：

- 不冲突时代价为 $0$；
- 需要在等高连续段内补剪一刀时代价为 $1$；
- 无法同时选择时不允许转移。

于是有

$$
\begin{aligned}
f_x(c)
&=1+\max\left(s_{x-1},
\max_p\{f_{x-1}(p)-\operatorname{cost}(p,c)\}\right),\\
s_x
&=\max\left(s_{x-1},\max_p f_{x-1}(p)\right).
\end{aligned}
$$

其中从 $s_{x-1}$ 转移表示上一个身高分界没有选择候选连接，因此不会与当前选择发生冲突。

对于一个当前候选连接，除“上一个候选连接进入了当前候选的左连续段”这一种情况外，其余候选连接的转移代价全部为 $0$。因此只需维护上一层 DP 的最大值、次大值以及每个连续段对应的 DP 值，就能在 $O(1)$ 时间内处理一个候选连接。

最终设最多额外保留 $E$ 个位置，则答案为 $n-1-(B+E)$。

# 复杂度分析

离散化需要排序，时间复杂度为 $O(n\log n)$；动态规划的时间复杂度为 $O(n)$。

总时间复杂度为 $O(n\log n)$，空间复杂度为 $O(n)$。

# 参考代码

```cpp
#include <algorithm>
#include <iostream>
#include <limits>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    vector<int> height(n);
    for (int &x : height) {
        cin >> x;
    }

    vector<int> values = height;
    sort(values.begin(), values.end());
    values.erase(unique(values.begin(), values.end()), values.end());

    int valueCount = static_cast<int>(values.size());

    vector<int> count(valueCount, 0);
    for (int &x : height) {
        x = lower_bound(values.begin(), values.end(), x) - values.begin();
        ++count[x];
    }

    vector<int> runRank;
    vector<int> runLength;

    for (int i = 0; i < n;) {
        int j = i + 1;
        while (j < n && height[j] == height[i]) {
            ++j;
        }

        runRank.push_back(height[i]);
        runLength.push_back(j - i);
        i = j;
    }

    int runCount = static_cast<int>(runRank.size());
    int keptInsideRuns = n - runCount;

    // 用链式前向结构保存每个身高分界上的候选连接。
    vector<int> head(max(0, valueCount - 1), -1);
    vector<int> nextCandidate;
    vector<int> leftRun;

    nextCandidate.reserve(runCount);
    leftRun.reserve(runCount);

    for (int r = 0; r + 1 < runCount; ++r) {
        if (runRank[r + 1] == runRank[r] + 1) {
            int boundary = runRank[r];

            leftRun.push_back(r);
            nextCandidate.push_back(head[boundary]);
            head[boundary] = static_cast<int>(leftRun.size()) - 1;
        }
    }

    const int NEG = numeric_limits<int>::min() / 4;

    // dpEndingAtRun[r]：上一身高分界选择的候选连接
    // 进入连续段 r 时的 DP 值。
    vector<int> dpEndingAtRun(runCount, NEG);

    int skippedPrevious = 0;

    int previousBest = NEG;
    int previousSecond = NEG;
    int previousBestRun = -1;

    for (int boundary = 0;
         boundary + 1 < valueCount;
         ++boundary) {

        int skippedCurrent =
            max(skippedPrevious, previousBest);

        int currentBest = NEG;
        int currentSecond = NEG;
        int currentBestRun = -1;

        for (int id = head[boundary];
             id != -1;
             id = nextCandidate[id]) {

            int r = leftRun[id];

            // 上一个身高分界未选择候选连接。
            int bestBefore = skippedPrevious;

            // 上一个候选连接进入了其他连续段。
            int bestDifferent =
                (previousBestRun == r
                     ? previousSecond
                     : previousBest);

            bestBefore = max(bestBefore, bestDifferent);

            // 上一个候选连接也进入了连续段 r。
            int sameRun = dpEndingAtRun[r];

            if (sameRun != NEG) {
                if (runLength[r] == count[boundary]) {
                    // 该连续段包含此身高的所有成员。
                    bestBefore = max(bestBefore, sameRun);
                } else if (runLength[r] >= 2) {
                    // 需要在连续段内部补剪一刀。
                    bestBefore = max(bestBefore, sameRun - 1);
                }
                // 段长为 1 且还有其他同身高成员时，
                // 两个候选连接不能同时选择。
            }

            int current = bestBefore + 1;
            int endingRun = r + 1;

            dpEndingAtRun[endingRun] = current;

            if (current > currentBest) {
                currentSecond = currentBest;
                currentBest = current;
                currentBestRun = endingRun;
            } else if (current > currentSecond) {
                currentSecond = current;
            }
        }

        skippedPrevious = skippedCurrent;

        previousBest = currentBest;
        previousSecond = currentSecond;
        previousBestRun = currentBestRun;
    }

    int extraKept = max(skippedPrevious, previousBest);
    int kept = keptInsideRuns + extraKept;

    cout << n - 1 - kept << '\n';
    return 0;
}
```
