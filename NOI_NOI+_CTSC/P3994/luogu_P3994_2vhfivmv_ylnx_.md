### 前置知识

斜率优化。

### 思路

显而易见的是，城市 $i$ 只能前往其祖先城市。

令 $dis_i$ 表示 $i$ 城市和根城市的距离，则有转移方程：

$$dp_i=\min(dp_i,dp_j+(dis_i-dis_j)×p_i+q_i)$$

然后发现如果暴力转移，那么就会超时，所以考虑优化。

化简转移方程得：

$$dp_i=\min(dp_i,dp_j+dis_i×p_i-dis_j×p_i+q_i)$$

将 $dp_i-dis_i×p_i-q_i$ 看成 $b$，$dp_j$ 看成 $y$，$dis_j$ 看成 $x$，$p_i$ 看成 $k$，发现可以使用斜率优化。

然后就是在遍历树的时候维护单调队列，记得需要回溯。

代码如下：

```c++
#include<bits/stdc++.h>
#define int long long
#define rep(i,l,r) for(int i=l;i<=r;i++)
#define per(i,l,r) for(int i=l;i>=r;i--)
#define pb push_back
#define ull unsigned long long
using namespace std;
const int N=1e6+5;
struct node{
    int v,w;
};
int n;
int h,t;
int p[N];
int q[N];
int dp[N];
int dq[N];
int dis[N];
vector<node>g[N];
int X(int i){
    return dis[i];
}
int Y(int i){
    return dp[i];
}
long double get(int i,int j){
    if(X(i)==X(j))return 1e18;
    return (Y(i)-Y(j))*1.0/(X(i)-X(j));
}
void dfs(int u){
    vector<int>a;
    int oh=h;
    while(h<t&&get(dq[h],dq[h+1])<=p[u])h++;
    dp[u]=dp[dq[h]]+(dis[u]-dis[dq[h]])*p[u]+q[u];
    while(h<t&&get(dq[t-1],dq[t])>=get(dq[t-1],u))a.pb(dq[t--]);
    dq[++t]=u;
    for(auto &[v,w]:g[u]){
        dis[v]=dis[u]+w;
        dfs(v);
    }
    h=oh;
    t--;
    while(a.size())dq[++t]=a.back(),a.pop_back();
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    rep(i,2,n){
        int f,w;
        cin>>f>>w>>p[i]>>q[i];
        g[f].pb({i,w});
    }
    h=1;
    dq[++t]=1;
    for(auto &[v,w]:g[1]){
        dis[v]=w;
        dfs(v);
    }
    rep(i,2,n)cout<<dp[i]<<"\n";
    return 0;
}
```
