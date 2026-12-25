## 思路

**我主要讲一讲怎么找到可以让先手赢的点。**

---

先说一说基本思路：

可以想到将该图黑白染色，让其成为二分图。

然后再在每个白点上连接其可以到达的点。

1. 存在完美匹配，先手必败。

因为不论先手将棋子放在哪里，后手都可以走这个点的所在的最大匹配边，总能在先手移动完以后做出移动，所以先手必败。

![](https://cdn.luogu.com.cn/upload/image_hosting/l1a9i8ce.png)

2. 不存在完美匹配，先手必胜。

先手可以将棋子放在非匹配点，后手必走非匹配边来到匹配点，那么先手就可以一直走匹配边，所以先手必胜。

![](https://cdn.luogu.com.cn/upload/image_hosting/mi6rlpy6.png)

---

实际上非匹配点可以看作非必须点，删掉它也不会影响最大匹配数量。

所以实际上我们现在就要想一想怎样才能找到非必须点。

如果我们发现一个点 $u$ 沿着一条边到达一个匹配点 $v$，且该点的匹配点不是 $u$，那么我们就可以将原来的一条匹配边换成 $u-v$。

![](https://cdn.luogu.com.cn/upload/image_hosting/d7kbh1yf.png)

于是，我们只要从一个点 $u$ 开始 dfs 如果还能回到同侧的一个匹配点，那么那个匹配点就是非必须点。

我们通过这种方法就可以找到所有可以让先手赢的点。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 110, K = N * N;
const int dx[4] = {1, 0, -1, 0};
const int dy[4] = {0, 1, 0, -1};

vector<int> e[K];

int n, m;
char g[N][N];
int a[N][N];
bool vis[K];
int match[K];

int dfs(int u) {
    for (int to : e[u]) {
        if (!vis[to]) {
            vis[to] = true;
            if ((!match[to]) || dfs(match[to])) {
                match[to] = u;
                match[u] = to;
                return 1;
            }
        }
    }
    return 0;
}

int win[K];

void getwin(int u) {
    vis[u] = true;
    for (int to : e[u]) {
        if ((!match[to]) || (match[to] == u) || vis[match[to]]) continue;
        win[match[to]] = true;
        getwin(match[to]);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> (g[i] + 1);

    for (int i = 1; i <= n; i++) iota(a[i] + 1, a[i] + m + 1, (i - 1) * m + 1);
    int c = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (((i + j) & 1) && (g[i][j] != '#')) {
                for (int k = 0; k < 4; k++) {
                    int nx = i + dx[k], ny = j + dy[k];
                    if (nx < 1 || ny < 1 || nx > n || ny > m || g[nx][ny] == '#') continue;
                    e[a[i][j]].push_back(a[nx][ny]);
                    e[a[nx][ny]].push_back(a[i][j]);
                }
            }
            if (g[i][j] != '#') c++;
        }
    }

    int cnt = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (((i + j) & 1) && (g[i][j] != '#')) {
                memset(vis, 0, sizeof(vis));
                cnt += dfs(a[i][j]);
            }
        }
    }
    if (cnt == (c >> 1) && (!(c & 1))) {
        cout << "LOSE\n";
        return 0;
    }
    cout << "WIN\n";
    memset(vis, 0, sizeof(vis));
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if ((!match[a[i][j]]) && (g[i][j] != '#')) {
                win[a[i][j]] = 1;
                getwin(a[i][j]);
            }
        }
    }

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (win[a[i][j]]) {
                cout << i << ' ' << j << '\n';
            }
        }
    }
    return 0;
}
```
