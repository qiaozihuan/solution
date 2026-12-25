[P12976 受力分析 Force](https://www.luogu.com.cn/problem/P12976)

观察到题目给了很多不等式关系，且变量之间相互影响不好逐个确定，考虑使用差分约束。

$l_{i,j}\le x_i+y_j\le r_{i,j}\Rightarrow l_{i,j}\le x_i-(-y_j)\le r_{i,j}$，这样就转换为了差分约束的标准形式了。再考虑题目中的额外限制，要保证 $(-y_j)\le 0,x_i\ge 0$，于是把这些不等式一起建图，就能解出 $x_i,(-y_j)$ 的特解。  
再考虑我们需要保证 $[x_1,\cdots,x_n,y_1,\cdots,y_n]$ 的字典序最小。可以发现，在差分约束中对一组变量跑最长路，得到的是 $x_n-x_0$ 的最小值，同时，每个变量 $x_i$ 都被卡到了其**下界**，任意变量擅自 $-1$ 都会导致限制不再合法。发现这个东西就很符合字典序最小的限制啊，因为每个数都不能再变小了。  
所以答案就是刚才建图跑最长路，跑出来的 $[x_1,\cdots,x_n,-(-y_1)_,\cdots,-(-y_n)]$ 吗？并非。  
由于我们的答案是对 $(-y_i)$ 取反才能得到 $y_i$，而为了保证 $y_i$ 的字典序最小，实际上应该保证 $(-y_i)$ 的字典序最大才对，所以我们本应该对 $(-y_i)$ 跑最短路的！但是同一张图中，有可能既对 $x_i$ 跑最长路，又对 $(-y_i)$ 跑最短路吗？显然不太可行。    
但是我们发现，$x_i$ 的优先级确实比 $y_i$ 高，所以对图跑最长路得到的 $x_i$ 是正确的，是字典序最小的解。既然 $x_i$ 都已经求出来了，我们可以带入回题目的不等式中，求出 $y_i$ 的范围，每个都取其下界即可保证 $y_i$ 字典序最小。也就是说我们没必要一遍差分约束同时求出这两个东西，可以通过得出一部分，另一部分用模拟解决。

**差分约束求最长路，得到的解在有下界约束的情况下，字典序最小。**

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n,l[510][510],r[510][510];
vector<pair<int,int>> g[1010];
bool vis[1010];
int dis[1010],cnt[1010];
void spfa(){
    memset(dis,-0x3f,sizeof(dis));
    queue<int> q;
    q.push(0);
    vis[0]=1;
    dis[0]=0;
    while(!q.empty()){
        int u=q.front();
        q.pop();
        vis[u]=0;
        for(auto vv:g[u]){
            int v=vv.first,w=vv.second;
            if(dis[v]<dis[u]+w){
                dis[v]=dis[u]+w;
                cnt[v]=cnt[u]+1;
                if(cnt[v]>=2*n+1){
                    cout<<"-1";
                    exit(0);
                }
                if(!vis[v]) q.push(v),vis[v]=1;
            }
        }
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            cin>>l[i][j];
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            cin>>r[i][j];
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            g[n+j].push_back({i,l[i][j]});
            g[i].push_back({n+j,-r[i][j]});
        }
    }
    for(int i=1;i<=n;i++) g[0].push_back({i,0});
    for(int i=1;i<=n;i++) g[n+i].push_back({0,0});
    spfa();
    for(int i=1;i<=n;i++) cout<<dis[i]<<' ';
    cout<<'\n';
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++) l[i][j]-=dis[i];
    }
    for(int j=1;j<=n;j++){
        int y=0;
        for(int i=1;i<=n;i++) y=max(y,l[i][j]);
        cout<<y<<' ';
    }
    return 0;
}
```
