将 $a$ 按中序遍历排列，则一个子树是 BST 等价于其对应区间不降，使用 BIT 维护降的相邻位置个数即可判定。

注意到 BST 的子树也是 BST，那么更新一个点后其向上一条链的合法性会发生改变，倍增即可求出这条链。

时间复杂度 $O(n\log^2n)$。由于模拟赛题询问的是某子树中 BST 个数，代码中还有个树剖线段树。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
namespace ax_by_c{
constexpr int N=2e5+5;
constexpr int LN=18;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
struct BIT{
    inline int lb(int x){return x&(-x);}
    int n,tr[N];
    inline void Init(int n_){n=n_;rep(i,1,n)tr[i]=0;}
    inline void add(int i,int z){for(;i<=n;i+=lb(i))tr[i]+=z;}
    inline int q(int i){int r=0;for(;i;i-=lb(i))r+=tr[i];return r;}
    inline int Q(int l,int r){return q(r)-q(l-1);}
}tr1;
struct DS1{
    struct node{int s,z;}tr[N*4];
    inline void pu(int u){tr[u].s=tr[u<<1].s+tr[u<<1|1].s;}
    inline void pd_(int u,int L,int z){tr[u].s+=L*z,tr[u].z+=z;}
    inline void pd(int u,int l,int r){int mid=l+((r-l)>>1);pd_(u<<1,mid-l+1,tr[u].z),pd_(u<<1|1,r-mid,tr[u].z),tr[u].z=0;}
    void add(int u,int l,int r,int ql,int qr,int z){
        if(ql<=l&&r<=qr)return pd_(u,r-l+1,z);
        pd(u,l,r);int mid=l+((r-l)>>1);if(ql<=mid)add(u<<1,l,mid,ql,qr,z);if(mid+1<=qr)add(u<<1|1,mid+1,r,ql,qr,z);pu(u);
    }
    int Q(int u,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr)return tr[u].s;
        pd(u,l,r);int mid=l+((r-l)>>1),res=0;if(ql<=mid)res+=Q(u<<1,l,mid,ql,qr);if(mid+1<=qr)res+=Q(u<<1|1,mid+1,r,ql,qr);return res;
    }
}tr2;
int n,q,son[N][2],a[N];
int fa[N],sz[N],dfa[N],dfn[N],l1[N],r1[N],Tim,lt[N][LN];
void dfs1(int u){
    sz[u]=1;
    if(son[u][0])fa[son[u][0]]=u,dfs1(son[u][0]),sz[u]+=sz[son[u][0]];
    dfn[u]=++Tim,dfa[Tim]=u,l1[u]=((son[u][0])?(l1[son[u][0]]):(dfn[u]));
    if(son[u][1])fa[son[u][1]]=u,dfs1(son[u][1]),sz[u]+=sz[son[u][1]];
    r1[u]=((son[u][1])?(r1[son[u][1]]):(dfn[u]));
}
inline void upd(int i,int z){tr1.add(i,(a[dfa[i-1]]>a[dfa[i]])*z);}
inline bool check(int u){return !tr1.Q(l1[u]+1,r1[u]);}
int top[N],l2[N],r2[N];
void dfs2(int u,int tp){
    top[u]=tp,l2[u]=++Tim;
    int sn=0;rep(j,0,1)if(sz[son[u][j]]>sz[sn])sn=son[u][j];
    if(sn)dfs2(sn,tp);rep(j,0,1)if(son[u][j]&&son[u][j]!=sn)dfs2(son[u][j],son[u][j]);
    r2[u]=Tim;
}
inline void add(int x,int y,int z){while(top[x]!=top[y])tr2.add(1,1,n,l2[top[x]],l2[x],z),x=fa[top[x]];tr2.add(1,1,n,l2[y],l2[x],z);}
inline void cng(int u,int z){
    if(!check(u))return ;
    int v=u;per(j,LN-1,0)if(lt[v][j]&&check(lt[v][j]))v=lt[v][j];
    add(u,v,z);
}
void main(){
    n=frint(),q=frint()/*,frint()*/;
    rep(i,1,n)rep(j,0,1)son[i][j]=frint();dfs1(1);
    rep(i,1,n)lt[i][0]=fa[i];rep(j,1,LN-1)rep(i,1,n)lt[i][j]=lt[lt[i][j-1]][j-1];
    rep(i,1,n)a[i]=frint();tr1.Init(n);rep(i,1,n)upd(i,1);
    Tim=0,dfs2(1,1);rep(i,1,n)tr2.add(1,1,n,l2[i],l2[i],check(i));
    rep(_,1,q){
        // int o;o=frint();
        // if(o==1){
            int x,y;x=frint(),y=frint();
            cng(x,-1);rep(i,dfn[x],dfn[x]+1)upd(i,-1);a[x]=y;rep(i,dfn[x],dfn[x]+1)upd(i,1);cng(x,1);
        // }
        // if(o==2){
        //     int x;x=frint();
        //     wrint(tr2.Q(1,1,n,l2[x],r2[x])),putchar('\n');
        // }
        wrint(tr2.Q(1,1,n,l2[1],r2[1])),putchar('\n');
    }
}
}
int main(){
    // freopen("easy.in","r",stdin);
    // freopen("easy.out","w",stdout);
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static easy.cpp -o easy.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined easy.cpp -o easy.exe
./easy.exe
*/
```
:::

其实可以改成 $O(n\log n)$：瓶颈在于找合法链以及链加子树和。找合法链考虑找出修改子树左右两边最近的逆序位置，然后可以直接判了。链加子树和其实是链加关于深度的一次函数单点查，等于单点加子树查直接 BIT。
