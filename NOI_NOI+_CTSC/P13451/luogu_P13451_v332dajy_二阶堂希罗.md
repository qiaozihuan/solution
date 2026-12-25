温馨提醒：$s_i$ 可能为负。

我们考虑套用一个最小割比较典型的模型——连向源点代表选择升级，连向汇点代表不选。

如何限制如果一个信号塔 $x$ 可以向 $y$ 发送数据，那么如果 $x$ 升级则 $y$ 也必须升级？

首先，对于 $s_i > 0$ 的点，我们默认选择，向源点 $S$ 连一条流量为 $s_i$ 的边，否则对于 $s_i < 0$ 的点，向汇点连一条流量为 $-s_i$ 的边。

然后对于一对 $x$ 可以向 $y$ 发送数据的点对，我们从 $x$ 向 $y$ 连一条流量为正无穷的边。

然后用所有正权边之和减去最大流（最小割）即是答案。

为什么？连向源点的边是我们建信号塔得到的净收益，连向汇点的边是我们得到收益付出的代价，选择割掉源点的边代表因为代价从而放弃升级的利益，割掉汇点的边代表选择接受代价从而获得利益。

下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<queue>
#define int long long
#define PII pair<int,int>
using namespace std;
int t,n,m,q,S,T,dis[100005],now[100005],ans,vis[100005];
struct edge{
    int x,v,id;
};
struct node{
    int x,y,r,s;
}p[100005];
vector<edge>s[100005];
bool bfs(){
    for(int i=1;i<=T;i++) dis[i]=1e18;
    dis[S]=0;now[S]=0;
    queue<int>q;q.push(S);
    while(q.size()){
        int x=q.front();q.pop();
        for(int i=0;i<s[x].size();i++){
            int y=s[x][i].x,w=s[x][i].v;
            if(w>0&&dis[y]==1e18){
                q.push(y);now[y]=0;dis[y]=dis[x]+1;
                if(y==T) return 1;
            }
        }
    }
    return 0;
}
int dfs(int x,int sum){
    if(x==T) return sum;
    int k,res=0;
    for(int i=now[x];i<s[x].size();i++){
        if(sum==0) break;
        now[x]=i;
        int y=s[x][i].x,w=s[x][i].v,id=s[x][i].id;
        if(w>0&&dis[y]==dis[x]+1){
            k=dfs(y,min(sum,w));
            s[x][i].v-=k;s[y][s[x][i].id].v+=k;
            res+=k;sum-=k;
        }
    }
    if(res==0) dis[x]=0;
    return res;
}
void add(int x,int y,int w){
    s[x].push_back({y,w,(int)s[y].size()});
    s[y].push_back({x,0,(int)s[x].size()-1});
}
signed main(){
    cin>>t;int id=0;
    while(t--){
        cin>>n;S=2*n+1,T=2*n+2;id++;ans=0;
        for(int i=1;i<=T;i++) s[i].clear();
        for(int i=1;i<=n;i++) cin>>p[i].x>>p[i].y>>p[i].r>>p[i].s,ans+=max(0ll,p[i].s);
        for(int i=1;i<=n;i++){
            if(p[i].s>=0) add(S,i,p[i].s);
            else add(i,T,-p[i].s);
            for(int j=1;j<=n;j++){
                if(i==j) continue;
                if(p[i].r*p[i].r>=((p[i].x-p[j].x)*(p[i].x-p[j].x))+((p[i].y-p[j].y)*(p[i].y-p[j].y))){
                    add(i,j,1e18);
                }
            }
        }
        while(bfs()){
            ans-=dfs(S,1e18);
        }
        cout<<"Case #"<<id<<": "<<ans<<endl;
    }
    return 0;
}
```
