考虑刻画不可能这么移的方案，然后发现很扯。

考虑刻画可能这么移的方案，发现每次让一个人走完即可，无需考虑中间等人的情况。这样我们就只需考虑每个人的移动先后次序。

考虑一个人的一条路径，若上面有别的起点，对方必然比自己先走；若上面有别的终点，对方必然比自己晚走。

按先后次序连有向边，我们希望最后的图无环。树剖一下线段树优化建图即可。

```cpp
const int N=1.2e5+5;

int n,m;
vec<int> g[N];

int s[N],t[N];

int dcnt,dfn[N],fa[N],tp[N],sz[N],son[N],to[N],dp[N];
void dfs0(int x){
    sz[x]=1;dp[x]=dp[fa[x]]+1;
    for(auto y:g[x])if(y!=fa[x]){
        fa[y]=x,dfs0(y),sz[x]+=sz[y];
        if(sz[y]>sz[son[x]])son[x]=y;
    }
}
void dfs1(int x,int top){
    tp[x]=top;dfn[x]=++dcnt;to[dcnt]=x;
    if(son[x])dfs1(son[x],top);
    for(auto y:g[x])if(y!=fa[x]&&y!=son[x])dfs1(y,y);
}

int cnt;
int rt1,rt2;
vec<int> G[N*5];
int id1[N],id2[N];
int ls[N*4],rs[N*4];
void build(int &x1,int &x2,int l,int r){
    x1=++cnt,x2=++cnt;
    if(l==r)return id1[to[l]]=x1,id2[to[l]]=x2,void();
    int m=l+r>>1;
    build(ls[x1],ls[x2],l,m);
    build(rs[x1],rs[x2],m+1,r);
    G[x1].pub(ls[x1]),G[x1].pub(rs[x1]);
    G[ls[x2]].pub(x2),G[rs[x2]].pub(x2);
}
void connect(int lq,int rq,int v,int w,int x,int l,int r){
    if(lq>rq)return;
    if(lq<=l&&r<=rq)return (w?G[x].pub(v):G[v].pub(x));
    int m=l+r>>1;
    if(lq<=m)connect(lq,rq,v,w,ls[x],l,m);
    if(m<rq)connect(lq,rq,v,w,rs[x],m+1,r);
}
void sol(int id){
    int a=s[id],b=t[id];
    while(tp[a]!=tp[b]){
        if(dp[tp[a]]>dp[tp[b]])swap(a,b);
        int l=dfn[tp[b]],r=dfn[b];
        connect(l,r-(r==dfn[s[id]]),id2[t[id]],0,rt1,1,n);
        connect(l,r-(r==dfn[t[id]]),id1[s[id]],1,rt2,1,n);
        b=fa[tp[b]];
    }
    if(dp[a]>dp[b])swap(a,b);
    int l=dfn[a],r=dfn[b];
    connect(l+(l==dfn[s[id]]),r-(r==dfn[s[id]]),id2[t[id]],0,rt1,1,n);
    connect(l+(l==dfn[t[id]]),r-(r==dfn[t[id]]),id1[s[id]],1,rt2,1,n);
}

int vis[N];
bool dfs(int x){
    vis[x]=1;
    for(auto y:G[x])if(!vis[y]){
        if(dfs(y))return 1;
    }else if(vis[y]==1)return 1;
    vis[x]=2;
    return 0;
}

inline void Main(){
	cin>>n;
    rep(i,1,n)g[i].clear();
    rep(i,2,n){int a,b;cin>>a>>b;g[a].pub(b),g[b].pub(a);}
    cin>>m;
    rep(i,1,m)cin>>s[i]>>t[i];
    dcnt=0;rep(i,1,n)son[i]=0;
    dfs0(1),dfs1(1,1);
    cnt=0;
    rep(i,1,n*4)G[i].clear();
    build(rt1,rt2,1,n);
    rep(i,1,m)G[id1[s[i]]].pub(id2[t[i]]),sol(i);
    rep(i,1,n*4)vis[i]=0;
    put(dfs(rt1)?"No":"Yes");
}
```
