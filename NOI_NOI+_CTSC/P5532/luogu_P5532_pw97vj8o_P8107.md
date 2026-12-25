首先 dfs 出所有连通块。对于一个连通块 $X$，可以定义一个变量 $d_{X}$ 表示下落后连通块 $X$ 最低点在哪一行。预处理出连通块中每个点 $(i,j)$ 比它所在连通块最低点高了 $t_{(i,j)}$ 行，则每个点下落后的位置为 $x-t_{(i,j)}+1$。

对于两个连通块 $A,B$，若 $(p,y)\in A,(q,y)\in B,p<q$，则我们可以得出 $d_A-t_{(p,y)}+1<d_B-t_{(q,y)}+1$，是一个差分约束的形式。所以可以列出所有这样的限制后建图跑一遍差分约束即可。

由于建 $0$ 边跑最短路差分约束所求的解是 $\leq 0$ 的最大值，所以对于每个数 $+n$ 即为最终的位置。

不卡 spfa 啊。

```cpp
//P5532
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const int N = 5e6 + 10;
const int dx[4] = {0, -1, 1, 0}, dy[4] = {-1, 0, 0, 1};
int plv[N], pcl[N], vs[N], ds[N], n, m, cs;
vector<pair<int, int> > g[N];
char pl[N], ans[N];

void dfs(int x, int y, int l, int c){
    char (&s)[n+3][m+3] = decltype(s)(pl);
    int (&cl)[n+3][m+3] = decltype(cl)(pcl);
    int (&lv)[n+3][m+3] = decltype(lv)(plv);
    lv[x][y] = l;
    cl[x][y] = c;
    for(int i = 0; i < 4; ++ i){
        int xx = x + dx[i], yy = y + dy[i];
        if(s[xx][yy] == '#' && !lv[xx][yy]){
            dfs(xx, yy, l-dx[i], c);
        }
    }
}
void spfa(int st){
    queue<int> q;
    memset(vs, 0, sizeof(vs));
    memset(ds, 0x3f, sizeof(ds));
    vs[st] = 1, ds[st] = 0, q.push(st);
    while(!q.empty()){
        int x = q.front();
        q.pop();
        vs[x] = 0;
        for(auto i : g[x]){
            if(ds[i.first] > ds[x] + i.second){
                ds[i.first] = ds[x] + i.second;
                if(!vs[i.first]){
                    q.push(i.first);
                    vs[i.first] = 1;
                }
            }
        }
    }
}

int main(){
    scanf("%d%d", &n, &m);
    char (&s)[n+3][m+3] = decltype(s)(pl);
    char (&t)[n+3][m+3] = decltype(t)(ans);
    int (&cl)[n+3][m+3] = decltype(cl)(pcl);
    int (&lv)[n+3][m+3] = decltype(lv)(plv);
    for(int i = 1; i <= n; ++ i){
        scanf("%s", s[i] + 1);
    }
    for(int i = n; i >= 1; -- i){
        for(int j = 1; j <= m; ++ j){
            t[i][j] = '.';
            if(!lv[i][j] && s[i][j] == '#'){
                dfs(i, j, 1, ++ cs);
            }
        }
    }
    for(int j = 1; j <= m; ++ j){
        int ls = 0;
        for(int i = n; i >= 1; -- i){
            if(s[i][j] != '#'){
                continue;
            }
            if(ls && cl[i][j] != cl[ls][j]){
                g[cl[ls][j]].emplace_back(cl[i][j], lv[i][j]-lv[ls][j]-1);
            }
            ls = i;
        }
    }
    for(int i = 1; i <= cs; ++ i){
        g[cs+1].emplace_back(i, 0);
    }
    spfa(cs + 1);
    for(int i = 1; i <= n; ++ i){
        for(int j = 1; j <= m; ++ j){
            if(s[i][j] == '#'){
                t[ds[cl[i][j]]+n-lv[i][j]+1][j] = '#';
            }
        }
    }
    for(int i = 1; i <= n; ++ i){
        printf("%s\n", t[i] + 1);
    }
    return 0;
}
```
