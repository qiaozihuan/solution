# vector 版本费用流
虽然有更简单的建图方式，但是并不影响我建更复杂的图，且没理解简单的图怎么建。

# 建图分析
设源点为 $S$，汇点为 $T$。

将点之间的费用设为 $0$，流量为 $INF$。

将每个点拆点为 $x$ 和 $x'$，$x \rightarrow x'$，费用为 $1$，流量为 $INF$，这样子就把点之间的费用转化到了拆点上。

然后再从 $x'$ 连向四周，费用为 $0$，流量为 $INF$。

对于有人的地方，$S \rightarrow x'$，流量为 $1$，费用为 $0$。

对于有房子的地方，$x' \rightarrow T$，流量为 $1$，费用为 $0$。

我们通过拆点的方式，将边权进行转化，从而让图的建模方式更清晰。

# 代码实现
::::info[代码实现]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int MN=110;
const int INF=0x3f3f3f3f;
int n,m,S,T,dis[MN*MN*2],vis[MN*MN*2],dx[4]={0,0,-1,1},dy[4]={-1,1,0,0},costs;
struct Node{int y,k,id,cost;};
vector<Node> v[MN*MN*2];

void add(int a,int b,int k,int cost){
    int sza=v[a].size(),szb=v[b].size();
    v[a].push_back({b,k,szb,cost});
    v[b].push_back({a,0,sza,-cost});
}

int askid(int x,int y){
    return (x-1)*m+y;
}

bool spfa(){
    queue<int> q;
    memset(dis,0x3f,sizeof(dis));
    dis[S]=0;
    q.push(S);
    vis[S]=true;

    while(!q.empty()){
        int x=q.front();
        q.pop();

        vis[x]=false;

        for(int i=0;i<v[x].size();i++){
            int y=v[x][i].y;
            int cost=v[x][i].cost;
            int k=v[x][i].k;

            if(dis[y]>dis[x]+cost && k){
                dis[y]=dis[x]+cost;

                if(!vis[y]){
                    q.push(y);
                    vis[y]=true;
                }
            }
        }
    }

    return dis[T]!=INF;
}

int dfs(int x,int ans){
    if(x==T) return ans;
    vis[x]=true;

    for(int i=0;i<v[x].size();i++){
        int y=v[x][i].y;
        int k=v[x][i].k;
        int id=v[x][i].id;
        int cost=v[x][i].cost;

        if(dis[y]==dis[x]+cost && k && !vis[y]){
            int tmp=dfs(y,min(ans,k));
            if(tmp){
                v[x][i].k-=tmp;
                v[y][id].k+=tmp;
                vis[x]=false;
                costs+=cost*tmp;
                return tmp;
            }else dis[y]=INF;
        }
    }
    vis[x]=false;
    return 0;
}

void dinic(){
    while(spfa()) while(dfs(S,INF));
}

void work(){
    for(int i=1;i<MN*MN*2;i++) v[i].clear();
    S=0,T=askid(n,m)*2+1;
    costs=0;

    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            char tmp;
            cin>>tmp;

            add(askid(i,j),askid(n,m)+askid(i,j),INF,1); //id到id+n

            for(int k=0;k<4;k++){ //id+n到四周
                int x=i+dx[k],y=j+dy[k];
                
                if(x<1 || x>n || y<1 || y>m) continue;//跳过不合法

                add(askid(n,m)+askid(i,j),askid(x,y),INF,0);
            }

            if(tmp=='m') add(S,askid(n,m)+askid(i,j),1,0);
            else if(tmp=='H') add(askid(n,m)+askid(i,j),T,1,0);
        }
    }

    dinic();

    cout<<costs<<"\n";
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    while(cin>>n && cin>>m && n!=0 && m!=0) work();

    return 0;
}
```

::::
