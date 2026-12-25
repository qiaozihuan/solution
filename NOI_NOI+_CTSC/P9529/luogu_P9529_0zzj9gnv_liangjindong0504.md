有点吃暴力方式。

观察数据范围，询问次数应该是 $nm \log m$ 这样，如果没有什么奇奇怪怪的做法。

最初是考虑暴力找出 $m$ 个串，每根串都是遍历剩下的团子，如果目前在拼第 $i$ 个串，只需要看当前团子去掉之后，剩下的能否拼成 $m - i$ 个串即可。这样是 $nm^2$ 次询问，而且难以发现如何优化。~~换一个角度来说，可以获得足足 $7$ 分。~~

考虑换一种暴力方式，不妨维护 $m$ 个串，枚举团子查看能够拼到哪个串上，这样就可以套上二分了。我们只需要一次询问判断一个团子能否串到一些已经部分确定的串上就行了。这里我们可以沿用最初暴力方式，全集除去这些部分确定的串上的团子以及当前团子之后进行询问，设串集合大小为 $x$，则只需要结果大于等于 $m - x$ 就是在这个集合内。

为什么这个东西是对的？我们会发现，每个团子都会被串到能串到的编号最小的串上，也就是有团子的串剩下的团子颜色不能够拼出一个新的串。

::::success[$\text{100 pts}$ 代码]
```cpp
#include <bits/stdc++.h>
#include <vector>

void Solve(int N, int M);

int Query(const std::vector<int> &x);
void Answer(const std::vector<int> &a);

const int N = 30;
const int M = 1e4 + 10;

namespace {

int variable_example = 1;

}    // namespace

bool flag[M];

std::vector <int> tmp;
std::vector <int> ans[N];

bool check (int id, int l, int r, int p, int M) {
    tmp.clear();
    for (int i = 1; i <= p; ++i) {
        flag[i] = 1;
    }
    flag[id] = 0;
    for (int i = l; i <= r; ++i) {
        for (auto x : ans[i]) {
            flag[x] = 0;
        }
    }
    tmp.clear();
    for (int i = 1; i <= p; ++i) {
        if (flag[i]) {
            tmp.push_back(i);
        }
    }
    return Query(tmp) >= M - (r - l + 1);
}

void Solve (int N, int M) {
    for (int i = 1; i <= N * M; ++i) {
        int l = 1, r = M, mid = 0, pos = -1;
        while (l <= r) {
            mid = l + r >> 1;
            if (check(i, l, mid, N * M, M)) {
                pos = mid;
                r = mid - 1;
            } else {
                l = mid + 1;
            }
        }
        ans[pos].push_back(i);
    }
    for (int i = 1; i <= M; ++i) {
        Answer(ans[i]);
    }
}
```
::::
