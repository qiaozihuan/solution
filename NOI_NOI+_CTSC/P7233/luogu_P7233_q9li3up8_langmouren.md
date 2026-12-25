# 网络流
这是一道**最大闭包**的题目。

## 最大闭包介绍

对于一个有向图 $G=(V,E)$，每个节点 $x$ 有一个权值 $w(x)$。

一个点集 $C \in V$ 被称为**闭包**，当且仅当：

- 对于所有 $u \in C$，如果有 $u \rightarrow v \in E$，则 $v \in C$。

通俗的讲，闭包内的一个节点 $u$ 如果有指向点 $v$ 的边，那么 $v$ 也在闭包内。

**最大闭包**指的是在所有闭包中，闭包内权值之和最大的那个闭包。

## 如何解决

解决最大闭包问题，我们可以使用网络流，具体建图方式如下：

- 建立一个源点 $S$ 和一个汇点 $T$，记录一个变量 $sum$。
- 如果 $w(x) \geq 0$，则连接 $S \rightarrow x$，容量为 $w(x)$，让 $sum$ 增加 $w(x)$。
- 如果 $w(x)<0$，则连接 $x \rightarrow T$，容量为 $-w(x)$。
- 如果原图存在一条边 $x \rightarrow y$，连接 $x \rightarrow y$，权值为 $INF$。

对这个网络计算最大流 $k$，则原图中最大闭包的权值为 $sum-k$。

可以注意到，这道题的本质就是让我们求出最大闭包的权值。

## 代码
::::info[代码实现]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int MN=510;
const int INF=0x3f3f3f3f;
int n,S,T,cur[MN],dep[MN],ans;
struct Dat{int x,y,r,s;}dat[MN];
struct Node{int y,k,id;};
vector<Node> v[MN];

int askrange(int a,int b){
    int x=dat[a].x-dat[b].x;
    int y=dat[a].y-dat[b].y;
    return x*x+y*y;
}

void add(int a,int b,int k){
    int sza=v[a].size(),szb=v[b].size();
    v[a].push_back({b,k,szb});
    v[b].push_back({a,0,sza});
}

bool bfs(){
    queue<int> q;
    memset(dep,-1,sizeof(dep));
    dep[S]=0;
    q.push(S);

    while(!q.empty()){
        int x=q.front();
        q.pop();

        for(int i=0;i<v[x].size();i++){
            int y=v[x][i].y;
            int k=v[x][i].k;

            if(dep[y]==-1 && k){
                dep[y]=dep[x]+1;

                q.push(y);
            }
        }
    }
    memset(cur,0,sizeof(cur));
    return dep[T]!=-1;
}

int dfs(int x,int ans){
    if(x==T) return ans;

    for(int &i=cur[x];i<v[x].size();i++){
        int y=v[x][i].y;
        int k=v[x][i].k;
        int id=v[x][i].id;

        if(dep[y]==dep[x]+1 && k){
            int tmp=dfs(y,min(ans,k));
            if(tmp){
                v[x][i].k-=tmp;
                v[y][id].k+=tmp;
                return tmp;
            }else dep[y]=-1;
        }
    }
    return 0;
}

int dinic(){
    int ans=0,tmp;
    while(bfs()) while(tmp=dfs(S,INF)) ans+=tmp;
    return ans;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    
    cin>>n;

    for(int i=1;i<=n;i++) cin>>dat[i].x>>dat[i].y>>dat[i].r>>dat[i].s;

    S=0,T=n+1;

    for(int i=1;i<=n;i++){
        if(dat[i].s>=0) add(S,i,dat[i].s),ans+=dat[i].s;
        else add(i,T,-dat[i].s);

        for(int j=1;j<=n;j++){
            if(i==j) continue;

            int range=askrange(i,j);//两者距离的平方

            if(range>dat[i].r*dat[i].r) continue;

            add(i,j,INF);
        }
    }

    cout<<ans-dinic();

    return 0;
}
```

::::
