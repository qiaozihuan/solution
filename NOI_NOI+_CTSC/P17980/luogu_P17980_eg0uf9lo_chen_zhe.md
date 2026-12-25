该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

两台吊车从线段的左右端点出发，分别按给定顺序完成一组作业。每一时刻，一台车可以移动一格，也可以停下并完成当前位置的一项作业。左车必须一直严格在右车左边。求完成全部作业的最少步数。

# 思路

任务列表第一项就在各自的初始位置，最优调度可以安排两台吊车第 $1$ 步一起完成第一项。具体来说，把每台车在原调度第一次作业之前的动作全部改成在端点等待，再把该次作业提前到第 $1$ 步。端点的车不会妨碍另一台车，原来第一次作业结束后的动作也能照常执行。之后只在完成作业的时刻记状态。设两台车已经分别完成了第 $i,j$ 项，至少有一台车刚完成作业，它的位置可以直接从任务表得出。用 $f_{i,j,p}$ 记录左车刚完成作业、右车在位置 $p$ 的最早时刻，用 $g_{i,j,p}$ 记录右车刚完成作业、左车在 $p$ 的最早时刻。两台车同时完成作业的情况记入 $f$。

转移时，先确定下一次有哪台车作业，以及这一时刻两台车分别在哪里。它们的初末位置都必须遵守严格的左右顺序。只考虑移动时，用两台车移动距离的最大值作总时间，就能让它们在规定时间内一起到达。可以对每台车从起点到终点做线性插值，每一步将插值得到的位置向下取整。由于两车在起终点都相距至少一格，插值位置同样至少相差一格，取整后仍保持严格顺序。每台车每步的位移也至多是一格。若末步两台车都要作业，就在到达后让它们同时停一步。

如果末步只有一台车作业，设两台车的移动距离分别是作业车的 $d_a$ 和另一台的 $d_b$，需要的步数就是 $T=\max(d_a+1,d_b)$。该式首先是下界。若 $d_b<T$，两台车都可在前 $T-1$ 步到达终点，直接让作业车最后停一步。若 $d_b=T$，让另一台车在第 $T$ 步再走最后的一格。以左车作业为例，倒数第二步唯一可能的冲突是右车正好在左车的目标位置，并在最后一步向右移开。但右车已经向右走了 $T-1$ 格，如果它这时还和左车的目标位置相同，初始位置更靠左的左车就得向右走至少 $T$ 格，和 $d_a\le T-1$ 矛盾。交换左右可得相同结论。于是两车在前 $T-1$ 步也能安全到达各自的倒数第二步位置。

朴素转移要枚举另一台车的旧位置 $p$ 和新位置 $q$。若连续两次由同一台车作业，作业车的用时 $K$ 固定，总代价为 $\max(K,|p-q|)$。枚举 $q$ 时，$q-K$ 到 $q+K$ 范围内的旧位置代价都是 $K$，可用单调队列维护这个窗口里的最小旧时间。更靠左的旧位置满足 $|p-q|=q-p$，因此查询旧时间减 $p$ 的前缀最小值，再加上 $q$。更靠右的旧位置同理，查询旧时间加 $p$ 的后缀最小值，再减去 $q$。单次处理所有新位置只需 $O(n)$ 时间。

若换另一台车作业，它将从旧位置 $p$ 移到固定的作业位置 $v$，作业结束需要 $d=|p-v|+1$ 步。先按这个 $d$ 对旧位置分组，用 $A_d$ 记录各组内最小的旧时间。上一台作业的车从固定的 $u$ 移到 $q$，需要 $D=|q-u|$ 步。在 $d\le D$ 的组里，查 $A_d$ 的前缀最小值再加上 $D$。在 $d>D$ 的组里，查 $A_d+d$ 的后缀最小值。二者取小即可。若两台车同时作业，两台车的终点都已经确定，直接枚举旧状态并更新一个新状态。

依次按 $i,j$ 递增处理，每次转移至少完成一项新作业。任何调度都能按作业时刻划成上述这些区间，每个合法转移也能够按所求代价实际执行。最后从两个任务列表均已做完的状态中选最早时刻。

# 复杂度分析

设作业列表长度分别为 $a,b$，轨道长度为 $n$。每组作业编号只需常数次 $O(n)$ 的转移，时间复杂度为 $O(abn)$，保存所有状态的空间复杂度为 $O(abn)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int inf = 1000000000;

struct Transitions {
    int n;
    vector<int> pre, suf, que, byDist;

    explicit Transitions(int n) : n(n), pre(n + 2), suf(n + 2),
                                  que(n + 2), byDist(n + 2) {}

    // 同一台吊车继续作业，另外一台的位置由 p 变成 q。
    void same(const int* from, int* to, int k, int lo, int hi) {
        if (lo > hi) return;
        pre[0] = suf[n + 1] = inf;
        for (int p = 1; p <= n; ++p) pre[p] = min(pre[p - 1], from[p] - p);
        for (int p = n; p >= 1; --p) suf[p] = min(suf[p + 1], from[p] + p);
        int head = 0, tail = 0, next = max(1, lo - k);
        for (int q = lo; q <= hi; ++q) {
            int l = max(1, q - k), r = min(n, q + k);
            while (head < tail && que[head] < l) ++head;
            while (next <= r) {
                while (head < tail && from[que[tail - 1]] >= from[next]) --tail;
                que[tail++] = next++;
            }
            int val = min(k + from[que[head]], q + pre[l - 1]);
            if (suf[r + 1] < inf) val = min(val, suf[r + 1] - q);
            to[q] = min(to[q], val);
        }
    }

    // 换另一台吊车作业，先按它到目标位置的用时合并旧状态。
    void change(const int* from, int* to, int oldPos, int target, int lo, int hi) {
        if (lo > hi) return;
        fill(byDist.begin(), byDist.end(), inf);
        for (int p = 1; p <= n; ++p) {
            int d = abs(p - target) + 1;
            byDist[d] = min(byDist[d], from[p]);
        }
        pre[0] = suf[n + 1] = inf;
        for (int d = 1; d <= n; ++d) pre[d] = min(pre[d - 1], byDist[d]);
        for (int d = n; d >= 1; --d) suf[d] = min(suf[d + 1], byDist[d] + d);
        for (int q = lo; q <= hi; ++q) {
            int d = abs(q - oldPos);
            to[q] = min(to[q], min(d + pre[d], suf[d + 1]));
        }
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, a, b;
    cin >> n >> a >> b;
    vector<int> x(a), y(b);
    for (int& p : x) cin >> p;
    for (int& p : y) cin >> p;

    int stride = n + 1;
    vector<int> f(a * b * stride, inf), g(a * b * stride, inf);
    auto offset = [&](int i, int j) { return (i * b + j) * stride; };
    f[n] = 1;
    Transitions trans(n);
    for (int i = 0; i < a; ++i) {
        for (int j = 0; j < b; ++j) {
            const int* left = f.data() + offset(i, j);
            const int* right = g.data() + offset(i, j);
            if (i + 1 < a) {
                int target = x[i + 1];
                int* nxt = f.data() + offset(i + 1, j);
                trans.same(left, nxt, abs(x[i] - target) + 1, target + 1, n);
                trans.change(right, nxt, y[j], target, target + 1, n);
            }
            if (j + 1 < b) {
                int target = y[j + 1];
                int* nxt = g.data() + offset(i, j + 1);
                trans.same(right, nxt, abs(y[j] - target) + 1, 1, target - 1);
                trans.change(left, nxt, x[i], target, 1, target - 1);
            }
            if (i + 1 < a && j + 1 < b && x[i + 1] < y[j + 1]) {
                int dx = abs(x[i + 1] - x[i]), dy = abs(y[j + 1] - y[j]);
                int best = inf;
                for (int p = 1; p <= n; ++p) {
                    best = min(best, left[p] + max(dx, abs(y[j + 1] - p)) + 1);
                    best = min(best, right[p] + max(dy, abs(x[i + 1] - p)) + 1);
                }
                int& nxt = f[offset(i + 1, j + 1) + y[j + 1]];
                nxt = min(nxt, best);
            }
        }
    }
    int last = offset(a - 1, b - 1);
    cout << min(*min_element(f.begin() + last, f.end()),
                *min_element(g.begin() + last, g.end())) << '\n';
    return 0;
}
```
