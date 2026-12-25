先把所有点按 $x$ 排序，$y=9999,0,-9999$ 的点序列为 $a,b,c$，令 $L=10000$。

dp：设 $f_{i,j,k}$ 表示还需要覆盖 $a$ 的前 $i$ 个，$b$ 的前 $j$ 个，$c$ 的前 $k$ 个，已经使用的正方形个数的最小值。接下来放的要么以 $(a_{i},9999)$ 为右上角，要么以 $(c_k,-9999)$ 为右下角，容易 $O(\log n)$ 转移。

很多状态是不优的。贪心地，当最大的是 $a_i$ 时就一定选前一种，最大的是 $c_k$ 时一定选第二种，否则两种都有可能。这个我只能证到有两种选择的局面只有 $O(n)$ 种，因为此时一定是 $\le b_j$ 的点全被保留下来（不然覆盖那些少的点的正方形一定能覆盖 $b_j$），总状态数可以分析到 $O(n^2)$，但我不会继续了，写 bfs 或者记忆化可以直接通过此题原数据，但是在 qoj 上被 hack 了，估计理论复杂度不正确。

想点严格正确的做法。称覆盖 $y\le 0$ 的为 A 类正方形，$y\ge 0$ 的为 B 类正方形，称状态 $(a,b,c)$ 表示两者分别覆盖了 $x\le a$ 和 $x\le b$，一共用了 $c$ 个正方形。在 $c$ 固定的情况下，若 $a_1\ge a_2$ 且 $b_1\ge b_2$ 则 $(a_2,b_2)$ 无用，那么保留的形如：$a_1\le a_2\le\cdots \ge a_k,b_1\ge b_2\ge\cdots \ge b_k$。

按 $x$ 从小到大加点。它已被覆盖则不用新加，即要对于每个 $c$ 把不能覆盖这个点的 $(a,b)$ 给扔掉。具体地，若 $y=9999$ 则把 $a<x$ 的状态扔掉，$y=-9999$ 则把 $b<x$ 的状态扔掉，$y=0$ 则把 $\max(a,b)<x$ 的扔掉。

若这个点未被覆盖。如果 $y\ge 0$ 则可以用一个 A 类正方形覆盖，这个正方形一定放在 $[x,x+L]$，而由于当前保留的 $(a,b)$ 能把之前的点都覆盖，所以肯定选最优的几个转移，即加入 $(x+L,\max b)$，为了保持上文的性质，可能会把一些一定不优（$a'\le x+L$）的状态扔掉。$y\le 0$ 同理。

每次只会加入 $O(1)$ 个状态，均摊下来是正确的。用 set 维护。但是由于要维护每个 $c$ 对应的状态所以复杂度还是 $O(n^2\log n)$ 的。~~说这么久还不如上面的记搜~~。

然而！只需要维护 $C=\min c$ 与 $C+1$ 的即可！因为设当前考虑到前 $i$ 个点，所有状态都把这些点覆盖了，并且最大覆盖到 $x_i+L$（否则这个正方形覆盖不到任何 $\le i$ 的点，不会被加进去），所以 $(a,b,>C+1)$ 不如直接用 $C$ 加一个 $[a-L,a]$ 的 A 类和 $[b-L,b]$ 的 B 类达到。

若某一次尝试 $C$ 不加正方形转移到 $C$ 无效则 $C\leftarrow C+1$（新的 $C+1$ 由原先的 $C$ 和 $C+1$ 转移得到，新的 $C+2$ 由原先的 $C+1$ 转移得到）。总复杂度 $O(n\log n)$。似乎还有线性做法？！

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define fi first 
#define se second
using namespace std;
const int L = 1e4;
const int INF = 1e9; 
struct Dp {
    set <pii> s; 
    inline void ins(int x, int y) {
        auto it = s.lower_bound({x, -INF});
        if (it != s.end() && (*it).se >= y) return;
        if (it != s.end() && (*it).fi == x) s.erase(it);
        s.insert({x, y});
        it = s.lower_bound({x, y});
        while (it != s.begin()) {
            auto t = prev(it);
            if ((*t).se > y) break;
            s.erase(t);
        }
    }
    inline void pop(int x, int y) {
        if (y < 0) {
            while (s.size() && (*s.begin()).fi < x) s.erase(s.begin());
        } else if (y > 0) {
            while (s.size() && (*s.rbegin()).se < x) s.erase(*s.rbegin());
        } else {
            auto it = s.lower_bound({x, -INF});
            while (it != s.begin()) {
                auto t = prev(it);
                if ((*t).se >= x) break;
                s.erase(t); 
            }
        }
    }
} f[3];
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int n; cin >> n; vector <pii> p;
    for (int i = 1, x, y; i <= n; i++)
        cin >> x >> y, p.push_back({x, y});
    sort(p.begin(), p.end());
    int ans = 0; f[0].ins(-INF, -INF);
    for (auto _ : p) {
        int x = _.fi, y = _.se; vector <pii> o[2]; 
        for (int i = 0; i < 2; i++) {
            if (f[i].s.empty()) continue;
            if (y <= 0) o[i].push_back({x + L, (*f[i].s.begin()).se});
            if (y >= 0) o[i].push_back({(*f[i].s.rbegin()).fi, x + L});
        }
        f[0].pop(x, y), f[1].pop(x, y);
        if (f[0].s.empty()) {
            ans++; swap(f[0].s, f[1].s);
            for (auto i : o[0]) f[0].ins(i.fi, i.se);
            for (auto i : o[1]) f[1].ins(i.fi, i.se);
        } else {
            for (auto i : o[0]) f[1].ins(i.fi, i.se);
        }
    }
    cout << ans << '\n';
    return 0; 
}
```
