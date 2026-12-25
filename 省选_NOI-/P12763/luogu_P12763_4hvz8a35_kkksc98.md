# 题目大意

有 $n$ 首诗，每首诗占 $a_i + 1$ 行，其中一行为标题，其次，每页可以印刷 $s$ 行。

我们需要将这 $n$ 首诗排版，其中标题不能在每页的最后一行。如果标题在这一行，我们需要将这一行空掉。

求最小空的行数及其排列方案。

# 题目解法

首先，我们可以发现，如果一首诗有 $x$ 行，另外一首诗有 $x \bmod s$ 行，这两首诗是本质相同的，因为每首诗在最后一页剩下的行数是相等的。

所以我们可以将题目中给的 $a_i$ 变为 $(a_i + 1) \bmod s$，方便后续处理。

这时我们考虑贪心。

我们可以根据鸽巢原理，得到我们当前位置只要还有两种不同的选择，我们就可以避免空行。

所以我们就考虑怎么贪心使得每次不同的选择尽可能的多。

不难发现，我们每次在剩余的可选的数的集合中选可选的数最多的数时一定最优，所以我们就考虑用一个 `priority_queue` 维护每个可选的数的数量。

接下来，我们对每种情况进行分类讨论。

- 当此时可选的数只有一种时，我们只能选这个数，所以如果需要空行，我们直接将答案加 $1$ 即可，注意最后一个数不需要考虑空行。
- 当此时可选的数大于一种时，且加上数量最多的数 **不会** 导致空行，我们直接将数量最多的数加入即可。
- 当此时可选的数大于一种时，且加上数量最多的数 **会** 导致空行，我们将第二大的数加入即可。

至此，这道题差不多就做完了。

# 代码

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
#define lc (p << 1)
#define rc (p << 1 | 1)
#define pii pair<int, int>
#define ull unsigned int
#define push_back emplace_back
#define push emplace
#define sqrt sqrtl
#define double long double
#define rep(i, a, b) for (register int i = (a); i <= (b); ++i)
#define per(i, a, b) for (register int i = (a); i >= (b); --i)
#define rp(i, a, b) for (register int i = (a); i < (b); ++i)
#define pr(i, a, b) for (register int i = (a); i > (b); --i)
#define inl_force __attribute__((always_inline)) inline
#define fir first
#define sec second
using namespace std;
constexpr int N = 1e6 + 5;
int n, s, cur, ans, a[N];
priority_queue<pii> pq;
vector<int> res, mp2[N];
unordered_map<int, int> mp;
signed main() {
    #ifndef ONLINE_JUDGE
        freopen("problem.in", "r", stdin);
        freopen("problem.out", "w", stdout);
    #endif
    ios :: sync_with_stdio (false);
    cin. tie (0), cout. tie (0);
    register clock_t time = clock();
    cin >> n >> s;
    rep(i, 1, n)    cin >> a[i], (++a[i]) %= s, ++mp[a[i]], mp2[a[i]].push_back(i);
    for (auto i : mp)    pq.push(i.sec, i.fir);
    while (pq.size()) {
        register auto tmp = pq.top(); pq.pop();
        if (pq.empty()) {
            if ((cur + tmp.sec) % s == s - 1)    cur = 0, ans += (tmp.fir > 1);
            else    (cur += tmp.sec) %= s;
            if (tmp.fir > 1)    pq.push(tmp.fir - 1, tmp.sec);
            res.push_back(tmp.sec);
        } else {
            if ((cur + tmp.sec) % s != s - 1) {
                (cur += tmp.sec) %= s;
                if (tmp.fir > 1)    pq.push(tmp.fir - 1, tmp.sec);
                res.push_back(tmp.sec);
            } else {
                register auto tmp2 = pq.top(); pq.pop();
                pq.push(tmp); tmp = tmp2;
                (cur += tmp.sec) %= s;
                if (tmp.fir > 1)    pq.push(tmp.fir - 1, tmp.sec);
                res.push_back(tmp.sec);
            }
        }
    }
    cout << ans << '\n';
    for (auto i : res) {
        cout << mp2[i].back() << ' ';
        mp2[i].pop_back();
    }
    #ifndef ONLINE_JUDGE
        cerr << "time: " << clock() - time << "ms";
    #endif
    return 0;
}
```
::::
