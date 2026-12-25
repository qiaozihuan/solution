### P8163 [JOI 2022 Final] 铁路旅行 2 (Railway Trip 2)

https://www.luogu.com.cn/problem/P8163 

这个题如果同时思考 $A_j < B_j$ 和 $A_j > B_j$ 脑子是会爆炸的，对于这种有操作会莫名其妙夹在在一起的题，应当考虑**化简问题，只考虑其中一种做法，并尝试推广到全局。**也就是非常有启发性的子任务 $5$。

尝试只考虑 $A_j < B_j$ 的问题该如何处理，我们可以使用 multiset 维护出对于每个点，其只乘坐一次列车能够到达最远的点是哪一个 $ri_i$；那么对于每一次询问，初始时 $[l, r] = [s, s]$，坐一次列车相当都对 $r$ 执行如下操作：$r \gets \max_{i\in[l, r]} ri_i$，需要用到  ST 表，如果暴力更新 $r$ 那么复杂度是 $O(qn\log n)$，考虑优化，有一个很显然的想法是使用倍增 $ri(i, j)$ 代表点 $j$ 走了 $2^i$ 步最远能够到达的右端点，按照平时 $ri(i, j) = ri(i-1,ri(i-1,j))$ 转移是不行的，因为 $[j, ri(i - 1, j)]$ 中所有的值都可能影响 $ri(i, j)$ 的取值，所以需要用到 ST 表进行区间查询最大值时间复杂度 $O(n \log^2 n) - O(n \log n)$。

回到原问题，本质上我们是要依次扩展区间 $[l, r]$，对于 $A_j >B_j$ 的情况和刚才的区别在于倍增中区间查询的左端点不是不变的了，令 $le(i, j)$ 代表点 $j$，最少转 $2^j$ 次车能够到达的最远左端点，转移时查询的区间变为 $[le(i - 1, j), ri(i - 1, j)]$，本质上还是对于一个区间进行倍增转移，与子任务 $5$ 的做法没有本质区别。

```cpp
#include <bits/stdc++.h>
#define rep(i, a, b) for(int i = (a), stOwxc = (b); i <= stOwxc; i++)
#define per(i, a, b) for(int i = (a), stOwxc = (b); i >= stOwxc; i--)
using namespace std;
using LL = long long;
using VI = vector<int>;

constexpr int N = 1e5 + 5;

int n, k, m;
vector<pair<int, int>> tpl[N], tpr[N]; 
int le[20][N], ri[20][N], mx[20][20][N], mn[20][20][N];

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n >> k >> m;
    for(int i = 1, u, v; i <= m; i++) {
        cin >> u >> v;
        if(u < v) tpr[u].emplace_back(v, 1), tpr[min(u + k, v)].emplace_back(v, -1);
        else      tpl[u].emplace_back(v, 1), tpl[max(u - k, v)].emplace_back(v, -1);
    }

    {
        multiset<int> s;
        rep(i, 1, n) {
            for(auto p : tpr[i]) {
                if(p.second == 1) s.insert(p.first);
                else s.erase(s.find(p.first));
            }
            if(s.size()) ri[0][i] = *s.rbegin();
            else ri[0][i] = i;
        }
        s.clear();

        per(i, n, 1) {
            for(auto p : tpl[i]) {
                if(p.second == 1) s.insert(p.first);
                else s.erase(s.find(p.first));
            }
            if(!s.empty()) le[0][i] = *s.begin();
            else le[0][i] = i;
        }
    }

    auto qmx = [&](int i, int l, int r) {
        int len = __lg(r - l + 1);
        return max(mx[i][len][l], mx[i][len][r - (1 << len) + 1]);
    };
    auto qmn = [&](int i, int l, int r) {
        int len = __lg(r - l + 1);
        return min(mn[i][len][l], mn[i][len][r - (1 << len) + 1]);
    };

    rep(i, 1, 19) {
        rep(j, 1, n) mx[i - 1][0][j] = ri[i - 1][j], mn[i - 1][0][j] = le[i - 1][j];
        rep(x, 1, 18) for(int y = 1; y + (1 << x) - 1 <= n; y++) {
            mx[i - 1][x][y] = max(mx[i - 1][x - 1][y], mx[i - 1][x - 1][y + (1 << x - 1)]);
            mn[i - 1][x][y] = min(mn[i - 1][x - 1][y], mn[i - 1][x - 1][y + (1 << x - 1)]);
        }
        if(i == 19) continue;
        rep(j, 1, n) {
            ri[i][j] = qmx(i - 1, le[i - 1][j], ri[i - 1][j]);
            le[i][j] = qmn(i - 1, le[i - 1][j], ri[i - 1][j]);
        }
    }

    // 以上是预处理。

    int q; cin >> q;
    for(int s, st; q--; ) {
        cin >> s >> st;
        int ans = 0, l = s, r = s;
        bool tag = 0;
        per(i, 18, 0) {
            int t = __lg(r - l + 1);
            int nl = qmn(i, l, r), nr = qmx(i, l, r);
            if(nl <= st && st <= nr) {
                tag = 1;
                continue;
            }
            l = nl, r = nr;
            ans += (1 << i);
        }
        int nl = qmn(0, l, r), nr = qmx(0, l, r);
        if(nl <= st && st <= nr) ans++;
        else ans = -1;
        cout << ans << '\n';
    }
    
    return 0; 
}
```
