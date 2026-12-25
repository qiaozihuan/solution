:::::info[Hint 1]
什么样的图是无解的？
::::success[Answer]
有环的图。将环翻转后，任意询问答案不变。也即，有解的图一定是一个 DAG。
::::
:::::

:::::info[Hint 2]
初始时，你能够分辨出哪些具有某些性质点？
::::success[Answer]
出度为 $0$ 的点。将该点设为 $1$ 后与全 $0$ 的数组比较，若 $1 \to 0$ 边数仍为 $0$ 则该点出度为 $0$。
::::
:::::

:::::info[Hint 3]
你初始分辨出的点提示你应该如何找出所有的边？
::::success[Answer]
考虑拓扑排序。试想最终做法形如：维护一个点集 $S$，表示该点的所有出边均已被找到的点集，初始为出度为 $0$ 的点的点集。每次花费一定询问次数找出一条边 $u \to v$，其中 $u \not \in S$ 且 $v \in S$。然后判断 $v$ 的出边是否已经全部被找到，若是，则将 $v$ 加入 $S$。
::::
:::::

:::::info[Hint 4]
为了实现 Hint 3 中的做法，你应该实现哪两种操作？如何实现？
::::success[Answer]
在拓扑排序过程中，你需要进行下面两个操作：

1. 判断一条边 $u \to v$ 是否存在，其中 $u \not \in S$ 且 $v \in S$。

2. 判断点 $u$ 的出边是否已全部被找到。

对于操作 1，考虑在第一个方案中同时将 $u,v$ 设为 $1$，第二个方案中仅将 $u$ 设为 $1$。同时为了排除 $v$ 的出边的影响，将除 $v$ 以外 $v$ 的可达点在两个方案中全部设为 $1$。询问一次即可得到答案。

对于操作 2，考虑在拓扑排序时维护所有已加入的边，然后根据这张图找出 $u$ 的所有可达点并设为 $1$，将其与全 $0$ 方案比较。若相同说明已全部找出，否则说明还有未找出的边。
::::
:::::

::::::info[Hint 5]
直接实现上述做法，询问次数是多少？
:::::success[Answer]
每个点作为 $S$ 中的点进行找边时均会贡献 $N$ 次询问，总询问次数是 $N^2$ 级别的。能够获得 $54$ 分。
::::success[$54$ 分代码]
```cpp
int n,m;
bitset<maxn> vis,flg;
vector<int> g[maxn];
void ans(int u,int v){
    g[u].pb(v),answer(u,v);
}
bool chk(int u){
    vector<int> v1(n,0),v2(n,0);
    queue<int> q;
    q.push(u),v2[u]=1;
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int v:g[u]){
            if(!v2[v]) v2[v]=1,q.push(v);
        }
    }
    return (!query(v1,v2));
}
bool solve(int N,int M){
    queue<int> q;
    n=N,m=M;
    for(int i=0;i<n;i++) vis[i]=0,g[i].clear();
    for(int i=0;i<n;i++){
        vector<int> vec(n,0),tmp(n,0);
        vec[i]=1;
        if(!query(vec,tmp)) q.push(i),vis[i]=1;
    }
    vector<int> vec(n,0),tmp(n,0);
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int i=0;i<n;i++) vec[i]=tmp[i]=vis[i];
        for(int i=0;i<n;i++){
            if(vis[i]) continue;
            vec[i]=tmp[i]=1,vec[u]=0;
            if(query(vec,tmp)==-1){
                ans(i,u);
                if(chk(i)) vis[i]=1,q.push(i);
            }
            vec[i]=tmp[i]=0,vec[u]=1;
        }
    }
    for(int i=0;i<n;i++) if(!vis[i]) return 0;
    return 1;
}
```
::::
:::::
::::::

:::::info[Hint 6]
如何优化？
::::success[Answer]
考虑每次在 $U \backslash S$ 上二分，现在我们需要查询点集 $T$ 到一点 $u \in S$ 是否有边，方法是类似的。

询问次数呢？

考虑每条边在二分时至多被查询到 $\log N$ 次，一个点每被加入一条边才会 check 一次，因此总的询问次数是 $M \log N$ 级别的，可以通过。
::::
:::::

::::success[code]
```cpp
int n,m;
bitset<maxn> vis,flg;
vector<int> g[maxn];
void ans(int u,int v){
    g[u].pb(v),answer(u,v);
}
bool chk(int u){
    vector<int> v1(n,0),v2(n,0);
    queue<int> q;
    q.push(u),v2[u]=1;
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int v:g[u]){
            if(!v2[v]) v2[v]=1,q.push(v);
        }
    }
    return (!query(v1,v2));
}
bool chk(vector<int> S,int u){
    vector<int> v1(n,0),v2(n,0);
    queue<int> q;
    q.push(u),v2[u]=1;
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int v:g[u]){
            if(!v2[v]) v1[v]=v2[v]=1,q.push(v);
        }
    }
    for(int x:S) v1[x]=v2[x]=1;
    return (query(v1,v2)==-1);
}
bool solve(int N,int M){
    queue<int> q;
    n=N,m=M;
    for(int i=0;i<n;i++) vis[i]=0,g[i].clear();
    for(int i=0;i<n;i++){
        vector<int> vec(n,0),tmp(n,0);
        vec[i]=1;
        if(!query(vec,tmp)) q.push(i),vis[i]=1;
    }
    while(q.size()){
        int u=q.front();
        q.pop();
        vector<int> vec;
        for(int i=0;i<n;i++) if(!vis[i]) vec.pb(i);
        int sz=vec.size(),lst=-1;
        while(lst<sz-1){
            int l=lst+1,r=sz-1,mid=0,p=sz;
            while(l<=r){
                mid=(l+r)>>1;
                vector<int> tmp;
                for(int i=lst+1;i<=mid;i++) tmp.pb(vec[i]);
                if(chk(tmp,u)) p=mid,r=mid-1;
                else l=mid+1;
            }
            if(p<sz){
                ans(vec[p],u);
                if(chk(vec[p])) vis[vec[p]]=1,q.push(vec[p]);
            }
            lst=p;
        }
    }
    for(int i=0;i<n;i++) if(!vis[i]) return 0;
    return 1;
}
```
