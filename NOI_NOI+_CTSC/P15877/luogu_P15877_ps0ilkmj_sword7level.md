### 题意：
给定一个 $n$ 个节点基环树，给定 $k$ 个点对，要求求出保证每个点对间联通的情况下，删掉最多的边权，剩下的边的权值和。
### 题目分析：
首先，基环树有且只有一个环，若两点不经过环它们的路径是唯一的，它们路径上的边一定要选，我们可以先将这种一定要选的边算进去，最后再考虑环。首先我们可以用双连通分量求出环，然后对于每个环上的点统计它子树内的点。如果点对上的两个点在同一个环上的点的子树内那么它们路径上的所有边都要选。否则一定要选的就是这个环上的点到点对中的每个点路径上的边。我们可以先树上差分统计一下即可。

考虑要经过环上的点对，我们对环上每一条边标号，在环上考虑是不好做的，我们考虑把它看成一条链考虑，点对对应的是一段区间，环上有两条路径，我们要把它变成一条路径就断掉一条边。我们枚举断的这条边，包含这条边的区间就变成这段区间的补集，我们求这个最小权值，从左到右扫描线，线段树维护一下即可。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lc p<<1
#define rc p<<1|1
const int N=1e5+10;
const ll INF=1e18;
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}     
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int n,k;
vector<pair<int,ll>> g[N];
int dfn[N],low[N],scc[N],siz[N],cnt=0,scccnt=0;
stack<int> stk;
inline void tarjan(int now,int fa){
    stk.push(now);
    dfn[now]=low[now]=++cnt;
    int t=0;
    for(auto e:g[now]){
        int to=e.first;
        if(to==fa){
            t++;
            if(t==1) continue;
        } 
        if(!dfn[to]){
            tarjan(to,now);
            low[now]=min(low[now],low[to]);
        }else low[now]=min(low[now],dfn[to]);
    }
    if(low[now]==dfn[now]){
        scccnt++;
        while(!stk.empty() && stk.top()!=now){
            scc[stk.top()]=scccnt;
            siz[scccnt]++;
            stk.pop();
        }
        scc[stk.top()]=scccnt;
        siz[scccnt]++;
        stk.pop();
    }
}
int u[N],v[N],w[N],a[N],b[N],belong[N];
ll val[N];
struct Edge{
    int u,v,w;
};
vector<Edge> del;
bool vis[N],iscir[N];
queue<int> q;
int dep[N],st[N][25],cha[N];
inline void dfs(int now,int fa){
    dep[now]=dep[fa]+1;
    st[now][0]=fa;
    for(int i=1;i<=20;i++) st[now][i]=st[st[now][i-1]][i-1];
    for(auto e:g[now]){
        int to=e.first;
        if(to==fa || iscir[to]) continue;
        dfs(to,now);
    }
}
inline int find(int a,int b){
    if(dep[a]<dep[b]) swap(a,b);
    for(int i=20;i>=0;i--){
        if(dep[st[a][i]]>=dep[b]) a=st[a][i];
    }
    if(a==b) return a;
    for(int i=20;i>=0;i--){
        if(st[a][i]!=st[b][i]){
            a=st[a][i];
            b=st[b][i];
        }
    }
    return st[a][0];
}
inline void getval(int now,int fa){
    for(auto e:g[now]){
        int to=e.first;
        if(to==fa || iscir[to]) continue;
        getval(to,now);
        cha[now]+=cha[to];
    }
}
struct node{
    int l,r;
    ll sum,cnt;
}tree[N*4];
ll sum[N],edgeval[N];
int id[N];
inline void push_up(int p){
    if(tree[p].cnt) tree[p].sum=sum[tree[p].r]-sum[tree[p].l-1];
    else if(tree[p].l==tree[p].r) tree[p].sum=0;
    else tree[p].sum=tree[lc].sum+tree[rc].sum;
}
inline void build(int p,int l,int r){
    tree[p]={l,r,0,0};
    if(l==r) return;
    int mid=(l+r)>>1;
    build(lc,l,mid);
    build(rc,mid+1,r);
    push_up(p);
}
inline void update(int p,int l,int r,int k){
    if(l<=tree[p].l && tree[p].r<=r){
        tree[p].cnt+=k;
        push_up(p);
        return;
    }
    if(tree[lc].r>=l) update(lc,l,r,k);
    if(tree[rc].l<=r) update(rc,l,r,k);
    push_up(p);
}
int L[N],R[N];
struct OP{
    int type,id;
};
vector<OP> line[N];
signed main(){
    cin.tie(0);cout.tie(0);
    n=read();k=read();
    for(int i=1;i<=n;i++){
        u[i]=read();v[i]=read();w[i]=read();
        g[u[i]].push_back({v[i],w[i]});
        g[v[i]].push_back({u[i],w[i]});
    }
    for(int i=1;i<=n;i++) if(!dfn[i]) tarjan(i,0);
    int cirscc=0;
    for(int i=1;i<=scccnt;i++) if(siz[i]>1){cirscc=i;break;}
    for(int i=1;i<=n;i++){
        if(scc[u[i]]==cirscc && scc[v[i]]==cirscc) del.push_back({u[i],v[i],w[i]});
    }
    int st=0;
    for(int i=1;i<=n;i++) if(scc[i]==cirscc) vis[i]=iscir[i]=1,st=i;
    for(int i=1;i<=n;i++){
        if(iscir[i]){
            q.push(i);
            belong[i]=i;
            val[i]=0;
            while(!q.empty()){
                int now=q.front();
                q.pop();
                for(auto e:g[now]){
                    int to=e.first;ll w=e.second;
                    if(vis[to]) continue;
                    val[to]=w;
                    vis[to]=1;belong[to]=i;
                    q.push(to);
                }
            }
            dep[i]=0;
            dfs(i,0);
        }
    }
    //for(int i=1;i<=n;i++) cout<<dep[i]<<'\n';
    //for(int i=1;i<=n;i++) cout<<belong[i]<<'\n';
    for(int i=1;i<=k;i++){
        a[i]=read();b[i]=read();
        if(belong[a[i]]==belong[b[i]]){
            int lca=find(a[i],b[i]);
            cha[a[i]]++;cha[b[i]]++;cha[lca]-=2;
        }else{
            cha[a[i]]++;cha[b[i]]++;
            cha[belong[a[i]]]--;cha[belong[b[i]]]--;
        }
    }
    for(int i=1;i<=n;i++){
        if(iscir[i]) getval(i,0);
    }
    ll ans=0;
    for(int i=1;i<=n;i++) if(cha[i]) ans+=val[i];
    int now=st,cnt=1,idx=0,la=0;
    while(cnt<=1){
        id[now]=++idx;
        for(auto e:g[now]){
            int to=e.first;ll w=e.second;
            if(to==la || !iscir[to]) continue;
            edgeval[idx]=w;
            la=now;
            now=to;
            break;
        }
        if(now==st) cnt++;
    }
    for(int i=1;i<=idx;i++) sum[i]=sum[i-1]+edgeval[i];
    build(1,1,idx);
    for(int i=1;i<=k;i++){
        int b1=belong[a[i]],b2=belong[b[i]];
        if(b1==b2) continue;
        if(id[b1]>id[b2]) swap(b1,b2);
        L[i]=id[b1],R[i]=id[b2]-1;
        update(1,L[i],R[i],1);
        line[id[b1]].push_back({1,i});
        line[id[b2]].push_back({0,i});
    }
    // for(int i=1;i<=n;i++) cout<<id[i]<<'\n';
    // for(int i=1;i<=n;i++) cout<<edgeval[i]<<'\n';
    //cout<<ans<<'\n';
    ll minn=INF;
    for(int i=1;i<=idx;i++){
        for(auto now:line[i]){
            int ty=now.type,id=now.id;
            if(ty){
                update(1,L[id],R[id],-1);
                if(1<=L[id]-1) update(1,1,L[id]-1,1);
                if(R[id]+1<=idx) update(1,R[id]+1,idx,1);
            }else{
                update(1,L[id],R[id],1);
                if(1<=L[id]-1) update(1,1,L[id]-1,-1);
                if(R[id]+1<=idx) update(1,R[id]+1,idx,-1);
            }
        }
        minn=min(minn,tree[1].sum);
    }
    write(ans+minn);
    return 0;
}
```
