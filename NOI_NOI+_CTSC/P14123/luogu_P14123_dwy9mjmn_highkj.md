# 前言
不太会证明这个结论，但是感觉这个结论还是比较自然。
# 思路
首先我们肯定考虑去二分答案，于是我们发现倒在了如何 check 一个答案，然后我们大致能够想出一个结论就是我们假设对于 $x$ 能分的最大段数为 $mx$ 最小为 $mn$ 那么是不是使得 $mx\leq k\leq mn$ 就能分成 $k$ 段呢，其实这个结论是正确的，那么我们就可以设 $f_i,g_i$ 分别表示 $1\sim i$ 能分的最大段数和最小段数，那么转移就是使得 $s_j-s_{i-1}\geq x$ 的点 $i-1$ 可以转移到 $j$ 用树状数组优化即可，然后我们求出了 $x$ 考虑如何使得字典序最大，我们发现既然要字典序最大就是使得每一段的长度尽量大，于是我们假设当前分完了 $1\sim i$ 要求出当前段的右端点因为长度尽量大所以此右端点一定越往右越优，所以我们只需要维护出一个后缀能分的最大段以及最小段，每次只需要跳到最大的 $j$ 使得 $mx_j\leq k-now\leq mn_j$ 其中的 $now$ 为当前分了的段数，这个不难用线段树做到，然后还有一个结论就是能满足这个条件的点 $j$ 一定是一个区间所以每次扫到 $i$ 直接把所有满足条件的 $j$ 加入即可类似于一个滑动窗口。

# 代码
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
const int MAXN = 300005;
const int INF = 1e9;
const long long INF_LL = 1e18;
long long S[MAXN];
long long vals[MAXN];
int rank_S[MAXN];
int fmax_tree[MAXN];
int fmin_tree[MAXN];
long long seg_tree[4 * MAXN];
vector<int> add_events[MAXN];
vector<int> rem_events[MAXN];
void update_max(int i, int val, int M) {
    for (; i <= M; i += i & -i) {
        if (val > fmax_tree[i]) fmax_tree[i] = val;
    }
}
int query_max(int i) {
    int res = -INF;
    for (; i > 0; i -= i & -i) {
        if (fmax_tree[i] > res) res = fmax_tree[i];
    }
    return res;
}
void update_min(int i, int val, int M) {
    for (; i <= M; i += i & -i) {
        if (val < fmin_tree[i]) fmin_tree[i] = val;
    }
}
int query_min(int i) {
    int res = INF;
    for (; i > 0; i -= i & -i) {
        if (fmin_tree[i] < res) res = fmin_tree[i];
    }
    return res;
}
bool check(long long X, int n, int k, int M) {
    for (int i = 0; i <= M; i++) {
        fmax_tree[i] = -INF;
        fmin_tree[i] = INF;
    }
    int pos0 = rank_S[0];
    update_max(M - pos0, 0, M);
    update_min(M - pos0, 0, M);
    int dp_min_n = INF, dp_max_n = -INF;
    for (int i = 1; i <= n; i++) {
        long long target = S[i] - X;
        int p = lower_bound(vals, vals + M, target) - vals;
        int dp_max = -INF;
        int dp_min = INF;
        if (p < M) {
            dp_max = query_max(M - p);
            dp_min = query_min(M - p);
        }
        if (dp_max != -INF) dp_max++;
        if (dp_min != INF) dp_min++;
        if (i == n) {
            dp_min_n = dp_min;
            dp_max_n = dp_max;
        } else {
            if (dp_max != -INF) {
                int curr_p = rank_S[i];
                update_max(M - curr_p, dp_max, M);
                update_min(M - curr_p, dp_min, M);
            }
        }
    }
    return k >= dp_min_n && k <= dp_max_n;
}
void build_seg(int node, int L, int R) {
    seg_tree[node] = INF_LL;
    if (L == R) return;
    int mid = L + (R - L) / 2;
    build_seg(2 * node, L, mid);
    build_seg(2 * node + 1, mid + 1, R);
}
void update_seg(int node, int L, int R, int idx, long long val) {
    if (L == R) {
        seg_tree[node] = val;
        return;
    }
    int mid = L + (R - L) / 2;
    if (idx <= mid) update_seg(2 * node, L, mid, idx, val);
    else update_seg(2 * node + 1, mid + 1, R, idx, val);
    seg_tree[node] = min(seg_tree[2 * node], seg_tree[2 * node + 1]);
}
int find_last(int node, int L, int R, int qL, int qR, long long target) {
    if (qL > R || qR < L) return -1;
    if (seg_tree[node] > target) return -1;
    if (L == R) return L;
    int mid = L + (R - L) / 2;
    int res = find_last(2 * node + 1, mid + 1, R, qL, qR, target); 
    if (res != -1) return res;
    return find_last(2 * node, L, mid, qL, qR, target);
}
void solve() {
    int n, k;
    cin>>n>>k;
    S[0] = 0;
    for (int i = 1; i <= n; i++) {
        long long a;
        cin >> a;
        S[i] = S[i - 1] + a;
    }
    for (int i = 0; i <= n; i++) vals[i] = S[i];
    sort(vals, vals + n + 1);
    int M = unique(vals, vals + n + 1) - vals;
    for (int i = 0; i <= n; i++) {
        rank_S[i] = lower_bound(vals, vals + M, S[i]) - vals;
    }
    long long L = -300000LL * 1000000000LL - 1;
    long long R = 300000LL * 1000000000LL + 1;
    long long ans_X = R;
    while (L <= R) {
        long long mid = L + (R - L) / 2; 
        if (check(mid, n, k, M)) {
            ans_X = mid;
            R = mid - 1;
        } else {
            L = mid + 1;
        }
    }
    vector<int> rev_min(n + 1, INF);
    vector<int> rev_max(n + 1, -INF);
    rev_min[n] = 0;
    rev_max[n] = 0;
    for (int i = 0; i <= M; i++) {
        fmax_tree[i] = -INF;
        fmin_tree[i] = INF;
    }
    int pos_n = rank_S[n];
    update_max(pos_n + 1, 0, M);
    update_min(pos_n + 1, 0, M);
    for (int i = n - 1; i >= 0; i--) {
        long long target = S[i] + ans_X;
        int p = upper_bound(vals, vals + M, target) - vals;
        if (p > 0) {
            int q = p - 1;
            int max_val = query_max(q + 1);
            int min_val = query_min(q + 1);
            if (max_val != -INF) rev_max[i] = max_val + 1;
            if (min_val != INF) rev_min[i] = min_val + 1;
        }
        if (rev_max[i] != -INF) {
            int curr_p = rank_S[i];
            update_max(curr_p + 1, rev_max[i], M);
            update_min(curr_p + 1, rev_min[i], M);
        }
    }
    for (int i = 0; i <= n + 1; i++) {
        add_events[i].clear();
        rem_events[i].clear();
    }
    for (int j = 1; j <= n; j++) {
        if (rev_max[j] != -INF) {
            add_events[rev_max[j]].push_back(j);
            if (rev_min[j] - 1 >= 0) rem_events[rev_min[j] - 1].push_back(j);
        }
    }
    build_seg(1, 0, n);
    for (int c = n; c >= k - 1; c--) {
        for (int j : add_events[c]) update_seg(1, 0, n, j, S[j]);
        for (int j : rem_events[c]) update_seg(1, 0, n, j, INF_LL);
    }
    int curr = 0;
    vector<int> ans;
    for (int step = 1; step < k; step++) {
        int rem_k = k - step;
        long long target = S[curr] + ans_X;
        int nxt = find_last(1, 0, n, curr + 1, n, target);
        ans.push_back(nxt - curr);
        curr = nxt;
        int next_c = rem_k - 1;
        for (int j : add_events[next_c]) update_seg(1, 0, n, j, S[j]);
        for (int j : rem_events[next_c]) update_seg(1, 0, n, j, INF_LL);
    }
    ans.push_back(n - curr);
    for (int i = 0; i < k; i++) {
        cout << ans[i] << (i + 1 == k ? "" : " ");
    }
    cout << "\n";
}
int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    int t;
    if (cin >> t) {
        while (t--) solve();
    }
    return 0;
}
```
