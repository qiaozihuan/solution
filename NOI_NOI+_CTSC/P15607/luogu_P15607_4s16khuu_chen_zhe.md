**这是官方题解的 AI 中文翻译。**

假设我们能找到在每位粉丝最大旅行时间为 $X$ 的情况下服务所有粉丝所需的最少音乐会数量，那么我们就可以对 $X$ 进行二分搜索，以获得在最多只有 $P$ 场音乐会时所需的最小旅行时间。前者（子）问题可以简化为点区间覆盖问题，即给定一组区间，找出最少数量的点，使得每个区间至少包含一个点。每个区间代表粉丝在 $X$ 旅行时间内可以到达的城市范围，每个“选定点”代表在该城市举办的一场音乐会。当且仅当点位于区间上时，该区间才被该点覆盖。接下来，我们将讨论如何解决这个子问题。

为了处理循环问题，只需将粉丝列表（假设已排序）与其自身追加，即 $[1..K] + [1..K] \to [1..2K]$。然后，我们必须对每个范围 $[1, K], [2, K+ 1], [3, K+2], \dots, [K, 2K-1]$ 解决点区间覆盖问题，并找出所需点/音乐会数量最少的那个。点区间覆盖问题的贪心解法运行时间为 $O(K)$；这不够快，无法通过时限，因为我们需要对 $K$ 次（即每个范围）执行此操作，导致复杂度为 $O(K^2)$。

一种加速解法的可能方法是使用稀疏表（sparse table）数据结构。设 $R[i][j]$ 为稀疏表中的一个元素，表示最近的粉丝 $x$（$> i$），使得当所有从 $i$ 到 $x-1$ 的粉丝恰好被 $2^j$ 个点覆盖且 $x-1$ 最大时，该粉丝无法被覆盖。基本情况 $R[i][0]$ 是无法与粉丝 $i$ 一起被覆盖的最近的粉丝 $x$（$> i$）。$R[i][j]$ 可以按如下方式计算：$R[i][j] = R[R[i][j - 1]][j - 1]$。使用此数据结构，子问题可以在 $\Omega(K \log K)$ 时间内得到解答。确切复杂度取决于你如何实现细节，例如如何找到稀疏表的基本情况。

本题解省略了一些细节，但你应该能够弄清楚它们。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

typedef long long ll;

const ll N  = 2e5;
const int M = 18;
ll new_locations[2 * N + 5];

ll time_quarantine[2 * N + 5];

vector<int> spectators;

vector<pair<ll, ll>> intervals;

void construct_interval(int k, int n, ll length) {
    int l          = 0;
    int r          = 0;
    int last_valid = 0;
    for (int i = 0; i < k; i++) {
        while (new_locations[l] + length < new_locations[spectators[i]] || time_quarantine[l % n])
            l++;

        if (last_valid < new_locations[spectators[i]]) last_valid = spectators[i];
        if (r < spectators[i]) r = spectators[i];

        while (r != 2 * n && new_locations[spectators[i]] + length >= new_locations[r]) {
            if (time_quarantine[r % n] == 0) last_valid = r;
            r++;
        }

        ll left_loc  = new_locations[l];
        ll right_loc = new_locations[last_valid];
        intervals.push_back({left_loc, right_loc});
    }

    for (int i = 0; i < k; i++) {
        while (new_locations[l] + length < new_locations[spectators[i] + n] ||
               time_quarantine[l % n])
            l++;

        if (last_valid < new_locations[spectators[i] + n]) last_valid = spectators[i] + n;
        if (r < spectators[i] + n) r = spectators[i] + n;

        while (r != 2 * n && new_locations[spectators[i] + n] + length >= new_locations[r]) {
            if (time_quarantine[r % n] == 0) last_valid = r;
            r++;
        }

        ll left_loc  = new_locations[l];
        ll right_loc = new_locations[last_valid];
        intervals.push_back({left_loc, right_loc});
    }
}

int sparse[M + 1][2 * N + 5];

void build_sparse_table(int k) {
    int ptr = 0;
    for (int i = 0; i < 2 * k; i++) {
        while (ptr != 2 * k && intervals[ptr].first <= intervals[i].second) ptr++;
        sparse[0][i] = ptr;
    }
    sparse[0][2 * k] = 2 * k;

    for (int i = 1; i <= M; i++) {
        for (int j = 0; j <= 2 * k; j++) {
            sparse[i][j] = sparse[i - 1][sparse[i - 1][j]];
        }
    }
}

int traverse(int cur, int tar) {
    int st = cur;
    if (cur >= tar) return 0;
    int total = 0;
    for (int i = M; i >= 0; i--) {
        if (sparse[i][cur] >= tar) continue;
        cur = sparse[i][cur];
        total += (1 << i);
    }
    total++;
    cur = sparse[0][cur];
    if (cur < tar) {
        // this is impossible
        return -1;
    }
    return total;
}

int getMinInterval(int k) {
    int res = 2 * k;
    for (int i = 0; i < k; i++) {
        res = min(res, traverse(i, i + k));
    }
    return res;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n, m, k, p;
    cin >> n >> m >> k >> p;
    for (int i = 0; i < m; i++) {
        int loc;
        cin >> loc;
        loc--;
        cin >> time_quarantine[loc];
    }

    for (int i = 0; i < k; i++) {
        int spectator_location;
        cin >> spectator_location;
        spectator_location--;
        spectators.push_back(spectator_location);
    }
    sort(spectators.begin(), spectators.end());

    ll new_array_length = 0;
    for (int i = 0; i < n; i++) {
        new_array_length++;
        new_array_length += time_quarantine[i];
    }

    ll cur_location = 0;
    for (int i = 0, idx = 0; i < 2 * n; i++, idx++) {
        if (idx >= n) idx -= n;
        new_locations[i] = cur_location;
        cur_location++;
        cur_location += time_quarantine[idx];
    }

    ll low = 0;
    ll hi  = cur_location;
    ll res = 0;
    while (low <= hi) {
        ll mid = (low + hi) / 2;

        intervals.clear();
        construct_interval(k, n, mid);
        build_sparse_table(k);

        if (getMinInterval(k) > p)
            low = mid + 1;
        else {
            hi  = mid - 1;
            res = mid;
        }
    }
    cout << res << endl;
}
```
