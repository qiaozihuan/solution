记 $E$ 为被传送一次后的走到终点的期望，对白格子标号，$a_i$ 表示这个白格子走到终点的期望步数，则有：
$$E = \frac{\sum\limits_{i = 1}^{|a|} a_i}{|a|}$$
那么对于 $a_i$，他可以直接不经过白格子走到终点，也可以再走到一个白格子传送出去，那么对于不经过白格子的步数，记为 $T_i$，在走到一个白格子的代价为 $t_i \in \{1, 2\}$，那么就有：
$$a_i = \min{(E + t_i, T_i)}$$
带入有：
$$E = \frac{\sum\limits_{i=1}^{|a|}\min{(E, T_i - t_i) } + t_i}{|a|}$$
尝试枚举一个 $j$，那我们就可以得到一个 $E$ 的确切值，当然这个 $E$ 可能不在 ${[T_j - t_j, T_{j + 1} - t_{j + 1}]}$ 这个合法范围内，那么我们就需要找到一个合法的 $j$，满足 $E\in{[T_j - t_j, T_{j + 1} - t_{j + 1}]}$。

求解答案的时候考虑可以从起点不经过白格子走到终点，另外一个就是走到最近的白格子然后花费 $E$ 走到终点，取最小值即可。

```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <climits>
#include <cstdio>
#include <cmath>
#include <queue>
#define ll long long
#define P pair <int, int>
#define fi first
#define se second
#define endl '\n'

using namespace std;
const int N = 1e3 + 9;
int n, m, a[N][N], dis[N][N];
int id[N][N], cnt, f[N][N];
int gx[9] = {0, 0, -1, 1};
int gy[9] = {1, -1, 0, 0};
P t[N * N];

queue <P> que;

inline int cmp(P x, P y) {
    return (x.fi - x.se) < (y.fi - y.se);
}
inline void bfs() {
    que.push({n, m});
    for (int i = 1; i <= n; i ++)
        for (int j = 1; j <= m; j ++)
            dis[i][j] = n * m + 1, f[i][j] = 0;
    dis[n][m] = 0;
    while (que.size()) {
        P now = que.front();
        que.pop();
        if (f[now.fi][now.se]) continue;
        f[now.fi][now.se] = 1;
        for (int i = 0; i < 4; i ++) {
            int nx = now.fi + gx[i], ny = now.se + gy[i];
            if (nx < 1 || ny < 1 || nx > n || ny > m) continue;
            if (dis[nx][ny] > dis[now.fi][now.se] + 1) {
                dis[nx][ny] = dis[now.fi][now.se] + 1;
                if (a[nx][ny]) continue;
                que.push({nx, ny});
            }
        }
    }
}
inline void solve() {
    cin >> n >> m;
    for (int i = 1; i <= n; i ++)
        for (int j = 1; j <= m; j ++) {
            char s;
            cin >> s;
            if (s == 'C') a[i][j] = 0;
            else a[i][j] = 1;
        }
    bfs();
    cnt = 0;
    
    for (int i = 1; i <= n; i ++)
        for (int j = 1; j <= m; j ++) {
            if (!a[i][j]) continue;
            int fl = 2;
            for (int k = 0; k < 4; k ++) {
                if (i + gx[k] < 1 || i + gx[k] > n) continue;
                if (j + gy[k] < 1 || j + gy[k] > m) continue;
                if (a[i + gx[k]][j + gy[k]]) fl = 1;
            }
            t[++ cnt] = {dis[i][j], fl};
        }
    sort (t + 1, t + cnt + 1, cmp);
    t[cnt + 1] = {n * m + 1, 0};
    // for (int i = 1; i <= cnt; i ++)
    //     cerr << t[i].fi << ' ' << t[i].se << endl;

    ll Em, Ez, sum1 = 0, sum2 = 0;
    for (int i = 1; i <= cnt; i ++) sum2 += t[i].se;
    for (int i = 1; i <= cnt; i ++) {
        sum1 += t[i].fi;
        sum2 -= t[i].se;
        Ez = sum1 + sum2;
        if (Ez >= (t[i].fi - t[i].se) * i && Ez <= (t[i + 1].fi - t[i + 1].se) * i) {
            Em = i;
            break;
        }
    }
    // cerr << Ez << ' ' << Em << endl;

    int tmp = n * m;
    for (int i = 1; i <= n; i ++)
        for (int j = 1; j <= m; j ++)
            if (a[i][j])
                tmp = min(tmp, i + j - 2);
    double x = 1.0 * Ez / (1.0 * Em) + tmp;
    if (x < dis[1][1]) {
        Ez += tmp * Em;
        int tp = __gcd(Em, Ez);
        Em /= tp; Ez /= tp;
        cout << Ez << "/" << Em << endl;
    }else {
        cout << dis[1][1] << "/1\n";
    }
}

int main() {

    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    int T;
    cin >> T;
    while (T --) {
        solve();
    }

    return 0;
}
```
