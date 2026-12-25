[双倍经验](https://www.luogu.com.cn/problem/P11113)。
### 思路
模拟赛题。首先发现操作序列其实是有很多无用操作的。例如 PP，PL，PGP 等。具体来说，我们考虑连续的三个操作 $xyz$，如果这三个中有相同的一定可以删除考后的那个。如果有连续的相反的操作则保留后操作的那个。我们考虑用栈来维护这个序列，使其变成一个没有无用操作的序列。这么做有个好处，这个串中的许多结构都被删除了，那么剩下的这个串的结构会比较简单。考虑剩下的串的结构长什么样，应该是很多的 PGLD，LGPD 中的一个在中间循环然后两边可能有一些循环节中的一部分。

手玩或打表观察全为 A 的特殊性质容易发现，当我们操作完最初的两个操作后，接下来的矩阵以四次操作为一个循环。考虑对于普遍情况来说，我们将有字母的位置视为 1，否则为 0，那么这也是四次一循环。考虑里面的字母的位置会发生改变，但不难发现他们的改变是在一个置换环上的，具体不会证，但可以视作一个 trick。因此只需要将所有的置换环弄出来就可以 $O(1)$ 得到在几个循环节之后每个字母的位置。最后再把剩下的边角料操作操作一下即可。复杂度 $O(nm+|s|)$。
### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int x, y;
};

// st 只需开到总操作长度
const int Q = 1e6 + 5;
char st[Q];

int n, m, tot, Cl;
vector<vector<char>> a, c;
vector<vector<Node>> b;
vector<vector<int>> cl, id;
vector<vector<char>> vis;   // 用 char 代替 bool，vector<bool> 有坑
vector<vector<Node>> v;

char o(char s) {
    if (s == 'L') return 'R';
    if (s == 'R') return 'L';
    if (s == 'U') return 'D';
    return 'U';
}

void dfs(int x, int y) {
    vis[x][y] = 1;
    cl[x][y] = Cl;
    v[Cl].push_back({x, y});
    id[x][y] = v[Cl].size();
    if (b[x][y].x && !vis[b[x][y].x][b[x][y].y]) {
        dfs(b[x][y].x, b[x][y].y);
    }
}

void out() {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            cout << a[i][j];
        }
        cout << '\n';
    }
}

void work(char ch) {
    int w;
    if (ch == 'L') {
        for (int i = 1; i <= n; i++) {
            w = 0;
            for (int j = 1; j <= m; j++) {
                if (a[i][j] != '.') {
                    a[i][++w] = a[i][j];
                    if (j != w) a[i][j] = '.';
                }
            }
        }
    } else if (ch == 'R') {
        for (int i = 1; i <= n; i++) {
            w = 0;
            for (int j = m; j >= 1; j--) {
                if (a[i][j] != '.') {
                    w++;
                    a[i][m - w + 1] = a[i][j];
                    if (j != m - w + 1) a[i][j] = '.';
                }
            }
        }
    } else if (ch == 'U') {
        for (int i = 1; i <= m; i++) {
            w = 0;
            for (int j = 1; j <= n; j++) {
                if (a[j][i] != '.') {
                    a[++w][i] = a[j][i];
                    if (j != w) a[j][i] = '.';
                }
            }
        }
    } else { // 'D'
        for (int i = 1; i <= m; i++) {
            w = 0;
            for (int j = n; j >= 1; j--) {
                if (a[j][i] != '.') {
                    w++;
                    a[n - w + 1][i] = a[j][i];
                    if (n - w + 1 != j) a[j][i] = '.';
                }
            }
        }
    }
}

void work2(char ch) {   // 同 work，用于最后扫尾
    work(ch);
}

void work1(char ch) {   // 操作 b 矩阵
    int w;
    if (ch == 'L') {
        for (int i = 1; i <= n; i++) {
            w = 0;
            for (int j = 1; j <= m; j++) {
                if (b[i][j].x) {
                    b[i][++w] = b[i][j];
                    if (j != w) b[i][j] = {0, 0};
                }
            }
        }
    } else if (ch == 'R') {
        for (int i = 1; i <= n; i++) {
            w = 0;
            for (int j = m; j >= 1; j--) {
                if (b[i][j].x) {
                    w++;
                    b[i][m - w + 1] = b[i][j];
                    if (j != m - w + 1) b[i][j] = {0, 0};
                }
            }
        }
    } else if (ch == 'U') {
        for (int i = 1; i <= m; i++) {
            w = 0;
            for (int j = 1; j <= n; j++) {
                if (b[j][i].x) {
                    b[++w][i] = b[j][i];
                    if (j != w) b[j][i] = {0, 0};
                }
            }
        }
    } else { // 'D'
        for (int i = 1; i <= m; i++) {
            w = 0;
            for (int j = n; j >= 1; j--) {
                if (b[j][i].x) {
                    w++;
                    b[n - w + 1][i] = b[j][i];
                    if (j != n - w + 1) b[j][i] = {0, 0};
                }
            }
        }
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    int t = 1;
    while (t--) {
        cin >> n >> m;

        // 动态分配大小
        a.assign(n + 1, vector<char>(m + 1, '.'));
        c.assign(n + 1, vector<char>(m + 1, '.'));
        b.assign(n + 1, vector<Node>(m + 1, {0, 0}));
        vis.assign(n + 1, vector<char>(m + 1, 0));
        cl.assign(n + 1, vector<int>(m + 1, 0));
        id.assign(n + 1, vector<int>(m + 1, 0));

        // 读入初始盘面
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                cin >> a[i][j];
            }
        }
        int x;
        cin >> x;
        string s;
        cin >> s;
        for(int i = 0; i < s.size(); i ++) {
            if(s[i] == 'G') {
                s[i] = 'U';
            }
            else if(s[i] == 'P') {
                s[i] = 'R';
            }
        }
        int q = s.size();

        // 原逻辑：提取 st 序列
        tot = 0;
        int tmp = 0;
        for (int i = 0; i + 1 < q; i++) {
            if ((s[i] == 'L' || s[i] == 'R') && (s[i + 1] == 'U' || s[i + 1] == 'D')) {
                st[++tot] = s[i];
                st[++tot] = s[i + 1];
                tmp = i + 2;
                break;
            } else if ((s[i] == 'U' || s[i] == 'D') && (s[i + 1] == 'L' || s[i + 1] == 'R')) {
                st[++tot] = s[i];
                st[++tot] = s[i + 1];
                tmp = i + 2;
                break;
            }
        }
        if (!tot) {
            work(s.back());
            out();
            continue;
        }
        for (int i = tmp; i < q; i++) {
            if (o(st[tot]) == s[i]) {
                tot--;
            }
            if (tot >= 1 && (s[i] == st[tot - 1] || s[i] == st[tot])) {
                continue;
            }
            st[++tot] = s[i];
        }

        if (tot <= 6) {
            for (int i = 1; i <= tot; i++) work(st[i]);
            out();
            continue;
        }

        work(st[1]);
        work(st[2]);

        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= m; j++)
                if (a[i][j] != '.') b[i][j] = {i, j};

        for (int i = 3; i <= 6; i++) work1(st[i]);

        // v 的大小是 n*m+5
        v.assign(n * m + 5, vector<Node>());
        Cl = 0;
        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= m; j++)
                vis[i][j] = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (b[i][j].x && !vis[i][j]) {
                    Cl++;
                    dfs(i, j);
                }
            }
        }

        int len = (tot - 2) / 4;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (a[i][j] != '.') {
                    int sz = (int)v[cl[i][j]].size();
                    Node nxt = v[cl[i][j]][((id[i][j] - 1 + len) % sz + sz) % sz];  // 防负下标
                    c[i][j] = a[nxt.x][nxt.y];
                }
            }
        }
        a.swap(c);

        for (int i = 2 + len * 4 + 1; i <= tot; i++) {
            work2(st[i]);
        }
        out();
    }
    return 0;
}
```
