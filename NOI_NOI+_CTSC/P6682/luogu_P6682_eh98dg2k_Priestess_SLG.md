比较有意思的题。二分是容易想到的，问题在于对当前二分的 $p$ 当前点不一定能移动到距离为 $p$ 的点。考虑到如果二分的 $p$ 距离的点可以找到，则 $p$ 减小的时候一定也能找到这个距离的点，问题只在于 $p$ 增大的情况。因此直接处理出如果二分的 $p$ 一直增大得到的序列然后倒序处理找出可以满足任何 $p$ 移动距离的初始点然后再二分即可。移动过程容易贪心的发现一定是在数轴上来回左右横跳的因此可以直接线性找初始点。

说的可能不太清楚，可以看代码理解。

```cpp line-numbers
namespace lowspeed_song {

mt19937_64 mt(time(0));

inline void init() {
}

int n;

inline int qry(int x) {
    assert(x >= 1 && x <= n);
    cout << "? " << x << endl;
    int repo; cin >> repo; return repo;
}

inline void sol([[maybe_unused]]int __testcase_id, [[maybe_unused]]int __testcase_sum) {
    vector<int> cand;
    cin >> n;
    int l = 1, r = n - 1;
    while (l <= r) {
        int mid = l + r >> 1;
        cand.emplace_back(mid), l = mid + 1;
    } int o = 1, st = 1;
    for (int &i : cand | views::reverse) st += o * i, o = -o;
    qry(st), l = 1, r = n - 1; int best = n;
    while (l <= r) {
        int mid = l + r >> 1;
        st += o * mid, o = -o;
        qry(st) ? (best = mid, r = mid - 1) : (l = mid + 1);
    } cout << "= " << best << endl;
}

} // namespace lowspeed_song
```
