先考虑有解的情况。

观察数据范围 $K\le 50$ 发现 $K$ 很小，考虑分层图 dp。

$f_{u,k}$ 表示从 $1$ 节点到 $u$ 节点的路径长度恰好为 $dist_u+k$ 的路径数。其中 $dist_u$ 表示 $1$ 到 $u$ 的最短路。

则有状态转移方程：
$$
f_{u,k}=\sum_{(v,u)\in E}f_{v,dist_u+k-w(v,u)-dist_v}
$$
可以用记忆化搜索+反向建图实现。


---


再考虑无解的情况。

容易发现若在限定的路径长度下存在权值为 0 的环，则有无穷多条合法路径，即在状态转移过程中需要直接或间接依赖自己。

因此我们可以在记忆化搜索过程中给正在计算的状态打上标记，若在计算过程中又遇到了打上标记的状态，则可以判定无解。计算完该状态后再除去标记即可。


---

**注**：由于要判断节点 1 是不是也处在环中，所以要先假装把节点 1 计算一下再给他赋初值。


---


代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> PII;
const int N=1e5+10,M=4e5+10;
int e[M],ne[M],h[N],idx,w[M],uh[N];
int dist[N],n,m,K,mod,flag;
int f[N][55],st[N][55];
void add(int h[],int a,int b,int c){
    e[idx]=b,w[idx]=c,ne[idx]=h[a],h[a]=idx++;
}
void dijkstra(){
    priority_queue<PII,vector<PII>,greater<PII>> q;
    q.push({0,1});
    memset(dist,0x3f,sizeof dist);
    dist[1]=0;
    while(q.size()){
        PII t=q.top();
        q.pop();
        int id=t.second,d=t.first;
        for(int i=h[id];~i;i=ne[i]){
            int j=e[i];
            if(dist[j]>d+w[i]){
                dist[j]=d+w[i];
                q.push({dist[j],j});
            }
        }
    }
}
int dp(int u,int k){
    if(st[u][k]) flag=1;
    if(f[u][k]!=-1) return f[u][k];
    f[u][k]=0;
    st[u][k]=1;
    for(int i=uh[u];~i;i=ne[i]){
        int j=e[i];
        int k1=dist[u]+k-w[i]-dist[j];
        if(k1<=K&&k1>=0) f[u][k]=1ll*(f[u][k]+dp(j,k1))%mod;
    }
    st[u][k]=0;
    if(u==1&&k==0) f[u][k]=1;
    return f[u][k];
}
int main(){
    int t;
    cin>>t;
    while(t--){
        idx=flag=0;
        memset(h,-1,sizeof h);
        memset(uh,-1,sizeof uh);
        memset(f,-1,sizeof f);
        cin>>n>>m>>K>>mod;
        while(m--){
            int a,b,c;
            cin>>a>>b>>c;
            add(h,a,b,c);
            add(uh,b,a,c);
        }
        dijkstra();
        int ans=0;
        for(int i=0;i<=K;i++) ans=1ll*(ans+dp(n,i))%mod;
        if(!flag) cout<<ans<<endl;
        else cout<<-1<<endl;
    }
    return 0;
}
```
