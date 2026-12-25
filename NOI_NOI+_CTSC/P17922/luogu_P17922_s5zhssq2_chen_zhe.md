该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

这是交互题。判题器有 $N=10^7$ 个对象，其中未知数量 $y$ 个带标记，且 $100\le y\le 5\times10^6$。一次询问指定样本大小 $k$，判题器均匀抽取 $k$ 个不同对象，回复其中是否存在标记。各轮抽样相互独立。至多询问 $50$ 次，最后给出一个落在 $[y/2,2y]$ 内的估计值。

# 思路

一次回复能排除或削弱一部分可能的标记数。比如固定样本大小后，标记越多，越难抽到一个完全没有标记的样本。若带标记的对象有 $r$ 个，回复 $0$ 的概率为 $q(r,k)=\binom{N-r}{k}/\binom{N}{k}$。分母是所有可能样本的个数，分子只数从无标记对象中选出的样本。若 $k>N-r$，回复 $0$ 的概率就是零。

保留一批候选 $r$，让每个候选对目前已收到的回复给出一个概率，称为这个候选的似然。询问大小由历史回复决定，所以在给定这段历史后，各候选比较的是同一个 $k$。依照条件概率的乘法公式，每来一个回复，似然就乘上该候选下本轮回复的概率。把乘积换成对数和后，收到 $0$ 就加 $\log q(r,k)$，收到 $1$ 就加 $\log(1-q(r,k))$。前者可将两个组合数展开，用 $\log(m!)$ 作差计算，后者通过 `log1p` 计算。这样第 $50$ 轮之后就能按累积得分比较候选。

下一轮的样本大小也由当前得分最高的候选决定。如果按这个候选推测，某个回复几乎必然出现，这轮就很难从实际回复中获得新信息。我们尽量让预测的两种回复同样可能。用有放回抽样的概率近似选择 $k$，把 $(1-r/N)^k$ 设为约 $1/2$，得到 $k=\lfloor\log(1/2)/\log(1-r/N)\rfloor$。收到回复后，仍按题目中的无放回概率更新似然。

答案允许相差两倍，候选无需逐个整数枚举。取一组相邻比值约为 $1.02$ 的候选，最小为 $199$，最大为 $2500001$。最小候选在真实值为 $100$ 时仍落在允许范围内，最大候选在真实值为 $5000000$ 时也一样。限制候选范围可以让询问集中在有区分价值的样本大小附近。每轮输出 `test k`，刷新后读取回复。用满 $50$ 轮预算后，将得分最高的候选作为 `estimate x` 刷新输出并退出。估计的可靠性来自抽样统计，仍可能有一串罕见的回复把最大似然引到允许区间之外。

# 复杂度分析

设候选数为 $M$，询问次数为 $Q=50$。每轮找最大得分并更新所有候选的似然，时间复杂度为 $O(QM)$，空间复杂度为 $O(M)$。代码生成的候选数为 $485$。

# 参考代码

候选范围与询问策略参考了官方题包中的 `sl.cpp`。 [NCPC 2020 官方题包](https://nordic.icpc.io/ncpc2020/)

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int N = 10000000;
constexpr int Q = 50;

struct Candidate {
    int r;
    double score = 0;
};

// fixed1、fixed2 是本轮关于总人数的两个对数阶乘。
double logZero(int r, int k, double fixed1, double fixed2) {
    int clean = N - r;
    if (k > clean) return -numeric_limits<double>::infinity();
    return lgamma(clean + 1.0) - lgamma(clean - k + 1.0) - fixed1 + fixed2;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    constexpr int low = 2 * 100 - 1;
    constexpr int high = 5000000 / 2 + 1;
    vector<Candidate> cand;
    for (int r = low; ; r = min(high, max(r + 1, int(r * 1.02)))) {
        cand.push_back({r});
        if (r == high) break;
    }

    double logN = lgamma(N + 1.0);
    for (int round = 0; ; ++round) {
        Candidate best = cand.front();
        for (const auto& c : cand) {
            if (c.score >= best.score) best = c;
        }
        if (round == Q) {
            cout << "estimate " << best.r << endl;
            break;
        }

        int k = int(log(0.5) / log(1.0 - double(best.r) / N));
        cout << "test " << k << endl;
        int res;
        if (!(cin >> res)) return 0;

        double logNk = lgamma(N - k + 1.0);
        for (auto& c : cand) {
            double lp = logZero(c.r, k, logN, logNk);
            if (res == 1) lp = log1p(-exp(min(lp, 0.0)));
            c.score += lp;
        }
    }
}
```
