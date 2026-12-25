本题做法如下：

1. 模拟每一个炮台横着和竖着放能打到哪些点，如果会打到某个炮台，则炮台不能放在这个方向。如果炮台横竖都不能放，则无解。
2. 统计每一个空地可能被哪些炮台在哪些方向打到，如果有空地不能被打到，则无解。
3. 建图\
   若有一个空地只被经过了一次，那覆盖它的炮台 $x$ 种类是确定的，即 $\neg x \to x$；
   若有一个空地某个方向被经过了两次：$a \lor b = 1, \neg a \to b, \neg b \to a$；
   不存在一个空地被同个方向被经过两次以上的情况。（由光路可逆性易得）

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 5005;
int n, m, cnt2, cnt, low[N], dfn[N], belong[N], vis[N];
int dx[4] = { 0, 0, -1, 1 }, dy[4] = { -1, 1, 0, 0 }, t1[4] = { 2, 3, 0, 1}, t2[4] = {3, 2, 1, 0};
char s[55][55];
stack<int> st;
vector<int> edge[N], path;
vector<pair<int, int> > p[2505];

void tarjan(int u)
{
    dfn[u] = low[u] = ++cnt;
    st.push(u), vis[u] = true;
    for (int x : edge[u]) {
        if (!dfn[x]) {
            tarjan(x);
            low[u] = min(low[u], low[x]);
        } else if (vis[x])
            low[u] = min(low[u], dfn[x]);
    }
    if (low[u] == dfn[u]){
        cnt2++;
        while (st.top() != u) {
            int x = st.top();
            st.pop();
            belong[x] = cnt2;
            vis[x] = false;
        }
        belong[u] = cnt2, vis[u] = false;
        st.pop();
    }
}

bool check(){
    cnt = 0;
    for (int i = 1; i <= n * m * 2; i++)
        if (!dfn[i])
            tarjan(i);
    for (int i = 1; i <= n * m; i++)
        if (belong[i] == belong[i + n * m])
            return false;
    return true;
}

bool find(int x, int y, int dir){
    while (true){
        x += dx[dir], y += dy[dir];
        if (x < 1 || x > n || y < 1 || y > m || s[x][y] == '#')
            return true;
        else if (s[x][y] == '|' || s[x][y] == '-')
            return false;
        else if (s[x][y] == '.')
            path.push_back(x * m + y - m);
        else {
            if (s[x][y] == '\\')
                dir = t1[dir];
            else
                dir = t2[dir];
        }
    }
}

bool solve(){
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
        cin >> (s[i] + 1);
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++){
            if (s[i][j] != '|' && s[i][j] != '-')
                continue;
            bool f1 = find(i, j, 0) && find(i, j, 1);
            if (f1)
                for (int x: path)
                    p[x].push_back({i * m + j - m, 0});
            else
                edge[i * m + j - m].push_back(i * m + j - m + n * m);
            path.clear();
            bool f2 = find(i, j, 2) && find(i, j, 3);
            if (f2)
                for (int x: path)
                    p[x].push_back({i * m + j - m, 1});
            else
                edge[i * m + j - m + n * m].push_back(i * m + j - m);
            path.clear();
            if (!f1 && !f2)
                return false;
        }
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++){
            if (s[i][j] != '.')
                continue;
            int pos = i * m + j - m;
            if (p[pos].empty())
                return false;
            if (p[pos].size() == 1){
                int a = p[pos][0].first, b = p[pos][0].second;
                edge[a + !b * n * m].push_back(a + b * n * m);
            }
            else {
                int a = p[pos][0].first, b = p[pos][0].second, c = p[pos][1].first, d = p[pos][1].second;
                edge[a + !b * n * m].push_back(c + d * n * m);
                edge[c + !d * n * m].push_back(a + b * n * m);
            }
        }
    return check();
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin >> t;
    for (int i = 1; i <= t; i++){
        cout << "Case #" << i << ": ";
        bool x = solve();
        if (x){
            cout << "POSSIBLE" << "\n";
            for (int i = 1; i <= n; i++){
                for (int j = 1; j <= m; j++)
                    if (s[i][j] == '|' || s[i][j] == '-')
                        cout << (belong[i * m + j - m] > belong[i * m + j - m + n * m] ? "|" : "-");
                    else
                        cout << s[i][j];
                cout << "\n";
            }
        }
        else {
            cout << "IMPOSSIBLE" << "\n";
        }
        for (int i = 1; i <= n * m * 2; i++)
            belong[i] = low[i] = dfn[i] = vis[i] = 0, edge[i].clear();
        for (int i = 1; i <= n * m; i++)
            p[i].clear();
        cnt2 = 0;
    }
    return 0;
}
```
