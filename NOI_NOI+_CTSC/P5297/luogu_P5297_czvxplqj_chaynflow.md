## Description

给你一张地图，有炮台、空地、障碍，反射镜，问能否将炮台进行改造，让所有空地都能被至少一个炮台打到，且炮台之间不能互相攻击。

## Solution

先来大概说明一个结论：一个空地最多被横竖各一个炮台打到。

因为炮台的路线满足“可逆性”，如果一种不会互相攻击的方案一个格子左、右各被打了一次，说明走格子左侧的炮台可以沿着右侧路线攻击到走格子右侧的炮台，与不互相攻击矛盾。上下分析类似。

接着回到原题，发现一个炮台要么横，要么竖，符合一个 2-SAT 模型，接下来找限制条件：

1. 如果一个炮台竖打或横打会打到其他炮台，那么这个炮台只能横/竖放。

2. 如果一个格子无法被穿过，直接 `IMPOSSIBLE`。

3. 如果一个格子只能被一个炮台打到，则那个炮台只能那样放。

4. 如果一个格子会被两个方向打到，则若其中一个炮台没有这样放，另一个必须这样放。

如何计算一个格子会被哪些炮台打到呢？直接模拟一遍一个炮台横竖穿过的格子，如果不会击中其他炮台则这些格子可以被这个炮台击中。

然后建边跑 2-SAT 即可。

## Code

有点长。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5;
const int S = 52;
vector <int> g[N];
int low[N], num[N], dfn;
int cnt, sccno[N];
stack <int> s;
void dfs(int u) // 缩点
{
    low[u] = num[u] = ++dfn; 
    s.push(u);
    for (int i = 0; i < (int)g[u].size(); i++)
    {
        int v = g[u][i];
        if (!num[v])
        {
            dfs(v);
            low[u] = min(low[u], low[v]);
        }
        else if (!sccno[v]) 
            low[u] = min(low[u], num[v]);
    } 
    if (num[u] == low[u])
    {
        cnt++; 
        int v;
        do
        {
            v = s.top();
            s.pop(); 
            sccno[v] = cnt;
        } while (u != v);
    }
}
int t, n, m;
string mp[S];
struct point // 一个格子
{
    int x, y;
    point(){}
    point(int _x, int _y):x(_x),y(_y){}
};
int dots; // 建出来的
vector <point> pao;
vector <int> paos[S][S];
vector <point> path;
bool is_in(int x, int y)
{
    return (x >= 1 && x <= n && y >= 1 && y <= m);
}
bool canshoot(int x, int y, int dx, int dy) // 模拟射击
{
    if (!is_in(x, y) || mp[x][y] == '#') return true;
    else if (mp[x][y] == '.') {path.push_back(point(x, y)); return canshoot(x - dx, y - dy, dx, dy);}
    else if (mp[x][y] == 'p') return false;
    else if (mp[x][y] == '/')
    {
        int fx = -dy, fy = -dx;
        return canshoot(x - fx, y - fy, fx, fy);
    }
    else
    {
        int fx = dy, fy = dx;
        return canshoot(x - fx, y - fy, fx, fy);
    }
}
void addin(int x) // 炮经过的位置
{
    for (int i = 0; i < (int)path.size(); i++)
    {
        point u = path[i];
        paos[u.x][u.y].push_back(x);
    }
}
bool printed;
void build_graph() // 建 2-SAT
{
    for (int i = 0; i < (int)pao.size(); i++)
    {
        dots++;
        point p = pao[i];
        path.clear();
        if (canshoot(p.x, p.y - 1, 0, 1) && canshoot(p.x, p.y + 1, 0, -1)) addin(dots);
        else g[dots].push_back(dots ^ 1);
        path.clear();
        if (canshoot(p.x + 1, p.y, -1, 0) && canshoot(p.x - 1, p.y, 1, 0)) addin(dots ^ 1);
        else g[dots ^ 1].push_back(dots);
        dots++;
    }
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            if (mp[i][j] != '.') continue;
            if (paos[i][j].empty())
            {
            	printf("IMPOSSIBLE\n");
            	printed = true;
            	return;
			}
            else if ((int)paos[i][j].size() == 2)
            {
                g[paos[i][j][1] ^ 1].push_back(paos[i][j][0]);
                g[paos[i][j][0] ^ 1].push_back(paos[i][j][1]);
                continue;
            }
            else
            {
                g[paos[i][j][0] ^ 1].push_back(paos[i][j][0]);
            }
        }
    }
}
void two_SAT() // 2-SAT 板子
{
    memset(num, 0, sizeof(num));
    memset(low, 0, sizeof(low));
    memset(sccno, 0, sizeof(sccno));
    for (int i = 2; i <= dots; i++)
        if (!num[i])
            dfs(i);
    bool ok = true;
    for (int i = 2; i <= dots; i += 2)
        if (sccno[i] == sccno[i ^ 1])
        {
            ok = false; 
            break;
        }
    if (ok)
        printf("POSSIBLE\n");
    else
        printf("IMPOSSIBLE\n"), printed = true;
}
void clear() // 清空
{
	printed = false;
    pao.clear();
    for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++) paos[i][j].clear();
    for (int i = 1; i <= dots; i++) g[i].clear();
    dfn = cnt = 0;
    dots = 1;
}
int main() 
{
    cin >> t;
    while (t--)
    {
        clear();
        cin >> n >> m;
        for (int i = 1; i <= n; i++)
        {
            cin >> mp[i]; mp[i] = ' ' + mp[i];
            for (int j = 1; j <= m; j++)
            {
                if (mp[i][j] == '|' || mp[i][j] == '-')
                {
                    pao.push_back(point(i, j));
					mp[i][j] = 'p';
				}
            }
        }
        build_graph();
        if (!printed)
            two_SAT();
        if (!printed) // 输出方案
        {
            for (int i = 0; i < (int)pao.size(); i++)
            {
                if (sccno[2 + 2 * i] > sccno[3 + 2 * i])
                    mp[pao[i].x][pao[i].y] = '|';
                else
                    mp[pao[i].x][pao[i].y] = '-';
            }
            for (int i = 1; i <= n; i++)
            {
                for (int j = 1; j <= m; j++)
                {
                    cout << mp[i][j];
                }
                cout << "\n";
            }
        }
    }
    return 0;
}
```
