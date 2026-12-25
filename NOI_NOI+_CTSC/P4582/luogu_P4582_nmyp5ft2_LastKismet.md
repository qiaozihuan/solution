# Sol
简单题吧。

考虑重心只有一个或两个，分开考虑。

对于重心只有一个的情况，只需要满足重心为根时，其所有子节点为根子树大小 $sz$ 均满足 $sz<\lceil\frac{n}{2}\rceil$，$n$ 表示整棵树的大小。这个显然可以通过对重心的所有儿子跑一遍背包得到，预先对每个儿子跑树上背包得到以其为根的子树中截取出各种大小的包含该儿子的连通子树方案数即可，这是简单的，枚举总大小背包，然后限定每个物品个数上限即可。

对于重心有两个的情况，那么只需要满足，断开连接两个重心的边后，两个重心为根子树大小相等即可，同样地处理出每个儿子为根的子树中截取出各种大小的包含该儿子的连通子树方案数，枚举一侧的子树大小，然后直接跑背包即可。

最后复杂度为 $O(Tn^3)$。
# Code
```cpp
const int N=205;

int n;
vec<int> g[N];
mint f[N][N],f2[N][N];

int rt;
int sz[N],mx[N];
void dfs1(int x,int f=0){
    sz[x]=1;
    for(auto y:g[x])if(y!=f){
        dfs1(y,x);
        sz[x]+=sz[y];
    }
}
void dfs2(int x,int f=0){
    mx[x]=sz[1]-sz[x];
    for(auto y:g[x])if(y!=f){
        dfs2(y,x);
        chmax(mx[x],sz[y]);
    }
    if(mx[x]<mx[rt])rt=x;
}

mint h[N][N],t[N];
void dfs3(int x,int fa){
    h[x][1]=1;
    sz[x]=1;
    for(auto y:g[x])if(y!=fa){
        dfs3(y,x);
        rep(i,0,sz[x]+sz[y])t[i]=0;
        rep(i,1,sz[x])rep(j,0,sz[y])t[i+j]+=h[x][i]*h[y][j];
        sz[x]+=sz[y];
        rep(i,1,sz[x])h[x][i]=t[i];
    }
    h[x][0]=1;
}
inline void solve(int rt1,int rt2){
    for(auto y:g[rt1])if(y!=rt2)dfs3(y,rt1);
    for(auto y:g[rt2])if(y!=rt1)dfs3(y,rt2);
    rep(i,1,n)f[i][1]=f2[i][1]=1;
    mint ans;
    rep(tt,1,n>>1){
        sz[rt1]=1;
        for(auto y:g[rt1])if(y!=rt2){
            rep(i,0,sz[rt1]+sz[y])t[i]=0;
            rep(i,0,min(sz[rt1],tt))rep(j,0,min(tt-i,sz[y]))t[i+j]+=f[tt][i]*h[y][j];
            sz[rt1]+=sz[y];
            rep(i,0,sz[rt1])f[tt][i]=t[i];
        }
        sz[rt2]=1;
        for(auto y:g[rt2])if(y!=rt1){
            rep(i,0,sz[rt2]+sz[y])t[i]=0;
            rep(i,0,min(sz[rt2],tt))rep(j,0,min(tt-i,sz[y]))t[i+j]+=f2[tt][i]*h[y][j];
            sz[rt2]+=sz[y];
            rep(i,0,sz[rt2])f2[tt][i]=t[i];
        }
        ans+=f[tt][tt]*f2[tt][tt];
    }
    put(ans);
}
inline void Main(){
	cin>>n;
    if(n==1)return put(1),void();
    rep(i,1,n)g[i].clear();
    repl(i,1,n){
        int x,y;cin>>x>>y;
        g[x].pub(y),g[y].pub(x);
    }
    rt=0;mx[0]=inf;
    dfs1(1);dfs2(1);
    for(auto y:g[rt])if(mx[y]==mx[rt])return solve(rt,y);
    for(auto y:g[rt])dfs3(y,rt);
    rep(i,1,n)f[i][1]=1;
    mint ans;
    rep(tt,1,n){
        sz[rt]=1;
        for(auto y:g[rt]){
            rep(i,0,sz[rt]+sz[y])t[i]=0;
            rep(i,0,min(sz[rt],tt))rep(j,0,min({tt-i,sz[y],(tt+1>>1)-1}))t[i+j]+=f[tt][i]*h[y][j];
            sz[rt]+=sz[y];
            rep(i,0,sz[rt])f[tt][i]=t[i];
        }
        ans+=f[tt][tt];
    }
    put(ans);
}
```
