考虑到最短路就赢了。

思考如何移动，即如何建图。无非就是两种方式：
1. 从任意一个点直接移动到下一个冰块处，移动 $1$ 次。
2. 利用新产生的冰块来回反弹一次到达相邻的点，移动 $2$ 次。

注意到如果需要再次利用新产生的冰块，至少需要反弹 $3$ 次，一定不优。

时间复杂度 $\mathcal{O}(n\log n)$，可以通过。
```cpp
// 代码经过 DS 修饰
#include<bits/stdc++.h>
using namespace std;
constexpr int N = 1e3 + 1;
int n, m;
char a[N][N];
int sx, sy, tx, ty;
#define getid(x, y) (m * (x) + (y))

struct edge {
    int v, w;
    bool operator<(const edge o) const {return w > o.w;}
}; 
vector<edge> g[N * N];

void build() {
    // 预处理四个方向能滑到的位置
    for(int i = 1; i < n - 1; ++i) {
        for(int j = 1; j < m - 1; ++j) {
            if(a[i][j] == '.') {
                // 向上滑
                int x = i, y = j;
                while(x > 0 && a[x-1][y] == '.') x--;
                if(x != i) g[getid(i, j)].push_back({getid(x, y), 1});
                
                // 向下滑
                x = i, y = j;
                while(x < n-1 && a[x+1][y] == '.') x++;
                if(x != i) g[getid(i, j)].push_back({getid(x, y), 1});
                
                // 向左滑
                x = i, y = j;
                while(y > 0 && a[x][y-1] == '.') y--;
                if(y != j) g[getid(i, j)].push_back({getid(x, y), 1});
                
                // 向右滑
                x = i, y = j;
                while(y < m-1 && a[x][y+1] == '.') y++;
                if(y != j) g[getid(i, j)].push_back({getid(x, y), 1});
            }
        }
    }
    
    // 相邻点之间用两次移动
    for(int i = 1; i < n - 1; ++i) {
        for(int j = 1; j < m - 1; ++j) {
            if(a[i][j] == '.') {
                if(i > 0 && a[i-1][j] == '.') {
                    g[getid(i, j)].push_back({getid(i-1, j), 2});
                }
                if(i < n-1 && a[i+1][j] == '.') {
                    g[getid(i, j)].push_back({getid(i+1, j), 2});
                }
                if(j > 0 && a[i][j-1] == '.') {
                    g[getid(i, j)].push_back({getid(i, j-1), 2});
                }
                if(j < m-1 && a[i][j+1] == '.') {
                    g[getid(i, j)].push_back({getid(i, j+1), 2});
                }
            }
        }
    }
}

int dij() {
    static int dis[N * N]; 
    memset(dis, 0x3f, sizeof(dis));
    dis[getid(sx, sy)] = 0;
    
    static priority_queue<edge> q; 
    q.push({getid(sx, sy), 0});
    
    static bool vis[N * N];
    memset(vis, 0, sizeof(vis));
    
    const int t = getid(tx, ty);
    
    while(!q.empty()) {
        const auto [u, d] = q.top(); 
        q.pop();
        if(vis[u]) continue;
        vis[u] = true;
        
        if(u == t) return d;
        
        for(const auto [v, w] : g[u]) {
            if(!vis[v] && dis[v] > dis[u] + w) {
                dis[v] = dis[u] + w;
                q.push({v, dis[v]});
            }
        }
    }
    return -1;
}

int main() {
    ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr);
    cin >> n >> m;
    for(int i = 0; i < n; ++i) cin >> a[i];
    cin >> sx >> sy >> tx >> ty;
    sx--; sy--; tx--; ty--;
    
    // 检查起点和终点是否相同
    if(sx == tx && sy == ty) {
        cout << 0 << '\n';
        return 0;
    }
    
    build();
    cout << dij() << '\n';
    return 0;
}
```
