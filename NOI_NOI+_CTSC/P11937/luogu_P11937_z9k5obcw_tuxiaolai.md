蒟蒻似乎并不擅长期望。

首先，由于我们走到不同的白格都会随机传送，所以走到哪个白格都是一样的。

我们先只考虑白格的期望值。  
当我们从一个位置出发时，可以有以下两种选择：
1. 只走黑格。
2. 走到最近的白格。

对于第一种情况，我们可以用 BFS 求出每个白格出发只走黑格的最短路径 $d_i$。  
对于第二种情况，我们记该格到最近的白格的距离为 $a_i$，不难发现只有两种可能：
1. 该格四个方向上有其他白格，则最近的白格就是四个方向上的，即 $a_i=1$。
2. 否则最近的白格就是自己，$a_i = 2$。

我们记白格数量为 $k$，所有白格的期望之和为 $\sum E$，$Z=\frac{1}{k}\sum E$，则一个白格的期望值 $E_i = \min(a_i + Z,d_i)=\min(Z,d_i-a_i)+a_i$。我们将白格按 $d_i-a_i$ 从大到小排序，并枚举 $Z \le d_i-a_i$ 的 $i$ 的数量。于是 $\sum E=i \times Z + \sum_{j=1}^i a_j + \sum_{j=i+1}^k d_i$，最后判断一下 $\sum E$ 的值是否符合 $d_{i+1}-a_{i+1} \le Z < d_i-a_i$ 即可。

最后，我们求出最小的符合条件的 $Z$，记离起点最近的白格距离为 $y$，从起点出发只走黑格到终点的最短距离为 $d$，则最后的答案就是 $\min(y+Z,d)$。 

::::success[AC Code]  
```cpp
// ^_~ Accepted  
// All-Kill Automaton   RP++  
// [AC] WA CE RE TLE MLE...  
  
#include <bits/stdc++.h>  
using namespace std;  
using ll = long long;  
  
namespace Solver {  
    const int N = 1e3 + 10;  
    const ll inf = 1e18;  
  
    int n, m;  
    bool p[N][N];  
    ll d[N][N];  
  
    namespace BFS {  
        int way[4][2] = {1, 0, 0, 1, -1, 0, 0, -1};  
  
        struct Node {  
            int x, y;  
        };  
  
        void bfs() {  
            for (int i = 1; i <= n; i++) {  
                for (int j = 1; j <= m; j++) {  
                    d[i][j] = inf;  
                }  
            }  
            queue<Node> q;  
            q.push({n, m});  
            d[n][m] = 0;  
            while (!q.empty()) {  
                Node u = q.front();  
                q.pop();  
                for (auto &i: way) {  
                    int nx = u.x + i[0], ny = u.y + i[1];  
                    if (nx <= 0 || n < nx || ny <= 0 || m < ny || d[nx][ny] != inf) {  
                        continue;  
                    }  
                    d[nx][ny] = d[u.x][u.y] + 1;  
                    if (p[nx][ny]) {  
                        q.push({nx, ny});  
                    }  
                }  
            }  
        }  
    }  
  
    namespace Fen {  
        ll gcd(ll a, ll b) {  
            return a % b ? gcd(b, a % b) : b;  
        }  
  
        struct F {  
            ll p, q;  
  
            F(ll hp, ll hq) {  
                p = hp, q = hq;  
            }  
  
            void push() {  
                ll g = gcd(p, q);  
                p /= g, q /= g;  
            }  
        };  
  
        F operator+(const F &a, const F &b) {  
            F res(a.p * b.q + b.p * a.q, a.q * b.q);  
            res.push();  
            return res;  
        }  
    }  
  
    using Fen::F;  
  
    struct Node {  
        ll a, d;  
  
        bool operator<(const Node &rhs) const {  
            return d - a > rhs.d - rhs.a;  
        }  
    } b[N * N];  
  
    int k;  
    ll sum_a, sum_d;  
  
    void init() {  
        k = 0, sum_a = 0, sum_d = 0;  
    }  
  
    void solve() {  
        init();  
        cin >> n >> m;  
        bool flag = true;  
        for (int i = 1; i <= n; i++) {  
            string s;  
            cin >> s;  
            for (int j = 1; j <= m; j++) {  
                p[i][j] = s[j - 1] == 'C';  
                if (!p[i][j]) {  
                    flag = false;  
                }  
            }  
        }  
        if (flag) {  
            cout << n + m - 2 << "/1\n";  
            return;  
        }  
        BFS::bfs();  
  
        ll y = inf;  
  
        for (int i = 1; i <= n; i++) {  
            for (int j = 1; j <= m; j++) {  
                if (p[i][j]) {  
                    continue;  
                }  
                y = min(y, 1ll * i + j - 2);  
                ++k;  
                b[k].a = 2;  
                b[k].d = d[i][j];  
                sum_d += b[k].d;  
                for (auto w: BFS::way) {  
                    int nx = i + w[0], ny = j + w[1];  
                    if (nx <= 0 || n < nx || ny <= 0 || m < ny) {  
                        continue;  
                    }  
                    if (!p[nx][ny]) {  
                        b[k].a = 1;  
                        break;  
                    }  
                }  
                sum_a += b[k].a;  
            }  
        }  
  
        sort(b + 1, b + k + 1);  
  
        sum_d -= sum_a;  
        F ans(inf, 1);  
        for (int i = 0; i < k; i++) {  
            if (i) {  
                sum_d -= b[i].d - b[i].a;  
            }  
            F z(sum_a + sum_d, k - i);  
            z.push();  
            ll l = b[i + 1].d - b[i + 1].a, r = i ? b[i].d - b[i].a : inf;  
            if ((__int128)l * z.q <= z.p && z.p < (__int128)z.q * r) {  
                ans = z;  
            }  
        }  
        ans = ans + F(y, 1);  
        if (ans.p < (__int128) ans.q * d[1][1]) {  
            cout << ans.p << '/' << ans.q << '\n';  
        } else {  
            cout << d[1][1] << "/1\n";  
        }  
    }  
}  
  
int main() {  
    ios_base::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
    
    int T;  
    cin >> T;  
  
    while (T--) {  
        Solver::solve();  
    }  
  
    return 0;  
}
```
::::
