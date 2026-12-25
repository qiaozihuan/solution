**upd on 2026.11.18：之前的版本误粘贴成了 18pts 代码，已更改为 AC 代码。**

考虑确定完整的我们要走的路径后，一定是让这条路径上的所有边取 $a_i$，其它所有边取 $b_i$ 最优，证明显然。要完成这一点，对于一段前缀路径 $P_1$ 到 $P_k$，就可以让两个人分别从 $v_{P_k}$ 和 $1$ 出发，分别代表走这段前缀路径的最短路，和可以任意走的最短路，让第一个人先经过的边取 $a_i$，第二个人先经过的边取 $b_i$，即可达成我们期望的最终局面。遇见同时经过的情况显然应该取 $a_i$，所以可以令第一个人的起始时间减 $0.5$，然后枚举 $k$ 跑 Dijkstra 就可通过，如果要追求速度可以把枚举 $k$ 换成二分。

::::info[时间复杂度 $O(TM\log M\log P)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2005;
#define tp tuple<int,int,int>
const pair<int,int> INF={0x3f3f3f3f,0};
pair<int,int> dis[N];
vector<tuple<int,int,int>> v[N];
int n,m,k,x[N],y[N],a[N],b[N],p[N],vis[N];
priority_queue<tp,vector<tp>,greater<>> q;
bool check(int mid,int sum=0){
    fill(vis,vis+n+1,0),fill(dis,dis+n+1,INF);
    q.emplace(0,1,1),dis[1]={0,0};
    for(int i=1;i<=mid;i++){
        dis[y[p[i]]]={sum+=a[p[i]],0};
        q.emplace(sum,1,y[p[i]]);
    }
    q.emplace(sum,0,y[p[mid]]);
    while(!q.empty()){
        auto [sum,op,num]=q.top();q.pop();
        if(vis[num])  continue;vis[num]=1;
        for(auto [x,a,b]:v[num]){
            int w=sum+(!op?a:b);
            pair<int,int> pw={w,op};
            if(pw>=dis[x])  continue;
            dis[x]=pw,q.emplace(w,op,x);
        }
    }
    return dis[2].second==0;
}
void solve(){
    cin>>n>>m>>k,fill(vis,vis+n+1,0),vis[1]=1;
    for(int i=1;i<=m;i++){
        cin>>x[i]>>y[i]>>a[i]>>b[i];
        v[x[i]].emplace_back(y[i],a[i],b[i]);
    }
    int l=0,r=k;
    for(int i=1;i<=k;i++)  cin>>p[i];
    for(int i=1;i<=k;i++){
        if(vis[y[p[i]]]||vis[2]){r=i-1;break;}
        vis[y[p[i]]]=1;
    }
    while(l<r){
        int mid=(l+r+1)>>1;
        check(mid)?l=mid:r=mid-1;
    }
    for(int i=1;i<=n;i++)  v[i].clear();
    if(r!=k)  return cout<<p[r+1]<<"\n",void();
    return cout<<"Looks Good To Me\n",void();
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    int t;cin>>t;
    for(int i=1;i<=t;i++)
        cout<<"Case #"<<i<<": ",solve();
}
```
::::
