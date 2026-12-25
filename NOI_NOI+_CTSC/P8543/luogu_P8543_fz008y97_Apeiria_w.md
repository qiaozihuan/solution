$O((n+q)\log n)$ 做法，前提是 $n\le 2^w$，$w$ 是计算机字长。

设 $f_i$ 表示 $i$ 左边第一个与它颜色相同，并且值小于它的位置，不存在则为 $0$。$g_i$ 同理表示右边，不存在则为 $n+1$。

然后令 $f_i\gets f_i+1$，$g_i\gets g_i-1$

那么答案为 $\max_{i=l}^r [f_i\le l\le r\le g_i]a_i$，问题变成二维平面 ckmax 与单点查。常规的做法是在 $x$ 轴上扫描线，对 $y$ 轴开线段树维护，每个节点用 set 或者对顶堆维护插入，删除，查询最大值，只需查询线段树叶子到根上每个节点维护的标记的最大值即可。

这个复杂度是 $O(n\log^2 n+q\log n)$。

实际上这个做法是可以直接优化到 $O((n+q)\log n)$ 的，需要用到[这篇论文](https://users.cs.duke.edu/~pankaj/publications/papers/max-stab.pdf?utm_source=chatgpt.com)中的数据结构，不过有更简单的做法。

考虑分治，设当前分治区间为 $L,R$，中点为 $m$，每次处理跨过分治中点的询问。

考虑所有在左区间的 $i$，若 $g_i>m$，那么对于所有询问的右端点 $r\le g_i$，如果它的左端点在 $[f_i,i]$ 之间，那么答案对 $a_i$ 取 $\max$。然后同上对右端点扫描线，维护左端点上的区间 ckmax 与单点查，复杂度还是 $O(n\log^2 n)$。

对于在右区间的 $i$，做对称的处理。

然后注意到 $g_i>m$ 且 $g_i<R$ 的情况至多出现 $n$ 次，因为一旦出现这种情况，那么递归左区间后 一定有 $g_i>R'$。所以扫描线的部分只有 $O(n)$ 次修改，剩下的都是在一开始就对若干区间进行 ckmax。分治的过程中维护 $a$ 从大到小排序的结果，然后用并查集维护 ckmax 即可。

现在复杂度是 $O(n\log n\alpha(n)+q\log n)$。

再把并查集优化掉，现在要做删去一个位置并找到它的后继，考虑压位，$B=64$ 分一块，块内直接调用 ctz，块间再用并查集。这时并查集直接用 $O(n\log n)$ 的启发式合并，就能 $O(1)$ 查询了。不用按秩合并是因为查询还是 $\alpha(\frac nw)$，不过感觉启发式合并还是跑不过按秩合并，所以代码实现中选择了按秩合并。

最终时间复杂度 $O((n+q)\log n)$，空间复杂度 $O(n+q)$。

常数过大无法跑过目前的最优解。

```cpp
#include<set>
#include<map>
#include<queue>
#include<ctime>
#include<cstdio>
#include<vector>
#include<random>
#include<cassert>
#include<cstring>
#include<algorithm>
#define fi first
#define se second
#define ep emplace
#define ll long long
#define ui unsigned 
#define eb emplace_back
#define pii pair<int,int>
#define tp tuple<int,int,int>
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define rep(i,a,b) for(int i=a;i<=(b);++i)
#define per(i,a,b) for(int i=a;i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
const int IN=2e7,OUT=1e7;
char __i[IN],*__I=__i;
inline int read(){
    int x=0,f=0;char c=*__I++;
    for(;c<0x30;c=*__I++)f|=c==0x2d;
    for(;c>0x2f;c=*__I++)x=(x<<3)+(x<<1)+(c^0x30);
    return f?-x:x;
}
int ___[10];char __o[OUT],*__O=__o;
inline void write(int x){
    int l=-1;do{___[++l]=x%10;x/=10;}while(x);
    while(~l)*__O++=___[l--]|0x30;*__O++=0xa;
}
const int N=2e5+10,mod=998244353;
int n,q,p[N],a[N],b[N],c[N],pr[N],nx[N],f[N],g[N],ans[N*5],ql[N*5],qr[N*5],cnt;
vector<int> vt[N],V[N];
vector<tp> pt[N];
vector<pii> vq[N];
inline void ck(int &x,int y){(x<y)&&(x=y);}
struct dsu{
    int fa[N],vl[N],sz[N];
    void bd(int n){rep(i,0,n)fa[i]=vl[i]=i,sz[i]=1;}
    int find(int x){return fa[x]=x==fa[x]?x:find(fa[x]);}
    void mg(int x,int y){
        x=find(x),y=find(y);
        if(x==y) return;
        if(sz[x]<sz[y]) swap(x,y);
        fa[y]=x,sz[x]+=sz[y],vl[x]=max(vl[x],vl[y]);
    }
    int nxt(int x){return vl[find(x)];}
}d;
struct SGT{
    #define ls (x<<1)
    #define rs (x<<1|1)
    int v[N*4],f[N],a[N],m,P;ui b[N/30];
    int id(int x){return x>>5;}
    void del(int x){
        int y=id(x);
        b[y]^=(ui)1<<(x&31);
        if(!b[y]) d.mg(y,y+1);
    }
    int nxt(int x){
        ui k=b[id(x)]>>(x&31);
        if(k) return id(x)*32+(x&31)+__builtin_ctz(k);
        int t=d.nxt(id(x)+1);
        return t*32+__builtin_ctz(b[t]);
    }
    void bd(int n){
        for(P=1;P<=n+1;P<<=1);
        rep(i,1,n+1) a[i]=0;
        rep(i,1,P*2) v[i]=0;
        m=id(n+1);d.bd(m);
        rep(i,0,m) b[i]=~0u;
        b[m]=~0u>>(31-((n+1)&31));
    }
    void U(int l,int r,int k){
        for(int x=nxt(l);x<=r;x=nxt(x)) a[x]=k,del(x);
    }
    void upd(int l,int r,int k){
        l+=P-1,r+=P+1;
        for(;l^r^1;l>>=1,r>>=1){
            if(~l&1) ck(v[l^1],k);
            if(r&1) ck(v[r^1],k);
        }
    }
    int qry(int x){
        int res=a[x];
        for(x+=P;x;x>>=1) ck(res,v[x]);
        return res;
    }
}t;
void slv(int l,int r,vector<int> &Q){
    if(Q.empty()) return;
    if(l==r){
        for(int i:Q)if(f[l]<=ql[i]&&qr[i]<=g[l]) ck(ans[i],a[l]);
        return;
    }
    rep(i,l,r) pt[i].clear(),vq[i].clear(),c[i]=b[i];
    int m=l+r>>1;
    vector<int> vl,vr;
    for(int i:Q){
        int L=ql[i],R=qr[i];
        if(L<=m&&R>m) vq[R].eb(L-l+1,i),vq[L].eb(R-m,i);
        else if(R<=m) vl.eb(i);
        else vr.eb(i);
    }
    t.bd(m-l+1);
    rep(i,l,m)if(g[i]>m&&g[i]<r)
        pt[g[i]].eb(max(l,f[i])-l+1,i-l+1,a[i]);
    rep(x,l,r){
        int i=b[x];
        if(i<=m&&g[i]>=r) t.U(max(l,f[i])-l+1,i-l+1,a[i]);
    }
    per(i,r,m+1){
        for(auto [L,R,k]:pt[i]) t.upd(L,R,k);
        for(auto [L,id]:vq[i]) ck(ans[id],t.qry(L));
    }
    t.bd(r-m);
    rep(i,m+1,r)if(f[i]<=m&&f[i]>l)
        pt[f[i]].eb(i-m,min(r,g[i])-m,a[i]);
    rep(x,l,r){
        int i=b[x];
        if(i>m&&f[i]<=l) t.U(i-m,min(r,g[i])-m,a[i]);
    }
    rep(i,l,m){
        for(auto [L,R,k]:pt[i]) t.upd(L,R,k);
        for(auto [R,id]:vq[i]) ck(ans[id],t.qry(R));
    }
    int p=l,q=m+1;
    rep(i,l,r){
        int x=c[i];
        if(x<=m) b[p++]=x;
        else b[q++]=x;
    }
    slv(l,m,vl);slv(m+1,r,vr);
}
void misaka(int _ID){
    n=read(),q=read();
    rep(i,1,n) vt[i].eb(0);
    rep(i,1,n){
        int c=read(),x=vt[c].back();
        pr[i]=x,nx[x]=i,vt[c].eb(i);
    }
    rep(i,1,n) nx[vt[i].back()]=n+1;
    rep(i,1,n) V[a[i]=read()].eb(i);
    int _=0;
    per(x,n,1)for(int i:V[x]){
        b[++_]=i;
        int x=pr[i],y=nx[i];
        f[i]=x+1,g[i]=y-1;
        if(x) nx[x]=y;
        if(y<=n) pr[y]=x;
    }
    vector<int> Q;
    rep(i,1,q){
        ql[i]=read(),qr[i]=read();
        Q.eb(i);
    }
    slv(1,n,Q);
    rep(i,1,q) write(ans[i]);
}
bool __ed;
signed main(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs  ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB\n",abs(&__st-&__ed)/1024./1024);});
    #endif
    fread(__i,1,IN,stdin);
    int T=1;
    rep(i,1,T) misaka(i);
    fwrite(__o,1,__O-__o,stdout);
    return 0;
}

```
