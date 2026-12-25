# P12976 受力分析 Force
[P12976 受力分析 Force](https://www.luogu.com.cn/problem/P12976)

## 思路

$l_{i,j} \le x_i + y_j \le r_{i,j}$ 这个式子看着就很能差分约束，稍微转化一下可以得到 $-x_i \le y_j - l_{i,j}$ 和 $y_j \le -x_i + r_{i,j}$，那就可以建一个节点数为 $2n$ 的图，分别表示 $-x_i$ 和 $y_j$，然后跑一下差分约束。

但是，我们还需要满足以下条件：
 - $x_i,y_j \ge 0$
 - 字典序最小。

第一个条件是容易满足的，只要建一个超级源点，向所有 $-x_i$ 连边权为 $0$ 的边，就可以天然满足 $-x_i \le 0$，即 $x_i \ge 0$。

字典序最小如何满足？因为 $x_i$ 全部在 $y_j$ 的前面，所以先满足 $x$ 的序列字典序最小。跑最短路差分约束时，我们不断调整解，把解不断调小，最后得出一个可行解，说明这个解无法再变小，即我们求得的是最大解，$-x_i$ 最大，$x_i$ 就最小，因此，第二个条件也是天然满足的。

最后再单独算一遍 $y$ 序列的值就可以了。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

int main(){
    int n;
    cin>>n;
    vector<vector<ll>> l(n + 1,vector<ll>(n + 1)),r(n + 1,vector<ll>(n + 1));
    for(int i = 1;i <= n;i++){
        for(int j = 1;j <= n;j++){
            cin>>l[i][j];
        }
    }
    for(int i = 1;i <= n;i++){
        for(int j = 1;j <= n;j++){
            cin>>r[i][j];
        }
    }
    vector<vector<pair<ll,ll>>> G(2 * n + 1);
    for(int i = 1;i <= n;i++){
        for(int j = 1;j <= n;j++){
            int x = i,y = j + n;
            G[y].push_back({x,-l[i][j]});
            G[x].push_back({y,r[i][j]});
        }
    }
    queue<ll> q;
    vector<bool> vis(2 * n + 1);
    vector<ll> cnt(2 * n + 1),dis(2 * n + 1,4e18);
    for(int i = 1;i <= n;i++){
        G[0].push_back({i,0});
    }
    for(int i = n + 1;i <= 2 * n;i++){
        G[i].push_back({0,0});
    }
    q.push(0);
    dis[0] = 0;
    while(!q.empty()){
        int u = q.front();
        q.pop();
        vis[u] = 0;
        for(auto [v,w] : G[u]){
            if(dis[v] > dis[u] + w){
                dis[v] = dis[u] + w;
                if(!vis[v]){
                    q.push(v);
                    vis[v] = 1;
                    cnt[v]++;
                    if(cnt[v] > 2 * n){
                        cout<<-1;
                        return 0;
                    }
                }
            }
        }
    }
    
    vector<ll> y(n + 1);
    for(int j = 1;j <= n;j++){
        ll lo = 0;
        ll hi = (ll)4e18;
        for(int i = 1;i <= n;i++){
            int x = i;
            lo = max(lo,dis[x] + l[i][j]);
            hi = min(hi,dis[x] + r[i][j]);
        }
        if(lo > hi){
            cout<<-1;
            return 0;
        }
        y[j] = lo;
    }
    for(int i = 1;i <= n;i++){
        cout<<-dis[i]<<' ';
    }
    cout<<'\n';
    for(int i = 1;i <= n;i++){
        cout<<y[i]<<' ';
    }
    return 0;
}
```
