省流：和 [信息传递](https://www.luogu.com.cn/problem/P6626) 有点像，先套上点分治，然后把当前区域的所有贡献和询问挑出来。钦定只统计过分治中心的答案，那么就转化为二维偏序问题：先按距离排序，然后用数据结构维护时间维。为了保证计数符合钦定限制，所以容斥一下，先对整个分治区域做一次，然后每一个子树内做一次，有若干细节。

如果你没有看懂，下面有比较详细的版本（为了方便说明，下文中的深度均指到当前重心的距离）。

首先，因为题目操作和点对距离有关，所以考虑点分治。在分治时把一条边的信息放到深度较大的端点维护，因为要覆盖这条边至少要到达这个点。为那么在点分治的过程中，为了保证不重复计数，所以**只统计经过当前重心的路径数量**。

但是这不太好维护，考虑**容斥**：先统计当前分治区域的答案，然后减去只有自己所属子树内的答案（点 $u$ 所属子树是指当前重心的某一个儿子的子树，且该子树包含 $u$ 点）。现在只需要考虑怎么统计答案。

先把当前分治区域的所有询问和修改拿出来，然后考虑一个修改 $(u,r)$ 什么时候可以对询问 $y$（记 $v$ 为边 $y$ 深度较大的端点）有贡献。当且仅当修改在询问之前，且 $dep_v \le r-dep_u$。那么这就是一个平凡的二维偏序问题。对按距离排序后，用数据结构维护时间维，支持单点修改，前缀求和。特别地，如果在搜索时访问到了一个已经成为过重心的边，那么**仍然要将这条边的询问加入**，因为当前分治区域的操作对该边的贡献没有统计过。

数据结构可以使用树状数组。时间复杂度为 $O(n\log^2 n)$（认为 $n,m$ 同阶）。

或许有可读性的代码。

```cpp
const int N=2e5+100;
int n,m,Ans[N];
struct Edge{int from,to,dis;}e[N<<1];
int num=1,h[N];
void add(int f,int t,int d){e[++num]=Edge{h[f],t,d},h[f]=num;}
struct Act{int r,t,nxt;}b[N];
//询问的 r 表示这是第几个询问
int st1[N],st2[N],cnt1,cnt2,cnt;
void add1(int x,int r,int t){
    b[++cnt1]=Act{r,t,st1[x]};
    st1[x]=cnt1;
}
void add2(int x,int t){
    ++cnt2;
    b[++cnt1]=Act{cnt2,t,st2[x]};
    st2[x]=cnt1;
}
struct Node{int opt,x,t;}a[N];
int sz[N],mxsz[N],tot,rt;
bool vis[N];
void dfs0(int u,int fa){
    mxsz[u]=0,sz[u]=1;
    for(int i=h[u];i;i=e[i].from){
        int v=e[i].to;
        if(v==fa || vis[v]) continue;
        dfs0(v,u);
        sz[u]+=sz[v];
        ckmx(mxsz[u],sz[v]);
    }
    ckmx(mxsz[u],tot-sz[u]);
    if(mxsz[u]<mxsz[rt])
        rt=u;
}
int dep[N];
void dfs1(int u,int fa,int id){
    for(int i=st1[u];i;i=b[i].nxt)
        if(dep[u]<=b[i].r)
            a[++cnt]=Node{0,(int)(b[i].r-dep[u]),b[i].t};
    for(int i=st2[id];i;i=b[i].nxt)
        a[++cnt]=Node{b[i].r,dep[u],b[i].t};
    for(int i=h[u];i;i=e[i].from){
        int v=e[i].to;
        if(v==fa) continue;
        if(vis[v]){
            dep[v]=min(dep[u]+e[i].dis,inf);
            for(int j=st2[i>>1];j;j=b[j].nxt)
                a[++cnt]=Node{b[j].r,dep[v],b[j].t};
            continue;
        }
        dep[v]=min(dep[u]+e[i].dis,inf);
        dfs1(v,u,i>>1);
    }
}
int st[N],top,c[N];
void add(int x,int k){
    assert(x);
    while(x<=m)
        c[x]+=k,x+=lowbit(x);
}
int ask(int x){
    int res=0;
    while(x) res+=c[x],x-=lowbit(x);
    return res; 
}
void getans(int f){
    sort(a+1,a+cnt+1,[](Node x,Node y){return x.x>y.x || (x.x==y.x && x.opt<y.opt);});
    For(i,1,cnt){
        if(!a[i].opt){
            st[++top]=a[i].t;
            add(a[i].t,1);
        }
        else
            Ans[a[i].opt]+=f*ask(a[i].t);
    }
    while(top) add(st[top],-1),--top;
    cnt=0;
}
void calc(int u){
    for(int i=st1[u];i;i=b[i].nxt)
        a[++cnt]=Node{0,b[i].r,b[i].t};
    dep[u]=0;
    for(int i=h[u];i;i=e[i].from){
        int v=e[i].to;
        if(vis[v]){
            dep[v]=min(e[i].dis,inf);
            for(int j=st2[i>>1];j;j=b[j].nxt)
                a[++cnt]=Node{b[j].r,dep[v],b[j].t};
            continue;
        }
        dep[v]=min(e[i].dis,inf);
        dfs1(v,u,i>>1);
    }
    getans(1);
    for(int i=h[u];i;i=e[i].from){
        int v=e[i].to;
        if(vis[v]) continue;
        dep[v]=min(e[i].dis,inf);
        dfs1(v,u,i>>1);
        getans(-1);
    }
}
void solve(int u){
    vis[u]=1,calc(u);
    dfs0(u,0);
    for(int i=h[u];i;i=e[i].from){
        int v=e[i].to;
        if(vis[v]) continue;
        rt=0,tot=sz[v];
        dfs0(v,u);
        solve(rt);
    }
}
int main()
{
#if !ONLINE_JUDGE
    freopen("test.in","r",stdin);
    freopen("test.out","w",stdout);
#endif 
    n=read();
    int u,v,w;
    For(i,2,n) u=read(),v=read(),w=read(),add(u,v,w),add(v,u,w);
    m=read();
    int opt;
    For(i,1,m){
        opt=(readchar()=='+' ? 1 : 0);
        if(opt) 
            u=read(),v=read(),add1(u,v,i);
        else
            u=read(),add2(u,i);
    }
    mxsz[0]=inf;
    tot=n;
    dfs0(1,0);
    solve(rt);
    For(i,1,cnt2)
        printf("%d\n",Ans[i]);
    return 0;
}
```
