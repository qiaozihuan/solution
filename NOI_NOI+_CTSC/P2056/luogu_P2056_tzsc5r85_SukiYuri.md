### 鲜花

分析错误复杂度导致卡了一下午常，题解由 AI 辅助生成。

## 题意

给出一棵 $n$ 个点的树，每个点有开灯关灯两种状态，要求支持修改一个点的状态，查询最远的两个关灯点的距离两种操作。
## 解法一

### 分析

我既不会 ddp 也不会树剖，于是采用根号重构。

下面将没开灯的节点记为关键点。考虑将每 $B$ 次操作分成一块，记 $S$ 为这 $B$ 次操作中没有修改过的点集，$T$ 为这 $B$ 次操作中修改过的点集。显然最远的关键点对 $(u,v)$ 的情况如下：

+ $\{u,v\}\subseteq S$ 

    可以通过一次树形 dp 求出，时间复杂度 $O(n)$。

+ $u\in S,v\in T$

    这里有一个结论：
    + **设 $x,y$ 是 $S$ 中距离最远的两个关键点，则 $\max\limits_{u\in S} \{dis(u,v)\}=\max\{dis(x,v),dis(y,v)\}$**。

    证明：
  
    + 设另有一个点 $k\in S$ 满足 $dis(k,v)>\max \{dis(x,v),dis(y,v)\}$。\
    记 $path(u,v)$ 为 $u,v$ 路径上的边所组成的集合，$path(x,v)\cap path(y,v)=P$，\
    则 $|path(k,v)\cap path(x,v)|\le |P|$ 与  $|path(k,v)\cap path(y,v)|\le |P|$ 之间至少有一个成立。\
    不妨假设前者成立，则 $|path(k,x)|\ge |path(k,v)|+|path(x,v)|-2|P|>|path(y,v)|+|path(x,v)|-2|P|=|path(x,y)|$，与 $x,y$ 的定义矛盾。

    我们可以通过树形 dp 时同时求出 $x,y$，再通过枚举 $T$ 中的点询问距离，时间复杂度 $O(B)$。

其实到这已经可以强行做了，$T$ 的贡献暴力枚举，时间 $O(B^2)$，总时间复杂度 $O(\frac{mn}{B}+mB^2)$，取 $B=n^{\frac{1}{3}}$ 可以做到 $O(mn^{\frac{2}{3}})$，这个复杂度可以获得[ 70 分](https://www.luogu.com.cn/record/217882562)的高分。

fun fact：这个题 $B$ 取 $n^{\frac{1}{2}}$ 可以获得[ 80 分](https://www.luogu.com.cn/record/217872853)，使我一度认为上述算法的时间是 $O(mn^{\frac{1}{2}})$，还在疑惑这么正确的复杂度为什么没有过 （

+ $\{u,v\}\subseteq T$，显然要想通过此题这部分必须做到 $O(B)$。

    这里也有一个结论：
    + **设 $\{x,y\}\in T$ 且满足 $dis(y,x)=\max\limits_{u\in T} \{dis(u,x)\}$，则 $y$ 一定是 $T$ 的某条直径的端点**。

    证明和上面的类似。

    显然我们扫两遍就可以求出 $u,v$ 了，时间复杂度 $O(B)$。

总时间复杂度：$O(mn^{\frac{1}{2}}+n\log n)$，$n\log n$ 是预处理 ST 表的时间。

### 代码

```cpp
#include "iostream"
#include "cstdio"
#include "vector"
#include "cmath"
#include "algorithm"
using namespace std;
const int maxn=1e5+5;
vector<int> G[maxn];
int dfn[maxn<<1],st[maxn<<1][18],L[maxn],id,lg2[maxn<<1],dep[maxn],n,m;
bool vis[maxn],mod[maxn];
void dfs(int u,int f) {
    dep[u]=dep[f]+1; dfn[++id]=u; L[u]=id;
    for(int v:G[u]) if(v!=f) dfs(v,u),dfn[++id]=u;
}
inline int dis(int u,int v) {
    if(L[u]>L[v]) swap(u,v);
    int k=lg2[L[v]-L[u]+1];
    int x=st[L[u]][k],y=st[L[v]-(1<<k)+1][k];
    int lca=(dep[x]>dep[y]?y:x);
    // cout<<"qq "<<k<<" "<<x<<" "<<y<<" "<<u<<" "<<v<<" "
    // <<L[u]<<" "<<L[v]<<" "<<lca<<'\n';
    return dep[u]+dep[v]-(dep[lca]<<1);
}
struct Q {
    int op,x;
}q[3*maxn];
int dp[maxn],stk[maxn],act[maxn],tt;
void DP(int &u,int &v,int &ans) {
    if(!tt) return u=v=0,ans=-1,void();
    u=v=act[1]; ans=0;
    for(int i=2;i<=tt;++i) if(dis(u,act[i])>dis(u,v)) v=act[i];
    for(int i=1;i<=tt;++i) if(dis(v,act[i])>dis(u,v)) u=act[i];
    ans=dis(u,v);
}
inline void getans(int m) {
    // for(int i=1;i<=m;++i) cout<<"aa "<<q[i].op<<" "<<q[i].x<<'\n';
    int top=0,ans=-1,cm1=0,cm2=0; tt=0;
    for(int i=1;i<=m;++i) if(!q[i].op) 
        stk[++top]=q[i].x,mod[q[i].x]=1;
    // for(int i=1;i<=n;++i) cout<<mod[i]<<" "<<vis[i]<<"\n";
    for(int i=1;i<=n;++i) if(vis[i]&&!mod[i]) act[++tt]=i;
    DP(cm1,cm2,ans);
    // cout<<cm1<<" "<<cm2<<" "<<ans<<'\n';
    for(int i=1;i<=m;++i) {
        if(!q[i].op) vis[q[i].x]^=1;
        else {
            int res=-1,m1,m2,now; tt=0;
            for(int i=1;i<=top;++i) if(vis[stk[i]]) {
                res=max(res,0); act[++tt]=stk[i];
                // cout<<stk[i]<<" "<<m1<<" "<<dis(m1,stk[i])<<" "<<m2<<" "<<dis(m2,stk[i])<<'\n';
                if(cm1) res=max(res,dis(cm1,stk[i]));
                if(cm2) res=max(res,dis(cm2,stk[i]));
            }
            DP(m1,m2,now);
            cout<<max({ans,res,now})<<'\n';
        }
    }
    for(int i=1;i<=top;++i) mod[stk[i]]=0;
}
int main() {
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin>>n; int len=sqrt(n);
    // cout<<len<<'\n';
    for(int i=1,u,v;i<n;++i) {
        cin>>u>>v; vis[i]=1;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    vis[n]=1;
    dfs(1,0); lg2[0]=-1; int N=(n<<1)-1;
    for(int i=1;i<=N;++i) st[i][0]=dfn[i],lg2[i]=lg2[i>>1]+1;
    // for(int i=1;i<=N;++i) cout<<dfn[i]<<" \n"[i==N];
    for(int i=1;(1<<i)<=N;++i) {
        for(int j=1;(1<<i)<=N-j+1;++j) {
            int u=st[j][i-1],v=st[j+(1<<(i-1))][i-1];
            st[j][i]=(dep[u]>dep[v]?v:u);
            // cout<<st[j][i]<<' ';
        } 
        // cout<<'\n';
    }
    int cnt=0; cin>>m;
    while(m--) {
        char op; cin>>op;
        if(op=='C') cin>>q[++cnt].x,q[cnt].op=0;
        else q[++cnt].op=1,q[cnt].x=0;
        if(cnt==len) getans(cnt),cnt=0;
    }
    if(cnt) getans(cnt);
    return 0;
}
/*
8
1 2
2 3
3 4
3 5
3 6
6 7
6 8
10
C 1
G
C 1
C 8
C 7
G
C 1
G
C 3 
G
*/
```

## 解法二

点分树还是要会的。好像没有题解的社贡我没有写笔记的动力了。

### 分析

先介绍一下树分治吧。简单来说，点分治让树形成了一种新的树形结构，而这种新的树形结构有一些很好的性质，比如树高为 $O(\log n)$，这样你在每个节点上开一个包含其子树所有节点的数据结构空间也只会有 $O(f(n\log n)),f(x)$ 是存 $x$ 个元素的数据结构所需要的空间。

建树的话也很简单，每次找到连通块的重心，向上一层的节点连边即可。点分树中 $lca(u,v)$ 一定在原树 $(u,v)$ 的路径上（可以画图理解一下）。后面说的树均是指点分树。

建出来树之后我们就可以在树上维护东西了。考虑静态的怎么做，我们可以做一个类似树形 dp 的东西，对于节点 $u$，我们记 $dis_{u}=\max\limits_{v\in\text{subtree}(u)} \{dis(u,v)\}$，那么 $fa_u$ 子树内的答案就是其所有子树的 $dis$ 的最大值和次大值之和。动态的话我们只需要暴力修改当前点到根的 $dis$ 和答案就好了。

换言之，我们现在需要实现一个数据结构，支持查询最大值，插入删除数据。这个似乎直接 `multiset` 可做，但是我的代码会 T 掉最后一个点，不知道有没有卡常大佬能过。那怎么做呢，我们可以拿两个大根堆 $p,q$，删除数据就将数据插入 $p$ 中，查询时如果 `q.top()==p.top()` 就说明这个数据被删过了，弹掉即可。单次操作均摊复杂度 $O(\log n)$。总时间复杂度 $O(n\log^2n)$。

### 代码

```cpp
#include "cstdio"
#include "vector"
#include "queue"
#include "iostream"
using namespace std;
const int maxn=1e5+5;
struct DS {
    priority_queue<int> q,p;
    inline int max() {
        while(!q.empty()&&!p.empty()&&q.top()==p.top()) q.pop(),p.pop();
        return q.empty()?-1:q.top();
    }
    inline void del(int u) {p.push(u);}
    inline void ins(int u) {q.push(u);}
    inline int ndmax() {
        if(this->max()==-1) return -1;
        int tmp=q.top(); q.pop();
        int res=this->max();
        q.push(tmp);
        return res;
    }
}D[maxn],son[maxn],gol;
vector<int> G[maxn];
int dep[maxn],anc[maxn][17],fa[maxn],sz[maxn],dp[maxn],ct;
bool vis[maxn];
void prep(int u,int f) {
    dep[u]=dep[f]+1;
    anc[u][0]=f;
    for(int i=1;(1<<i)<dep[u];++i) anc[u][i]=anc[anc[u][i-1]][i-1];
    for(int v:G[u]) if(v!=f) prep(v,u); 
}
inline int dis(int u,int v) {
    int _u=u,_v=v;
    if(dep[u]<dep[v]) swap(u,v);
    for(int i=16;~i;--i) if(dep[anc[u][i]]>=dep[v]) u=anc[u][i];
    if(u==v) return dep[_u]+dep[_v]-2*dep[u];
    for(int i=16;~i;--i) if(anc[u][i]!=anc[v][i]) u=anc[u][i],v=anc[v][i];
    u=anc[u][0]; return dep[_u]+dep[_v]-2*dep[u];
}
void getct(int u,int f,int tot) {
    sz[u]=1,dp[u]=0;
    for(int v:G[u]) if(v!=f&&!vis[v]) {
        getct(v,u,tot); sz[u]+=sz[v];
        dp[u]=max(dp[u],sz[v]);
    } 
    dp[u]=max(dp[u],tot-sz[u]);
    if(dp[ct]>dp[u]) ct=u;
}
void cdt(int u,int tot) {
    vis[u]=1;
    for(int v:G[u]) if(!vis[v]){
        int siz=(sz[v]>sz[u]?tot-sz[u]:sz[v]);
        ct=0; getct(v,u,siz); 
        fa[ct]=u; cdt(ct,siz);
    }
}
inline void ins(int u) {
    son[u].ins(0);
    // cout<<u<<" "<<son[u].ndmax()<<'\n';
    if(!son[u].ndmax()) gol.ins(son[u].max());
    for(int f=u;fa[f];f=fa[f]) {
        int d=dis(u,fa[f]);
        if(D[f].max()<d) {
            if(son[fa[f]].ndmax()!=-1) gol.del(son[fa[f]].max()+son[fa[f]].ndmax());
            if(D[f].max()!=-1) son[fa[f]].del(D[f].max());
            son[fa[f]].ins(d);
            if(son[fa[f]].ndmax()!=-1) gol.ins(son[fa[f]].max()+son[fa[f]].ndmax());
        }
        // cout<<u<<" "<<f<<" "<<d<<" "<<fa[f]<<" "
        // <<son[fa[f]].max()<<" "<<son[fa[f]].ndmax()<<'\n';
        D[f].ins(d);
    }
} 
inline void del(int u) {
    if(!son[u].ndmax()) gol.del(son[u].max());
    son[u].del(0);
    for(int f=u;fa[f];f=fa[f]) {
        int d=dis(u,fa[f]);
        // cout<<u<<" "<<f<<" "<<fa[f]<<" "<<d<<" "
        // <<son[fa[f]].max()<<" "<<son[fa[f]].ndmax()<<'\n';
        D[f].del(d);
        if(D[f].max()<d) {
            if(son[fa[f]].ndmax()!=-1) gol.del(son[fa[f]].max()+son[fa[f]].ndmax());
            son[fa[f]].del(d);
            if(D[f].max()!=-1) son[fa[f]].ins(D[f].max());
            if(son[fa[f]].ndmax()!=-1) gol.ins(son[fa[f]].max()+son[fa[f]].ndmax());
        }
    }
}
int main() {
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    int n; cin>>n;
    for(int i=1;i<n;++i) {
        int u,v; cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    dp[0]=n; prep(1,0); 
    ct=0; getct(1,0,n);
    cdt(ct,n);
    // for(int i=1;i<=n;++i) cout<<fa[i]<<'\n';
    for(int i=1;i<=n;++i) {
        ins(i); 
        // cout<<"gol "<<gol.q.size()<<" "<<gol.p.size()<<" "<<gol.max()<<'\n';
    }
    int m,num=n; cin>>m; 
    while(m--) {
        char op; cin>>op;
        if(op=='G') {
            if(!num) cout<<"-1\n";
            else if(num==1) cout<<"0\n";
            else cout<<gol.max()<<'\n';
        } else {
            int x; cin>>x; vis[x]^=1;
            if(vis[x]) ++num,ins(x);
            else --num,del(x);
        }
    }
    return 0;
}
```

祝我中考 rp++ 吧。
