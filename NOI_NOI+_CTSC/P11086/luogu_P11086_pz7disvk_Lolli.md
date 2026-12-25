显然有一个 $\mathcal O(nm)$ 的暴力 dp，设 $f_{i,j,0/1}$ 表示到点 $(i,j)$，先手/后手操作的结果，那么 $f_{i,j,0}=\min(f_{i+1,j,1},f_{i,j+1,1}),f_{i,j,1}=\max(f_{i+1,j,0},f_{i,j+1,0})$，若 $(i,j)$ 有洞，$f_{i,j,0}=f_{i,j,1}=a_{i,j}$。

发现状态数很多，但转移是 $\mathcal O(1)$ 的，考虑优化状态数。

首先一个点由谁操作是确定的，所以状态的最后一维可以去掉。假设当前是先手操作，转移可以转化为 $f_{i,j}=\min(\max(f_{i+2,j},f_{i+1,j+1}),\max(f_{i,j+2},f_{i+1,j+1}))$，这等价于 $f_{i,j}=\max(f_{i+1,j+1},\min(f_{i+2,j},f_{i,j+2}))$。发现一个洞 $(i,j)$ 只会直接影响到 $(i-2,j),(i,j-2)$，其余的点由它右下角转移过来，那么将会被影响到的点特殊转移，剩下的点按对角线转移即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef pair<int, int> PII;
#define x first
#define y second
const int mod = 998244353;
int n, m, k, ans;
map<int, int> f, pos;
map<PII, int> v;
vector<PII> p;
inline void Add(int &x, int y) {
    (x += y) >= mod && (x -= mod);
    (x < 0) && (x += mod);
}
inline int F(int x, int y) {
    return !f.count(x - y) ? 0 : f[x - y];
}
inline void DP(bool fl) {
    f.clear(), pos.clear();
    for(auto [x, y] : p) {
        if((x + y & 1) == fl && f.count(x - y)) {
            Add(ans, f[x - y] * (pos[x - y] - x) % mod);
        }
        if(v.count({x, y})) f[x - y] = v[{x, y}];
        else f[x - y] = fl == (x + y & 1) ? min(F(x + 1, y), F(x, y + 1)) : max(F(x + 1, y), F(x, y + 1));
        pos[x - y] = x;
    }
    for(auto [x, y] : f) {
        if(fl == (pos[x] * 2 - x & 1)) {
            Add(ans, min(pos[x], pos[x] - x) * y % mod);
        }
    }
}
signed main() {
    cin.tie(0) -> sync_with_stdio(0);
    cin >> n >> m >> k;
    for(int i = 1, x, y, w; i <= k; i++) {
        cin >> x >> y >> w;
        p.push_back({x, y});
        v[{x, y}] = w;
        for(int dx = 0; dx <= 2; dx++) {
            for(int dy = 0; dx + dy <= 2; dy++) {
                if(x > dx && y > dy) p.push_back({x - dx, y - dy});
            }
        }
    }
    sort(p.begin(), p.end(), greater<>());
    p.erase(unique(p.begin(), p.end()), p.end());
    DP(0), DP(1);
    cout << ans;
    return 0;
}
```
