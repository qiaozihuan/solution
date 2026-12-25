# [题目传送门](https://www.luogu.com.cn/problem/P5024)

---

# 思路：

我们可以通过树形 ```DP``` 在线性时间内求出一个点 $u$ 如果颜色为 $c$，那么整棵树的最小代价为 $f_{u,c}$，具体的做法就是先从下往上树形 ```DP``` 得出点 $u$ 如果选 $c$ 这个颜色的话整个子树中的最小代价为 $dp1_{u,c}$，然后从上往下 ```DP``` 得出点 $u$ 的父亲如果选 $c$ 这个颜色的话，以 $u$ 为根 $u$ 父亲子树中的最小代价为 $dp2_{u,c}$。

发现如果固定两个点 $u,v$ 的颜色分别为 $c,d$，那么就应该对于树上 $u$ 到 $v$ 路径上（不包含 $u$ 和 $v$）的每一个点分别考虑是否染黑。

因为 $dp$ 信息是可减的，所以如果那条链上的染色的方案已经确定下来了，我们容易算出总代价：考虑路径上从上往下连续的三个点 $u,v,w$ 颜色为 $c$ ，那么 $v$ 的贡献就是 $f_{v,c}-dp1_{w,d}-dp2_{v,d}$，其中 $d$ 表示能够和 $c$ 相临的颜色。我们把这个贡献算在 $(u,v)$ 这条边上。

考虑如何确定最优的链上染色方案。对于树上从上往下的两条链，其中一条链顶端的父亲是另一条链的底端，我们要合并这两条链的信息。发现 ```DP``` 转移只和链的两端的颜色有关，所以对于一条链只需记录它两边是否染黑即可。合并的时候枚举相邻两点的颜色，如果不全为 $0$ 则合法。

于是，我们考虑倍增。令 $g_{i,j,k}$ 表示 $i$ 点向上长度为 $2^j$ 的链，顺序为从下往上或者从上往下的 $DP$ 值。这样就可以通过倍增转移，询问时像查询 ```LCA``` 一样查询即可。时间复杂度 $O((n+q)\log n)$。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
const int INF=0x3f3f3f3f3f3f3f3f3f3f3f3f;
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(int x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9){
        write(x/10);
    }
    putchar(x%10+'0');
    return;
}
int n,m,a[N],tot,tr[N],nt[N],lk[N],dep[N],cnt,l[N],r[N],fa[N][19],dp1[N][2],dp2[N][2],f[N][2];
string ss;
struct node{
    int dp[2][2];
    node(){ 
        dp[0][0]=dp[0][1]=dp[1][0]=dp[1][1]=INF;
    }
    int gm(){
        int ans=INF;
        for(int i=0;i<2;i++){
            for(int j=0;j<2;j++){
                ans=min(ans,dp[i][j]);
            }
        }
        return ans;
    }
    friend node merge(const node &a,const node &b){
        node c;
        for(int i=0;i<2;i++){
            for(int j=0;j<2;j++){
                for(int k=0;k<2;k++){
                    for(int l=0;l<2;l++){
                        if(k||l){
                            c.dp[i][j]=min(c.dp[i][j],a.dp[i][k]+b.dp[l][j]);
                        }
                    }
                }
            }
        }
        return c;
    }
}g[N][20][2];
void add(int u,int v){
    tr[++tot]=v;
    nt[tot]=lk[u];
    lk[u]=tot;
}
void dfs1(int u,int p){
    dp1[u][1]=a[u];
    for(int e=lk[u],v;e;e=nt[e]){
        if((v=tr[e])==p){
            continue;
        }
        dfs1(v,u);
        dp1[u][0]+=dp1[v][1];
        dp1[u][1]+=min(dp1[v][0],dp1[v][1]);
    }
}
void dfs2(int u,int p){
    for(int e=lk[u],v;e;e=nt[e]){
        if((v=tr[e])==p){
            continue;
        }
        dp2[v][0]=dp2[u][1]+dp1[u][0]-dp1[v][1];
        dp2[v][1]=min(dp2[u][0],dp2[u][1])+dp1[u][1]-min(dp1[v][0],dp1[v][1]);
        dfs2(v,u);
    }
    f[u][0]=dp2[u][1];
    f[u][1]=a[u]+min(dp2[u][0],dp2[u][1]);
    for(int e=lk[u],v;e;e=nt[e]){
        if((v=tr[e])==p){
            continue;
        }
        f[u][0]+=dp1[v][1];
        f[u][1]+=min(dp1[v][0],dp1[v][1]);
    }
}
void dfs3(int u,int p){
    dep[u]=dep[p]+1;
    fa[u][0]=p;
    l[u]=r[u]=++cnt;
    int A=f[p][0]-dp1[u][1]-dp2[p][1],B=f[p][1]-min(dp1[u][0],dp1[u][1])-min(dp2[p][0],dp2[p][1]);
    g[u][0][0].dp[0][0]=A;
    g[u][0][0].dp[1][1]=B;
    g[u][0][1].dp[0][0]=A;
    g[u][0][1].dp[1][1]=B;
    for(int i=0,t;(t=fa[fa[u][i]][i]);i++){
        fa[u][i+1]=t;
        g[u][i+1][0]=merge(g[u][i][0],g[fa[u][i]][i][0]);
        g[u][i+1][1]=merge(g[fa[u][i]][i][1],g[u][i][1]);
    }
    for(int e=lk[u],v;e;e=nt[e]){
        if((v=tr[e])==p)continue;
        dfs3(v,u),r[u]=r[v];
    }
}
int solve(int u,int a,int v,int b){
    if(dep[u]>dep[v]){
        swap(u,v);
        swap(a,b);
    }
    node A,B;
    B.dp[b][b]=f[v][b]-(!b?dp2[v][1]:min(dp2[v][0],dp2[v][1]));
    if(l[u]<=l[v]&&l[v]<=r[u]){
        int df=dep[v]-dep[u]-1;
        for(int i=0;i<=16;i++){
            if(df>>i&1){
                B=merge(g[v][i][1],B);
                v=fa[v][i];
            }
        }
        A.dp[a][a]=f[u][a]-(!a?dp1[v][1]:min(dp1[v][0],dp1[v][1]));
        return merge(A,B).gm();
    }
    A.dp[a][a]=f[u][a]-(!a?dp2[u][1]:min(dp2[u][0],dp2[u][1]));
    int df=dep[v]-dep[u];
    for(int i=0;i<=16;i++){
        if(df>>i&1){
            B=merge(g[v][i][1],B);
            v=fa[v][i];
        }
    }
    if(!(fa[u][0]==fa[v][0])){
        for(int i=16;~i;i--){
            if(fa[u][i]!=fa[v][i]){
                A=merge(A,g[u][i][0]);
                B=merge(g[v][i][1],B);
                u=fa[u][i],v=fa[v][i];
            }
        }
    }
    node C;
    int x=fa[u][0];
    C.dp[0][0]=f[x][0]-dp1[u][1]-dp1[v][1];
    C.dp[1][1]=f[x][1]-min(dp1[u][0],dp1[u][1])-min(dp1[v][0],dp1[v][1]);
    return merge(A,merge(C,B)).gm();
}
signed main(){
    cin>>n>>m>>ss;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        add(u,v);
        add(v,u);
    }
    dfs1(1,0);
    dfs2(1,0);
    dfs3(1,0);
    while(m--){
        int a,x,b,y;
        cin>>a>>x>>b>>y;
        int ans=solve(a,x,b,y);
        if(ans==INF){
            cout<<-1<<endl;
        }else{
            cout<<ans<<endl;
        }
    }
    return 0;
}
```
完结撒花~
