该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定带有起降时刻的航班，以及一条原定行程。若其中一班航班被取消，旅客在该班的出发时刻从出发机场重新安排路线。允许同一分钟换乘。求各种取消情形下最早抵达目的地的时间，再求最大的延误分钟数。有一种情形无法抵达就输出 `stranded`。

# 思路

每次取消需要排除的航班不同，但排除只会影响改签后的第一段航班。因为取消发生在该班的出发时刻，搭乘另一班航班后，落地时刻已经严格晚于这个时刻。之后再也赶不上被取消的航班。因此可以给每班航班预先求出一个值 $f_i$，表示搭乘这班以后最早能在何时到达目的地。处理取消时再排除指定的第一段航班即可。

若航班 $i$ 直接飞到目的地，$f_i$ 就是落地时刻。否则，到达中转机场后，可以从这个机场所有来得及乘坐的航班中选择 $f$ 最小的一班。转机依赖的航班起飞时刻不早于当前航班落地时刻，因此把所有时刻按分钟倒序扫描。每个时刻 $t$ 先插入在 $t$ 起飞的航班，它们的 $f$ 已在更晚的落地时刻求出。再处理在 $t$ 落地的航班，此时机场里恰好已经插入所有起飞时刻不早于 $t$ 的航班，所以同一分钟起飞的转机也包含在内。

每个机场保存已插入航班的最小、次小 $f$ 值，以及取到最小值的一班航班的编号。这里按航班取前两名，两个 $f$ 相等的航班可以各占一个位置。在当前分钟起飞的航班都插入后，若取消的正是记录的最优航班，就用次小值，否则仍用最小值。若出发机场就是目的地，旅客此时已经抵达，可以直接结束行程。没有可达的改签路线时输出 `stranded`。其余情况用改签抵达时刻减去原定抵达时刻，与 $0$ 一起取最大值。

实现中把日期和时刻统一换算成分钟编号，将每班航班分别挂到出发桶和落地桶里。机场代码用哈希表编号。每个桶扫描时只遍历其中的航班。

# 复杂度分析

设 $n$ 为航班数，$T$ 为需要扫描的分钟数，$L$ 为输入的字符数。采用哈希表给机场编号，期望时间复杂度为 $O(L+n+T)$。机场代码长度有常数上界，空间复杂度为 $O(n+T)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int INF = numeric_limits<int>::max();

int minutes(const string &s) {
    int p = s.find('d');
    int day = 0;
    for (int i = 0; i < p; ++i) day = 10 * day + s[i] - '0';
    int hh = 10 * (s[p + 1] - '0') + s[p + 2] - '0';
    int mm = 10 * (s[p + 4] - '0') + s[p + 5] - '0';
    return day * 1440 + hh * 60 + mm;
}

struct Flight {
    int from, to, arrive, nextDep, nextArr;
    int finalTime = INF;
    bool planned = false;
};

struct Best {
    int first = INF, second = INF, id = -1;

    // 每班航班只插入一次，相同的抵达时间仍可作为两个候选。
    void add(int time, int i) {
        if (time < first) {
            second = first;
            first = time;
            id = i;
        } else {
            second = min(second, time);
        }
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    unordered_map<string, int> airports;
    airports.reserve(n);
    auto getId = [&](const string &name) {
        return airports.try_emplace(name, airports.size()).first->second;
    };
    vector<Flight> flights(n);
    const int maxTime = 366 * 1440;
    vector<int> dep(maxTime, -1), arr(maxTime, -1);
    int endTime = 0;
    for (int i = 0; i < n; ++i) {
        string from, to, depart, arrive;
        cin >> from >> depart >> to >> arrive;
        int s = minutes(depart), t = minutes(arrive);
        flights[i] = {getId(from), getId(to), t, dep[s], arr[t]};
        dep[s] = arr[t] = i;
        endTime = max(endTime, t);
    }
    int m, last = -1;
    cin >> m;
    for (int j = 0; j < m; ++j) {
        cin >> last;
        flights[--last].planned = true;
    }
    int dest = flights[last].to;
    int base = flights[last].arrive;
    vector<Best> best(airports.size());
    int ans = 0;
    for (int time = endTime; time >= 0; --time) {
        // 允许同一分钟换乘，因此先插入出发航班，再处理抵达事件。
        for (int i = dep[time]; i != -1; i = flights[i].nextDep) {
            const Flight &f = flights[i];
            best[f.from].add(f.finalTime, i);
        }
        for (int i = arr[time]; i != -1; i = flights[i].nextArr) {
            Flight &f = flights[i];
            f.finalTime = f.to == dest ? time : best[f.to].first;
        }
        for (int i = dep[time]; i != -1; i = flights[i].nextDep) {
            const Flight &f = flights[i];
            if (!f.planned || f.from == dest) continue;
            const Best &b = best[f.from];
            int alt = b.id == i ? b.second : b.first;
            if (alt == INF) {
                cout << "stranded\n";
                return 0;
            }
            ans = max(ans, alt - base);
        }
    }
    cout << ans << '\n';
}
```
