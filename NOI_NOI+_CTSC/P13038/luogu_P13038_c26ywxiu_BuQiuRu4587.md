不知道为啥我想了这么久/tuu。

首先考虑如果去掉操作一怎么做，只有交换乍一看还有点难度。

不过你会发现两个很显然的东西：

1. 连续翻转一条路径，相当于是平移路径，然后把第一个位置放到最后面。
2. 我不可能交换两个一样的位置。

所以基本的操作是，对于 011..111，变成 11..1110，然后你发现，你可以以路径长度的代价交换两个数字了。

所以没有操作一做法是简单的，直接把要修改的红点和要修改的绿点建二分图，边权是两个点的曼哈顿距离乘 $S$，跑费用流就好了。

如果有操作一，注意到操作一与操作二不交，比较感性的理解是，对于 00，你想把他变成 01，绝对是直接对第二个 0 做操作一，而不是对第一个位置操作一再交换他们。

所以做法呼之欲出，设要修改的数量为 $k$，如果使用操作二的方法，满足了 $2t$ 个点的限制，那么操作一的次数一定是 $k-2t$，所以直接跑费用流，每做一轮 EK，就用这个式子动态更新答案即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,F,S;
struct edge{
    int from,to,val,w;
}e[105*105*2];int head[105],siz=1;
void adde(int x,int y,int z,int w){
    e[++siz].to=y,e[siz].val=z,e[siz].w=w;
    e[siz].from=head[x],head[x]=siz;
}
void addedge(int x,int y,int z,int w){
    adde(x,y,z,w),adde(y,x,0,-w);
}
char a[105][105],b[105][105];
int id[105][105];
int dis[105],vis[105],pre[105];
bool spfa(int s,int t){
    for(int i=1;i<=t;i++) dis[i]=1e18,vis[i]=0,pre[i]=0;
    queue<int> q;q.push(s);
    dis[s]=0;
    while(!q.empty()){
        int now=q.front();q.pop();
        vis[now]=0;
        for(int i=head[now];i;i=e[i].from){
            int u=e[i].to;
            if(!e[i].val) continue;
            if(dis[u]>dis[now]+e[i].w){
                dis[u]=dis[now]+e[i].w;
                pre[u]=i;
                if(!vis[u]){
                    vis[u]=1;
                    q.push(u);
                }
            }
        }
    }return dis[t]<1e18;
}
int tid;
void solve(){
    cin>>n>>m>>F>>S;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>a[i][j];
            id[i][j]=0;
        }
    }
    int tot=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>b[i][j];
            if(a[i][j]!=b[i][j]){
                id[i][j]=++tot;
            }
        }
    }
    int s=tot+1,t=s+1;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(!id[i][j]) continue;
            if(a[i][j]=='M') addedge(s,id[i][j],1,0);
            else addedge(id[i][j],t,1,0);
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(!id[i][j]) continue;
            if(a[i][j]!='M') continue;
            for(int x=1;x<=n;x++){
                for(int y=1;y<=m;y++){
                    if(!id[x][y]) continue;
                    if(a[x][y]=='M') continue;
                    addedge(id[i][j],id[x][y],1,(abs(i-x)+abs(j-y))*S);
                }
            }
        }
    }
    int ans=tot*F;
    int sum=0;
    while(spfa(s,t)){
        sum+=dis[t];tot-=2;ans=min(ans,sum+tot*F);
        int x=t;
        while(x!=s){
            e[pre[x]].val--,e[pre[x]^1].val++;
            x=e[pre[x]^1].to;
        }
    }cout<<"Case #"<<++tid<<": "<<ans<<'\n';

    for(int i=1;i<=t;i++) head[i]=0;
    for(int i=1;i<=siz;i++) e[i].from=e[i].to=e[i].val=e[i].w=0;
    siz=1;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    int tt;cin>>tt;
    while(tt--) solve();
}
```
