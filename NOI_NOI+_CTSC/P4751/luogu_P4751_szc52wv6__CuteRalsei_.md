**考虑用树剖进行卡常。**


[前置知识](https://www.luogu.com.cn/problem/P4719)。

实际上，我并不知道怎么卡树剖。

我们首先想正常树剖只需要完全二叉树即可。

**我们有一个优化：对于每条链开线段树。于是可以做到 $\log L$。$L$ 是重链长。**

### 完全二叉树
![](https://cdn.luogu.com.cn/upload/image_hosting/zv71ksok.png)

如图，$L=\log n$。所以时间复杂度 $O(m\log n\log \log n)$。

### 链套链（根据 @035966_L3 的描述）

一个长为 $\log n$ 的主链，第 $i$ 个点上面串 $2^{\log n-i}$ 个点这种形式。

这样的话，一直查询主链最下面那个点即可。这样会被卡到 $O(m\log^2 n)$。（顺带一提，如果每次查询的点是随机的，那么能获得 $O(m\log n\ln\log n)$ 的期望复杂度）

就算不优化了，也有 $\dfrac 14$ 的常数。

我们考虑进行随机化，对于重儿子 $son$ 和次重儿子 $son'$ 的重量 $H_{son},H_{son'}$，如果 $H_{son}-H_{son'}\le \alpha$，我们就随机选择一个进行剖分。

在这个数据上，可以做到期望 $O(m\log n)$。~~凭借这个赢得了与 Inracle 的[卡常](https://www.luogu.com.cn/record/275810634)大战。~~
### 链二叉树

把二叉树点数开到 $\sqrt n$，然后把每个点改成 $\sqrt n$ 长度的链。

这样就是真的 $O(m\log^2n)$ 了，但是考虑有 $\dfrac 18$ 的常数。另外，由于随机化，出题人不可能通过选择特定点卡掉我们。这个时间复杂度期望我不会算，至少也有个 $\dfrac 12$ 的常数，于是最后常数就是 $\dfrac 1{16}$。

### 最终代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
constexpr int maxn=1e6+10;
constexpr int inf=0x3f3f3f3f;
const int ALPHA=3;
// #define max(A,B) (A>B?A:B)
int head[maxn],cnt=1;
struct edge{
    int u,v,nxt;
}ed[maxn*3];
inline void adde(int u,int v){
    ed[cnt]={u,v,head[u]};
    head[u]=cnt++;
}
struct mat{//(max,+) Matrix 
    int a[2][2];
    inline mat(){a[0][0]=a[0][1]=a[1][0]=a[1][1]=-inf;}
    inline mat(int x,int y,int z,int t){
        a[0][0]=x;a[0][1]=y;
        a[1][0]=z;a[1][1]=t;
    }
    inline friend mat operator*(mat a,mat b){
        mat c;
        c.a[0][0]=max(a.a[0][0]+b.a[0][0],a.a[0][1]+b.a[1][0]);
        c.a[1][0]=max(a.a[1][0]+b.a[0][0],a.a[1][1]+b.a[1][0]);
        c.a[0][1]=max(a.a[0][0]+b.a[0][1],a.a[0][1]+b.a[1][1]);
        c.a[1][1]=max(a.a[1][0]+b.a[0][1],a.a[1][1]+b.a[1][1]);
        return c;
    }
}mt[maxn];
struct tree{
    int ls,rs;
    mat m;
}t[maxn*4];
/*
dp[u][0]=Σ(v=son[u]):max(dp[v][1],dp[v][0])
dp[u][1]=Σ(v=son[u]):dp[v][0] +a[u]

g[u][0]：u 的轻儿子随便取不取
g[u][1]：u 的轻儿子必须 0 + a[u]

设 H 为重儿子
dp[u][0]=g[u][0]+max(dp[H][1],dp[H][0])
dp[u][1]=g[u][1]+dp[H][0]
*/
int a[maxn],siz[maxn],hson[maxn],dep[maxn],tid[maxn],dfn[maxn],ord=0,fa[maxn],top[maxn],dp[maxn][2],tail[maxn],rt[maxn],tot=0;
#define ls t[id].ls
#define rs t[id].rs
inline void dfs1(int u,int fath){
    int s=1,mize=0,smize=0,fh=0,sh=0;
    for(int i=head[u];i;i=ed[i].nxt){
        int v=ed[i].v;
        if(v==fath)continue;
        fa[v]=u;
        dep[v]=dep[u]+1;
        dfs1(v,u);
        s+=siz[v];
        if(siz[v]>mize){
            smize=mize;
            sh=fh;
            fh=v;
            mize=siz[v];
        }
    }
    if(mize-smize<=ALPHA&&sh){
        if(rand()%2)hson[u]=fh;
        else hson[u]=sh;
    }
    else hson[u]=fh;
    siz[u]=s;
}
inline void build(int &id,int l,int r){
    id=++tot;
    if(l==r){
        t[id].m=mt[tid[l]];//dfn -> u
        return;
    }
    int mid=(l+r)>>1;
    build(ls,l,mid);
    build(rs,mid+1,r);
    t[id].m=t[rs].m*t[ls].m;
}
inline void dfs2(int u,int Top){
    top[u]=Top;//top of chain
    dfn[u]=++ord;
    tid[ord]=u;
    tail[top[u]]=max(tail[top[u]],ord);//tail of chain
    dp[u][1]+=a[u];
    int g0=0,g1=a[u];//add a[u]
    if(!hson[u]){//leaf node
        mt[u]=mat(g0,g1,g0,-inf);
        return;
    }
    dfs2(hson[u],Top);
    dp[u][0]+=max(dp[hson[u]][0],dp[hson[u]][1]);
    dp[u][1]+=dp[hson[u]][0];
    for(int i=head[u];i;i=ed[i].nxt){
        int v=ed[i].v;
        if(v==hson[u]||v==fa[u])continue;
        dfs2(v,v);//new chain
        dp[u][0]+=max(dp[v][0],dp[v][1]);
        dp[u][1]+=dp[v][0];
        g0+=max(dp[v][0],dp[v][1]);
        g1+=dp[v][0];
    }
    mt[u]=mat(g0,g1,g0,-inf);
}
inline void update(int id,int pos,int u,int L,int R){
    if(L==R){
        t[id].m=mt[u];
        return;
    }
    int mid=(L+R)>>1;
    if(pos<=mid)update(ls,pos,u,L,mid);
    else if(pos>mid)update(rs,pos,u,mid+1,R);
    t[id].m=t[rs].m*t[ls].m;
}
inline mat query(int id,int l,int r,int L,int R){
    if(l<=L&&R<=r)return t[id].m;
    int mid=(L+R)>>1;
    if(r<=mid)return query(ls,l,r,L,mid);
    else if(l>mid)return query(rs,l,r,mid+1,R);
    return query(rs,l,r,mid+1,R)*query(ls,l,r,L,mid);
}
#ifdef __linux__
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#else
#define getchar _getchar_nolock
#define putchar _putchar_nolock
#endif
inline int read(){
    int x=0,f=1;char ch=getchar();
    while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
    while (ch>='0'&&ch<='9'){x=(x << 1) + (x << 3)+ch-48;ch=getchar();}
    return x*f;
}
inline void write(int x){
    if(x<0){putchar('-');x=-x;}
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n,m,last=0;
    srand(time(0));
    n=read(),m=read();
    for(int i=1;i<=n;i++)a[i]=read();
    for(int i=1;i<n;i++){
        int u,v;
        u=read(),v=read();
        adde(u,v);
        adde(v,u);
    }
    dfs1(1,0);
    dfs2(1,1);
    for(int i=1;i<=n;i++){
        if(i==top[i]){
            build(rt[i],dfn[top[i]],tail[i]);
        }
    }
    while(m--){
        int u,val;
        u=read()^last,val=read();
        mt[u].a[0][1]+=val-a[u];//g[u][1]+a[u] 项
        a[u]=val;
        while(u){
            // Matrix ：[dp_0,dp_1] [0][0] 对应 dp_0,[0][1] 对应 dp_1
            mat oldm=query(rt[top[u]],dfn[top[u]],tail[top[u]],dfn[top[u]],tail[top[u]]),newm;//新旧 dp 值
            update(rt[top[u]],dfn[u],u,dfn[top[u]],tail[top[u]]);
            newm=query(rt[top[u]],dfn[top[u]],tail[top[u]],dfn[top[u]],tail[top[u]]);
            u=fa[top[u]];// 跳到顶
            if(!u)break;
            mt[u].a[1][0]=mt[u].a[0][0]=mt[u].a[0][0]+max(newm.a[0][0],newm.a[0][1])-max(oldm.a[0][0],oldm.a[0][1]);
            mt[u].a[0][1]+=newm.a[0][0]-oldm.a[0][0];
        }
        mat ans=t[rt[1]].m;
        last=max(ans.a[0][0],ans.a[0][1]);
        write(last);
        putchar('\n');
    }
    return 0;
}
```
