前言：什么叫这道题唯一一个题解是 AI？？？
### Part 1 题意转化
有两个人 Alice，Bob，两人的起点分别是 $a,b$ 然后分别要去 $c,d$，要求 Alice 一定在 Bob 左侧，对于每次行走：Alice 只能向右或者使用跳板；Bob 只能向左右或者使用跳板，求是否可以达成目标。

### Part 2 思路分析
判定性问题可以从怎么达成的入手，考虑两个人行走的过程，不难注意到若可以达成，维护 Alice 在位置 $i$，Bob 在位置 $i+1$ 一定是一组合法解，考虑证明，我们可以使用反证法：
> 假设：若可以达成，维护 Alice 在位置 $i$，Bob 在位置 $i+1$ 一定不是一组合法解
>
> 那么调整每次的位置，Alice 的位置向左移（也就是 Alice 少走一步）也一定不是一组合法解；
> 
> 循环下去，不难发现最后的方案等价于把 Alice 放在最左，先动 Bob，再归位 Alice，根据“可达成”这一条件，说明这个方案是合法的，但是假设其不合法，矛盾；
>
> 故原命题成立

有了这个性质我们就可以维护 Alice 在位置 $i$，Bob 在位置 $i+1$ 的状态，然后考虑连通性的问题。

先考虑暴力解法，如果 Alice 可以跳到 $x$，那么他就可以到 $[x,i]$ 中的所有点，同理如果 Bob 可以跳到 $y$，那么他就可以到 $[i,y-1]$ 中的所有点，暴力建图。

此时图中一定可以拆分成两个类似于一些环通过一些边连成的链，不难想到缩点，记录每个强连通分量内的最大，最小编号，这样就可以找到每个点可以向左向右到达的最远节点了，最后判断区间即可。

这一步是 $O(n^2+qn)$ 的，考虑优化，思考瓶颈在哪里，显然是建图以及查询的复杂度过高，观察建图方式是一个点连一个区间，考虑线段树优化建图，而第二个查询是 RMQ 问题，ST 表解决即可，最后时间复杂度是 $O(n\log n+q\log n)$。

~~为防止有些人说我 AI，就直接放代码了~~：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2e6+10,mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
int n,m;
pair<int,int>a[maxn];
int l[maxn],r[maxn];
struct Sgt_node{
    int n,base,cnt;
    vector<pair<int,int>>g;
    Sgt_node(int n=0){init(n);}
    void init(int N){
        n=N;
        if(n<=0){
            base=1,cnt=0;g.clear();
            return;
        }
        base=1;
        while(base<n)base<<=1;
        cnt=(base<<1)-1;
        g.clear();
        build(1,1,base);
    }
    int Get(int i){return base+i-1;}
    void build(int u,int l,int r){
        if(l==r)return;
        int mid=(l+r)>>1;
        g.push_back({u,u<<1});
        g.push_back({u,u<<1|1});
        build(u<<1,l,mid);
        build(u<<1|1,mid+1,r);
    }
    void add(int u,int ql,int qr){
        if(ql>qr)return;
        update(u,ql,qr,1,1,base);
    }
    void update(int u,int ql,int qr,int node,int l,int r){
        if(ql<=l&&qr>=r){
            g.push_back({u,node});
            return;
        }
        int mid=(l+r)>>1;
        if(ql<=mid)update(u,ql,qr,node<<1,l,mid);
        if(qr>mid)update(u,ql,qr,node<<1|1,mid+1,r);
    }
}sgt;
int low[maxn],dfn[maxn],vis[maxn],scc[maxn];
int cnt2=0,sccCnt=0;
vector<int>adj[maxn];
stack<int>st;

void tarjan(int u){
    dfn[u]=low[u]=++cnt2;
    st.push(u);
    vis[u]=1;
    for(auto v:adj[u]){
        if(!dfn[v]){
            tarjan(v);
            low[u]=min(low[u],low[v]);
        }else if(vis[v]){
            low[u]=min(low[u],dfn[v]);
        }
    }
    if(low[u]==dfn[u]){
        sccCnt++;
        int x;
        do{
            x=st.top();
            st.pop();
            vis[x]=0;
            scc[x]=sccCnt;
        }while(x!=u);
    }
}

int l1[maxn],r1[maxn],l2[maxn],r2[maxn];
int st1[25][maxn],st2[25][maxn],Log[maxn];

void buildST(){
    if(n<=1)return;
    Log[0]=Log[1]=0;
    for(int i=2;i<=n;i++)Log[i]=Log[i>>1]+1;
    int k=Log[n-1]+1;
    for(int i=1;i<n;i++){
        st1[0][i]=l2[i];
        st2[0][i]=r2[i];
    }
    for(int j=1;j<k;j++){
        for(int i=1;i+(1<<j)-1<n;i++){
            st1[j][i]=min(st1[j-1][i],st1[j-1][i+(1<<(j-1))]);
            st2[j][i]=max(st2[j-1][i],st2[j-1][i+(1<<(j-1))]);
        }
    }
}

pair<int,int> query(int l,int r){
    if(l>r)return {inf,0};
    int k=Log[r-l+1];
    int ans1=min(st1[k][l],st1[k][r-(1<<k)+1]);
    int ans2=max(st2[k][l],st2[k][r-(1<<k)+1]);
    return {ans1,ans2};
}

void init(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        l1[i]=inf;r1[i]=0;
        l2[i]=inf;r2[i]=0;
        l[i]=r[i]=0;
    }
    for(int i=1;i<n;i++)l[i]=r[i]=i;
    for(int i=1,u,v;i<=m;i++){
        cin>>u>>v;
        a[i]={u,v};
        if(v<u&&u<n)l[u]=min(l[u],v);
        if(v>u&&u>1)r[u-1]=max(r[u-1],v-1);
    }
    
    sgt.init(n-1);
    for(int i=1;i<n;i++){
        int x=sgt.Get(i);
        sgt.add(x,l[i],r[i]);
    }
    
    int N=sgt.cnt;
    for(int i=1;i<=N;i++){
        adj[i].clear();
        dfn[i]=low[i]=vis[i]=scc[i]=0;
    }
    
    for(auto [u,v]:sgt.g){
        adj[u].push_back(v);
    }
    cnt2=0;sccCnt=0;
    for(int i=1;i<=N;i++){
        if(!dfn[i]){
            tarjan(i);
        }
    }
    for(int i=1;i<=sccCnt;i++){
        l1[i]=inf;
        r1[i]=0;
    }
    for(int i=1;i<n;i++){
        int id=scc[sgt.Get(i)];
        l1[id]=min(l1[id],i);
        r1[id]=max(r1[id],i);
    } 
    vector<vector<int>> scc_adj(sccCnt+1);
    for(int u=1;u<=N;u++){
        for(int v:adj[u]){
            if(scc[u]!=scc[v]){
                scc_adj[scc[u]].push_back(scc[v]);
            }
        }
    } 
    for(int id=sccCnt;id>=1;id--){
        for(int v:scc_adj[id]){
            l1[id]=min(l1[id],l1[v]);
            r1[id]=max(r1[id],r1[v]);
        }
    }
    
    for(int i=1;i<n;i++){
        int id=scc[sgt.Get(i)];
        l2[i]=l1[id];
        r2[i]=r1[id];
    }
    buildST();
}

void solve(){
    int f1,f2,s1,s2;
    cin>>f1>>f2>>s1>>s2;
    if(f2-f1<=0){
        if(f1==s1&&f2==s2)cout<<"YES\n";
        else cout<<"NO\n";
        return;
    }
    auto [L,R]=query(f1,f2-1);
    if(L<=s1&&s2-1<=R)cout<<"YES\n";
    else cout<<"NO\n";
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    init();
    int T;
    cin>>T;
    while(T--)solve();
    return 0;
}
```
