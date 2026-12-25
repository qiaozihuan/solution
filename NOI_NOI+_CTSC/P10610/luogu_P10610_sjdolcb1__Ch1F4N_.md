好题。

首先有个爆搜思路，你直接去搜索 dfs 序上第 $i$ 个是哪个结点。

你发现你在爆搜的过程中搜到的一些信息可以重复利用，例如如果第 $i$ 个位置放结点 $u$ 合法，实际上说明了 $[i,i+sz_u-1]$ 可以将 $u$ 的整个子树填进去。

于是设计状态 $dp_{i,j}$ 表示 dfs 序上 $[i,i+sz_j-1]$ 是否能放进 $j$ 的子树，转移考虑将 $j$ 的 $d$ 个儿子与 dfs 序为 $i$ 的点的 $d$ 个儿子的 dfs 序做匹配。

怎么判断能否匹配首先要考虑能不能把 $w$ 提升为对应的 $c$，考虑操作边的过程，你发现一个点 $w$ 加上的值要么是父亲的 $w$ 要么是父亲的 $c$ 要么是 $0$，并且这三种随意指定都可以构造出解，只需要先处理加上父亲的 $w$ 的边，注意这里要从下往上处理，再从上往下处理加上父亲 $c$ 的边即可。

所以儿子 $v$ 可以匹配上 dfs 序为 $k$ 的点当且仅当 $dp_{k,v}=1$ 且 $w_v=c_k$ 或者 $w_v+w_j=c_k$ 或者 $w_v+c_i=c_k$。得到能否匹配的关系后去跑二分图最大匹配看看是否存在完美匹配就可以知道 $dp_{i,j}$ 的值，全部做完后可以简单构造出 dfs 序方案，操作方案的构造上文也讲过了。

下面讲下时间复杂度分析，设 $d_i$ 表示树的第 $i$ 层的结点个数，$deg_i$ 表示第 $i$ 层的点的儿子数，考虑第 $i$ 层的 dp 状态有 $d_i^2$ 个，因为 dfs 序上每个点深度是确定的，然后第 $i$ 层每个状态做二分图最大匹配的过程中边数是 $deg_u^2$，点数是 $deg_u$，所以 dinic 跑二分图匹配复杂度就是 $O(deg_u^2 \times \sqrt{deg_u})$，总复杂度就是 $O(\sum_u d_u^2 \times deg_u^2 \times \sqrt{deg_u})$，注意到 $d_u \times deg_u = d_{u+1}$，所以复杂度为 $O(\sum_u d_{u+1}^2 \times \sqrt{deg_u}) \leq O(n^{2.5})$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 4e3+114;
vector<int> E[maxn];
int head[maxn],now[maxn],nxt[maxn*maxn<<1],to[maxn*maxn<<1],w[maxn*maxn<<1];
int dis[maxn];
int n;
int tot=1;
int s,t;
int cnt;
void add(int u,int v,int C){
    tot++;
    nxt[tot]=head[u];
    w[tot]=C;
    to[tot]=v;
    head[u]=tot;
    tot++;
    nxt[tot]=head[v];
    w[tot]=0;
    to[tot]=u;
    head[v]=tot;
}
bool BFS(){
    queue<int> q;
    for(int i=1;i<=cnt;i++) dis[i]=0;
    dis[s]=1;
    q.push(s);
    while(q.size()>0){
        int u=q.front();
        q.pop();
        now[u]=head[u];
        for(int i=head[u];i;i=nxt[i]){
            int v=to[i];
            if(dis[v]==0&&w[i]!=0){
                dis[v]=dis[u]+1;
                q.push(v);
            }
        }
    }
    return dis[t]!=0;
}
int dinic(int u,int C){
    if(u==t) return C;
    int res=C;
    for(int i=now[u];i;i=nxt[i]){
        int v=to[i];
        now[u]=i;
        if(dis[v]==dis[u]+1&&w[i]>0){
            int flow=min(C,w[i]);
            int del=dinic(v,flow);
            w[i]-=del;
            w[i^1]+=del;
            C-=del;
            if(C==0) return res;
        }
    }
    return res-C;
}
void clear(){
    for(int i=1;i<=cnt;i++) head[i]=dis[i]=now[i]=0;
    for(int i=1;i<=tot;i++) nxt[i]=to[i]=w[i]=0;
    tot=1;
}
int fa[maxn],sz[maxn];
long long c[maxn];
long long weight[maxn];
int dp[maxn][maxn],vis[maxn][maxn];
void dfs(int now,int u){
    if(vis[now][u]==1) return ;
    vis[now][u]=1;
    if(E[u].size()==0){
        dp[now][u]=1;
        return ;
    }
    vector< pair<int,int> > edge;
    for(int p=0;p<E[u].size();p++){
        int v=E[u][p];
        for(int i=now+1,j=0;j<E[u].size();i+=sz[v],j++){
            dfs(i,v);
            if(dp[i][v]==1&&(c[i]==weight[v]||c[i]==weight[v]+weight[u]||c[i]==weight[v]+c[now])) edge.push_back(make_pair(p+1,j+1+E[u].size())); 
        }
    }
    s=2*E[u].size()+1,t=2*E[u].size()+2;
    cnt=t;      
    for(pair<int,int> now:edge) add(now.first,now.second,1);
    for(int i=1;i<=E[u].size();i++) add(s,i,1),add(i+E[u].size(),t,1);
    int ans=0;
    while(BFS()==true) ans+=dinic(s,E[u].size());
    clear();
    if(ans==E[u].size()){
        dp[now][u]=1;
    }
    return ;
}
vector<int> p;
vector<int> opt[2];
int ty[maxn];
void build1(int now,int u){
    p.push_back(u);
    if(E[u].size()==0) return ;
    s=2*E[u].size()+1,t=2*E[u].size()+2;
    cnt=t;
    for(int p=0;p<E[u].size();p++){
        int v=E[u][p];
        for(int i=now+1,j=0;j<E[u].size();i+=sz[v],j++){
            if(dp[i][v]==1&&(c[i]==weight[v]||c[i]==weight[v]+weight[u]||c[i]==weight[v]+c[now])) add(p+1,j+1+E[u].size(),1); 
        }
    }
    for(int i=1;i<=E[u].size();i++) add(s,i,1),add(i+E[u].size(),t,1);
    int ans=0;
    while(BFS()==true) ans+=dinic(s,E[u].size());
    vector<int> vec;
    for(int v=E[u].size()+1;v<=2*E[u].size();v++){
        for(int i=head[v];i;i=nxt[i]){
            if(w[i]==1&&to[i]!=t){
                vec.push_back(E[u][to[i]-1]);
            }
        }
    }
    clear();
    int v=E[u].size()+1;
    for(int son:vec){
        if(c[now+1+(v-E[u].size()-1)*sz[son]]==weight[son]) ty[son]=-1;
        else if(c[now+1+(v-E[u].size()-1)*sz[son]]==weight[son]+weight[u]) ty[son]=0;
        else ty[son]=1;
        build1(now+1+(v-E[u].size()-1)*sz[son],son);        
        v++;
    }
}
void build2(int u){
    for(int v:E[u]){
        build2(v);
        if(ty[v]==0) opt[0].push_back(v);
    }
}
void build3(int u){
    for(int v:E[u]){
        if(ty[v]==1) opt[1].push_back(v);
        build3(v);
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>fa[i]>>weight[i];
        if(i>1) E[fa[i]].push_back(i);
        sz[i]=1;
    }
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=n;i>=2;i--) sz[fa[i]]+=sz[i];
    dfs(1,1);
    build1(1,1);
    build2(1);
    build3(1);
    cout<<opt[0].size()+opt[1].size()<<'\n';
    for(int x:opt[0]) cout<<x<<' ';
    for(int x:opt[1]) cout<<x<<" ";
    cout<<'\n';
    for(int x:p) cout<<x<<" ";
    return 0;
}
```
