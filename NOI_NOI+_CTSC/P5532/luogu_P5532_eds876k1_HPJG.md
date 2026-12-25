### 思路

这道题可以模拟。

将物体向下落改为地板向上扫描。  
地板有初始的位置（$r$ 行 $c$ 列）和扫描到的行（$h$）。

首先在最下面一行设置地板，然后每一轮检查地板是否扫描到了物体。  
如果扫描到了物体，就将**地板接触的那一块**移到地板的**初始位置**，然后 DFS，将物体中的每一块按照与**地板接触的那一块**的相对位置移动。将移动后物体的每一块设置成新的地板。  
如果没有扫描到物体，就不动这块地板。如果地板所在的地方已经被扫描过了，就删除这块地板。  
每次循环结束时让所有的地板向上扫描一格。

时间复杂度 $O(nm)$。

### 代码
```cpp
#include <iostream>
#include <vector>
#include <string>

using namespace std;

struct F // 地板
{
    int r, c; // 原始位置的行和列
    int h;    // 扫描到的行
};

int dx[] = {0, 1, 0, -1};
int dy[] = {1, 0, -1, 0};
void dfs(int n, int m, F &f, int i, int j, vector<string> &G, vector<string> &ans, vector<F> &F1)
{
    G[i][j] = '.';
    ans[f.r + (i - f.h)][j] = '#';
    F1.push_back({f.r + (i - f.h) - 1, j, i - 1});
    for (int k = 0; k < 4; ++k)
    {
        int ni = i + dx[k], nj = j + dy[k];
        if (ni >= 0 && ni < n && nj >= 0 && nj < m && G[ni][nj] == '#')
        {
            dfs(n, m, f, ni, nj, G, ans, F1);
        }
    }
}

signed main()
{
    ios_base::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    int n, m;
    cin >> n >> m;
    vector<string> G(n, string(m, '.'));
    for (int i = 0; i < n; ++i)
        cin >> G[i];

    vector<vector<bool>> vis(n, vector<bool>(m));
    vector<string> ans(n, string(m, '.'));

    vector<F> F0;
    for (int j = 0; j < m; ++j)
    {
        F0.push_back({n - 1, j, n - 1});
    }
    while (!F0.empty())
    {
        vector<F> F1;
        for (auto &f : F0)
        {
            if (!(0 <= f.h && f.h < n && 0 <= f.r && f.r < n))
                continue;
            if (vis[f.h][f.c])
                continue;
            vis[f.h][f.c] = 1;
            if (G[f.h][f.c] == '.')
            {
                F1.push_back(f);
                continue;
            }
            dfs(n, m, f, f.h, f.c, G, ans, F1); // 如果碰到物体，就将整个物体复制到地板的初始位置，并将这个物体设为新的地板
        }
        F0.clear();
        for (auto &f : F1)
        {
            F0.push_back({f.r, f.c, f.h - 1}); // 向上扫描
        }
    }

    for (int i = 0; i < n; ++i)
        cout << ans[i] << endl;
}
```
