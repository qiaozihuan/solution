我们称 $S_i$ 为 $i$ 的颜色。

考虑建立图论模型。

每条边的边权是一个二元组，分别表示权值和、拼接次数，其中权值和为第一关键字。

接下来连 3 种边。

第一种，$i$ 可以花费 $a_{i+1}$ 的权值，0 次拼接次数走到 $i+1$，所以从 $i$ 向 $i+1$ 连一条边权为 $(a_{i+1},0)$ 的边。

第二种，若 $i$ 不是序列中最后一个满足颜色为 $S_i$ 的点，则向下一个颜色为 $S_i$ 的点连一条边权为 $(0,0)$ 的边。

第三种，若 $i$ 不是序列中第一个满足颜色为 $S_i$ 的点，则向第一个颜色为 $S_i$ 的点连一条边权为 $(0,1)$ 的边。

然后跑一个 dijkstra 就做完了。

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,a[300010],b[300010],fir[300010],lst[300010];
struct node{
    int dis,num,id;
    bool operator <(node x) const{
        if(dis==x.dis){
            return num>x.num;
        }
        return dis>x.dis;
    }
};
priority_queue<node>q;
vector<node>g[300010];
int dis1[300010],dis2[300010];
bool vis[300010];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        fir[a[i]]=i;
    }
    for(int i=1;i<=n;i++){
        dis1[i]=1e18;
        cin>>b[i];
        if(lst[a[i]]==0){
            g[fir[a[i]]].push_back({0,1,i});
        }else{
            g[lst[a[i]]].push_back({0,0,i});
        }
        lst[a[i]]=i;
        if(i!=1)g[i-1].push_back({b[i],0,i});
    }
    dis1[1]=b[1],dis2[1]=1;
    q.push({b[1],1,1});
    while(!q.empty()){
        auto now=q.top();
        q.pop();
        if(vis[now.id]) continue;
        vis[now.id]=1;
        for(auto nxt:g[now.id]){
            if(dis1[nxt.id]>dis1[now.id]+nxt.dis||(dis1[nxt.id]==dis1[now.id]+nxt.dis&&dis2[nxt.id]>dis2[now.id]+nxt.num)){
                dis1[nxt.id]=dis1[now.id]+nxt.dis;
                dis2[nxt.id]=dis2[now.id]+nxt.num;
                q.push({dis1[nxt.id],dis2[nxt.id],nxt.id});
            }
        }
    }
    cout<<dis1[n]<<" "<<dis2[n]<<'\n';
}
```
