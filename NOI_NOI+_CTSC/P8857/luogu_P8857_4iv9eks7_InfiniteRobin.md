## 题意

给定一个 DAG，求最小的可重链覆盖数。


## 分析

看到链覆盖数，首先考虑 [Dilworth](https://oi-wiki.org/math/order-theory/#dilworth-%E5%AE%9A%E7%90%86%E4%B8%8E-mirsky-%E5%AE%9A%E7%90%86)。

由于原图是一个标准的 DAG，那么我们完全可以将其当作 Hasse 图，那么题目所求转换为 Hasse 图上的最长反链长度。

注意这里的反链是对于每一条边定义的，因为题目所求的是覆盖所有边。也就是说，这里的不可比指的是无法从一条边的终点到达另一条边的起点。

对于一个有源汇点的图，我们不难发现其反链中的任意一条边一定会将图上的一个平面一分为二，所以我们考虑建出原图的对偶图。

这样，答案就等价于对偶图上两个外部面间的最长路径边数，这个用拓扑排序即可。

关键是对偶图的构建，由于题目输入保证边的顺序是按照顺时针方向给出的，那么我们可以利用这一点，步骤如下。

- 一个点的相邻两条出边一定围成一个新的平面。
- 从这两条相邻边出发，交替向汇点移动，过程中分别记录当前边左 / 右边的平面是当前平面。
- 当两条边交汇时，当前平面被完全确定，也同时更新了每条边左右的平面编号。
- 最后给所有边左右平面连边即可。

建图，拓扑的时间复杂度均为 $\mathcal{O}(n + m)$。



## Code

:::success[[Code](https://www.bilibili.com/video/BV1wir1Y3EVM)]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e4 + 10;

int n, cnt = 1;
vector <int> g[N], dual[N];
vector <int> l[N], r[N];
int dfn[N], in[N];
int dis[N];


int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin >>n;
    for(int i = 1, x, v; i < n; i ++){
        cin >>x;
        l[i].resize(x, 0); r[i].resize(x, 0);
        while(x --){
            cin >>v;
            g[i].push_back(v);
            in[v] ++;
        }
    }
    
    queue <int> q;
    q.push(1);
    int idx = 0;
    while(!q.empty()){
        int k = q.front(); q.pop();
        dfn[k] = ++ idx;
        for(int i : g[k]){
            in[i] --;
            if(in[i] == 0) q.push(i);
        }
    }
    for(int i = 1; i < n; i ++){
        for(int j = 0; j < g[i].size() - 1; j ++){
            l[i][j + 1] = ++ cnt;
            r[i][j] = cnt;
            int x = g[i][j], y = g[i][j + 1];
            while(x != y){
                if((dfn[x] < dfn[y] || y == n) && x != n){
                    r[x][g[x].size() - 1] = cnt;
                    x = g[x].back();
                }
                else{
                    l[y][0] = cnt;
                    y = g[y].front();
                }
            }
        }
    }

    memset(in, 0, sizeof(in));
    cnt ++;
    for(int i = 1; i <= n; i ++){
        for(int j = 0; j < g[i].size(); j ++){
            if(l[i][j] == 0) l[i][j] = 1;
            if(r[i][j] == 0) r[i][j] = cnt;
            dual[l[i][j]].push_back(r[i][j]);
            in[r[i][j]] ++;
        }
    }

    
    q.push(1);
    while(!q.empty()){
        int k = q.front(); q.pop();
        for(int i : dual[k]){
            dis[i] = max(dis[i], dis[k] + 1);
            in[i] --;
            if(in[i] == 0) q.push(i);
        }
    }
    cout <<dis[cnt];

    return 0;
}
:::
