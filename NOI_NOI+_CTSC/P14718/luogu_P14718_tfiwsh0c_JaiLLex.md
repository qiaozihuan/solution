我们把主对角线上的点看成元素，把 $x=a_{i,j}$ 看成区间 $[i,j]$，于是问题转化成：有 $n*(n+1)/2$ 个带权区间，选出 $n$ 个区间并分配到 $n$ 个格子上，求最大权值和。由 Hall 定理，可知，一个分配 $S$ 是合法的等价于对于任意区间 $[L,R]$ 
$$
| \{x \in S \; | \; L \le l_X \le r_x \le R \} | \le R - L + 1
$$
我们按照权值从大到小加入区间，能加就加，对每一个右端点 $R$ 开一个线段树，用线段树维护
$$R- L+ 1 - | \{x \in S \; | \; L \le l_X \le r_x \le R \} |$$
用来判断是否合法。构造方案时，把所有被选中的区间按左端点排序，扫描轮次，每次从当前可选区间中选择右端点最小的一个，用优先队列完成。


思考为什么贪心是对的？因为前面加入一个区间最多影响后面的一个区间，因为一个区间最多占一个格子。或者从另一个角度，“可匹配的区间子集族”是横截拟阵，按权值从大到小贪心加入独立元素即可得到最大权基。

```cpp
#include <bits/stdc++.h>
// #define int long long
#define rep(i, l, r) for(int i = (l); i <= (r); ++ i)
#define per(i, r, l) for(int i = (r); i >= (l); -- i)
#define endl '\n'
#define pb push_back
#define ull unsigned long long
#define pii pair<int, int>
#define fi first
#define se second
using namespace std;
const int N = 2005;
struct segment {
    #define lson p << 1
    #define rson p << 1 | 1
    int mn[N << 2], pos[N << 2], tag[N << 2];
    void pushdown(int p) {
        if(tag[p] != 0) {
            mn[lson] += tag[p], mn[rson] += tag[p];
            tag[lson] += tag[p], tag[rson] += tag[p];
            tag[p] = 0;
        }
    }
    void build(int p, int l, int r, int R) {
        if(l == r) {
            mn[p] = R - l + 1;
            pos[p] = l;
            return ;
        }
        int mid = l + r >> 1;
        build(lson, l, mid, R); build(rson, mid + 1, r, R);
        mn[p] = min(mn[lson], mn[rson]);
        pos[p] = (mn[lson] <= mn[rson] ? pos[lson] : pos[rson]);
    }
    void upd(int p, int l, int r, int x, int y) {
        if(l > y || r < x) return ;
        if(x <= l && r <= y) {
            mn[p] --;
            tag[p] --;
            return ;
        } 
        int mid = l + r >> 1;
        pushdown(p);
        upd(lson, l, mid, x, y); upd(rson, mid + 1, r, x, y);
        mn[p] = min(mn[lson], mn[rson]);
        pos[p] = (mn[lson] <= mn[rson] ? pos[lson] : pos[rson]);
    }
} ds[N];
int n, suf[N], f[N];
pii a[N * N];
vector<int> vec[N];
void solve(int N, vector<vector<int>> A, long long& answer, vector<int>& solution) {
    n = N;
    rep(i, 0, n - 1) {
        rep(j, 0, i) {
            a[A[i][j]] = {j + 1, i + 1};
        }
    }
    rep(r, 1, n) {
        ds[r].build(1, 1, r, r);
        suf[r] = f[r] = n + 1;
    }
    long long ans = 0, cnt = 0;
    per(i, n * (n + 1) / 2, 1) {
        int l = a[i].fi, r = a[i].se;
        if(suf[r] > l) {
            ++ cnt;
            vec[l].pb(i);
            rep(j, r, n) {
                ds[j].upd(1, 1, j, 1, l);
                f[j] = (ds[j].mn[1] == 0 ? ds[j].pos[1] : n + 1);
            }
            suf[n] = f[n];
            per(j, n - 1, 1) suf[j] = min(suf[j + 1], f[j]);
            ans += i;
            if(cnt == n) break;
        }
    }
    answer = ans;
    priority_queue<pii> q;
    solution.clear();
    rep(l, 1, n) {
        for(auto i : vec[l]) {
            q.push({- a[i].se, i});
        }
        solution.pb(q.top().se);
        q.pop();
        vec[l].clear();
    }
}
/*
signed main() {
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    int n; cin >> n;
    vector<vector<int>> A(n, vector<int>(n));
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j <= i; ++j) {
            cin >> A[i][j];
        }
    }
    long long ans; vector<int> sol;
    solve(n, A, ans, sol);
    cout << ans << endl;
    for (int x : sol) cout << x << ' ';
    return 0;
}
*/
```
