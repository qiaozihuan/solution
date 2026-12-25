[题目传送门](https://www.luogu.com.cn/problem/P10938)

题意：给出一个有向无环图，你需要选出若干个点，使它们不能两两到达，你需要使选择的点最多。

比较熟悉的人可以一眼发现需要求的是最长反链，但其实就算不知道反链是什么也是没关系的。其实个人感性理解可以理解出就是选择尽量少的可以覆盖所有点的路径，然后每个路径上选择一点，所以相等。但这显然是没有逻辑的，我们需要证明一下。

### 最小不交链覆盖

这是什么东西呢，其实就是指在有向无环图中，用最少的不可以相交的简单路径覆盖图中的所有点。\
一下子没什么思路，但我们发现每个点能且仅能被经过 1 次，那我们考虑转化成匹配问题，也就是每个点必须且仅能连一次前继与一次后驱，把左右分开，发现变成了二分图，起初存在 $n$ 个不相连的路径，每进行一次匹配可视为合并两条路径，所以最小不交链覆盖等于 $n$ 减最大匹配数。

### 最小可交链覆盖

意思很好理解，就是把上面的定义改成可交。\
思考改变了什么，我们发现变成二分图后每次连边不一定只能按原来的连边走。因为可以重复经过，所以比如此时已有路径 $1\to 2\to 3$，我们需要 $4\to 3\to 5$，虽然 3 被占用了，但是我们仍能从 4 直接到 5，所以我们需要传递闭包维护联通性。

### 最大反链

以下是本题所用知识，最长反链指在有向无环图中，选择最多的点，使它们两两不相通。

首先容易发现最大反链长度一定小于等于最小可交链覆盖，证明是设最小可交链覆盖为 $k$，那么我选择的点数一旦超过 $k$ 则必然有两个点在同一路径上。\
再证明最大反链长度一定大于等于最小可交链覆盖。同样设最小可交链覆盖为 $k$，那这个二分图的最大独立集为 $2 \times n-(n-k)=n+k$。所以最大反链长度一定大于等于 $n+k-n=k$。\
综上，最大反链长度一定等于最小可交链覆盖。

笔者自认为这个方式比较好理解，感兴趣的可以研究更为广泛的 [Dilworth 定理](https://oi-wiki.org/math/order-theory/#dilworth-%E5%AE%9A%E7%90%86%E4%B8%8E-mirsky-%E5%AE%9A%E7%90%86)。

### Ac Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5,inf=1e18;
int idx=1,e[N],w[N],ne[N],h[N],dep[N],s,t,now[N],vis[505][505],n,m,E;


inline int read(){
    int a=1,b=0;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-') a=-a;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        b=(b<<1)+(b<<3)+(ch^48);
        ch=getchar();
    }
    return a*b;
}



inline void add(int a,int b,int c){
    e[++idx]=b;
    w[idx]=c;
    ne[idx]=h[a];
    h[a]=idx;
    e[++idx]=a;
    w[idx]=0;
    ne[idx]=h[b];
    h[b]=idx;
}

inline int bfs(){
    queue<int>q;
    for(int i=0;i<=n+n+2;i++){
        dep[i]=inf;
    }
    q.push(s);
    dep[s]=0;
    now[s]=h[s];
    while(!q.empty()){
        int u=q.front();
        q.pop();
        for(int i=h[u];i;i=ne[i]){
            int v=e[i];
            if(w[i]&&dep[v]==inf){
                now[v]=h[v];
                dep[v]=dep[u]+1;
                q.push(v);
                if(v==t) return 1;
            }
        }
    }
    return 0;
}
inline int dfs(int u,int flow){
    if(u==t) return flow;
    int res=0,k;
    for(int i=now[u];i;i=ne[i]){
        int v=e[i];
        now[u]=i;
        if(w[i]&&dep[v]==dep[u]+1){
            k=dfs(v,min(flow,w[i]));
            if(!k) dep[v]=inf;
            w[i]-=k;
            w[i^1]+=k;
            res+=k;
            flow-=k;
        }
    }
    return res;
}



signed main(){
    n=read(),m=read();
    s=0,t=n*2+1;
    for(int i=1;i<=m;i++){
        int u=read(),v=read();
        vis[u][v]=1;
    }
    for(int k=1;k<=n;k++){
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                vis[i][j]|=(vis[i][k]&vis[k][j]);
            }
        }
    }
    for(int i=1;i<=n;i++){
        add(s,i,1);
        add(i+n,t,1);
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(vis[i][j]) add(i,j+n,1);
        }
    }
    int ans=0;
    while(bfs()){
        ans+=dfs(s,inf);
    }
    cout<<n-ans<<endl;
    return 0;
}
```
