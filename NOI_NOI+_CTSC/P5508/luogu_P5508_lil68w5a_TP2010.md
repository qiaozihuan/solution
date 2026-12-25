首先，对于第一类边可以直接使用线段树优化建图来连边，要连 $O(m\log n)$ 条边，复杂度 $O(m\log ^2n)$，详细解法参考 **[P6348 [PA 2011] Journeys](https://www.luogu.com.cn/problem/P6348)**。（也有更优秀的 $O(m\log n)$ 的做法）

---

对于第二类边，考虑在 dijkstra 执行过程中进行松弛。

dijkstra 每次找到一个当前最优点时，我们要用这个点来更新其他点。第一类边可以直接更新，第二类边对其他点的更新呈绝对值函数型，考虑使用李超树。

考虑在维护堆的基础上，再加一个李超树，以 $1\sim n$ 为下标，来维护所有已出堆的点对剩余点的第二类更新情况。

每次向李超树中区间插入两条直线即可完成更新。

但是，每次我们要找当前最优点时，需要对李超树进行一个全局 min 查询。

考虑用 pushup 维护区间 min，在插入一条直线后，对每个节点的区间 min 做更新，区间的 min 可以通过左右儿子的 min 合并，还要加上当前节点存储的最优直线的影响，由于一条直线的区间 min 只会在左右端点取到，所以容易计算，三者 min 就是最终的区间 min。

其实，每个节点存储的 min 是指当前子树内所有直线的 min 而不是所有下标的 min，全局下标 min 刚好就是所有直线的 min。（不过如果要求区间下标 min，也是可以做的，通过处理永久化标记，一路合并下来也是可以的）


另外，由于李超树只存没有出堆的节点，所有要支持删除下标，这个直接给对应位置标记一下即可，然后所有的 pushup 都不参与。另外，上面说的当前节点存储的最优直线的的区间 min 只会在左右端点取到，这里要用未出堆的最靠左和最靠右的端点。维护一个区间下标 min 和 max 即可。

---

李超树区间插入或单点删除 $O(n)$ 次，建边 $O(m\log n)$ 条，复杂度 $O(m\log^2 m+n\log^2n)$。

:::info[Code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define ll long long 
#define pii pair<int,int>
#define x first
#define y second
const int N=1000005;
const ll inf=1e18;
namespace Fastio{
    #define SIZIO (1<<22)
    #define gc() (rp1==rp2&&(rp2=(rp1=buf)+fread(buf,1,SIZIO,stdin))==rp1?EOF:*rp1++)
    #define pc(c) ((wrp==wbuf+SIZIO)&&(fwrite(wbuf,1,SIZIO,stdout),wrp=wbuf),(*wrp++)=c)
    char buf[SIZIO+1],*rp1,*rp2;
    char wbuf[SIZIO+1],*wrp=wbuf;
    inline int read(){
        int d=0,f=0;char ch=gc();
        while (!isdigit(ch)) f|=(ch=='-'),ch=gc();
        while (isdigit(ch)) d=(d<<1)+(d<<3)+ch-'0',ch=gc();
        return f?-d:d;
    }
    inline void read(char &c){c=gc();while(c<33||c>126) c=gc();}
    inline void read(char *s){
        char ch=gc();
        while(ch<33||ch>126)ch=gc();
        while(ch>=33&&ch<=126) (*s++)=ch,ch=gc();
        *s=0;
    }
    inline void write(int n){
        if (n<0) n=-n,pc('-');
        int stk[35],tp=0;
        do{stk[++tp]=n%10,n/=10;}while (n);
        while (tp) pc(stk[tp--]+'0');
    } 
};using namespace Fastio;

int n,m,tot,val[N],stk[N],tp;

namespace SegmentTree_Graph{
    int h[N*20],e[N*20],ne[N*20],w[N*20],idx=1;
    inline void add(int a,int b,int c) {e[idx]=b,ne[idx]=h[a],w[idx]=c,h[a]=idx++;}
    int id1[N<<2],id2[N<<2];
    #define ls (u<<1)
    #define rs (u<<1|1)
    #define mid (l+r>>1)
    void build(int u,int l=1,int r=n){
        if (l==r) {id1[u]=id2[u]=l;return ;}
        build(ls,l,mid),build(rs,mid+1,r);
        id1[u]=++tot,add(id1[u],id1[ls],0),add(id1[u],id1[rs],0);
        id2[u]=++tot,add(id2[ls],id2[u],0),add(id2[rs],id2[u],0);
    }
    void add_edge1(int u,int ql,int qr,int p,int l=1,int r=n){
        if (ql<=l&&r<=qr) return add(p,id1[u],0),void();
        if (ql<=mid) add_edge1(ls,ql,qr,p,l,mid);
        if (qr>mid) add_edge1(rs,ql,qr,p,mid+1,r);
    }
    void add_edge2(int u,int ql,int qr,int p,int l=1,int r=n){
        if (ql<=l&&r<=qr) return add(id2[u],p,0),void();
        if (ql<=mid) add_edge2(ls,ql,qr,p,l,mid);
        if (qr>mid) add_edge2(rs,ql,qr,p,mid+1,r);
    }
};using namespace SegmentTree_Graph;

namespace LiChaoTree{
    int cnt=0;
    struct Line{
        ll k,b;int from;
        Line() {k=0,b=inf,from=0;}
        inline ll Y(int x) {return k*x+b;}
    }L[N*2];
    int s[N<<2],mx[N<<2],mn[N<<2],is[N<<2];
    pii t[N<<2];//<最优直线,点>
    inline pii mymin(pii u,pii v){return L[u.x].Y(u.y)<L[v.x].Y(v.y)?u:v;}
    inline void pushup(int u){
        is[u]=is[ls]&is[rs];
        if (is[u]){mx[u]=-1e9,mn[u]=1e9,t[u]={0,0};return ;}
        mx[u]=max(mx[ls],mx[rs]),mn[u]=min(mn[ls],mn[rs]);
        pii T=mymin({s[u],mx[u]},{s[u],mn[u]});
        t[u]=mymin(t[ls],t[rs]),t[u]=mymin(t[u],T);
    }
    void build(int u,int l=1,int r=n){
        if (l==r) return mx[u]=mn[u]=l,is[u]=s[u]=0,t[u]={s[u],l},void();
        build(ls,l,mid),build(rs,mid+1,r),pushup(u);
    }
    void insert(int u,int ql,int qr,int id,int l=1,int r=n){
        if (is[u]) return ;
        if (ql<=l&&r<=qr) {
            if (l==r) {
                if (L[id].Y(l)<L[s[u]].Y(l)) swap(s[u],id);
                t[u]={s[u],l};return ;
            }
            if (L[id].Y(mid)<L[s[u]].Y(mid)) swap(s[u],id);
            if (L[id].Y(l)<L[s[u]].Y(l)) insert(ls,ql,qr,id,l,mid);
            if (L[id].Y(r)<L[s[u]].Y(r)) insert(rs,ql,qr,id,mid+1,r);
            pushup(u);return ;
        }
        if (ql<=mid) insert(ls,ql,qr,id,l,mid);
        if (qr>mid) insert(rs,ql,qr,id,mid+1,r);
        pushup(u);
    }
    void modify(int u,int x,int l=1,int r=n){
        if (l==r) return is[u]=1,mx[u]=-1e9,mn[u]=1e9,t[u]={0,0},void();
        if (x<=mid) modify(ls,x,l,mid);else modify(rs,x,mid+1,r);pushup(u);
    }
};using namespace LiChaoTree;

namespace Dijkstra{
    #define pli pair<ll,int>
    ll d[N*20];
    int lst[N*20];
    bool vis[N*20];
    priority_queue <pli,vector<pli>,greater<pli>> q;
    inline void dijkstra(){
        for (int i=1;i<=tot;i++) d[i]=inf,vis[i]=0,lst[i]=0;
        q.push({0,1}),d[1]=0;LiChaoTree::build(1);
        while (1){
            int u=-1;
            if (!q.empty()) u=q.top().second;
            if (u!=-1&&vis[u]) {q.pop();continue;}

            pii S=t[1];
            if (u!=-1&&d[u]<=L[S.x].Y(S.y)) q.pop();
            else {
                if (S.y==0||L[S.x].from==0) break;//结束条件：堆和李超树都空了
                d[S.y]=L[S.x].Y(S.y),u=S.y,lst[u]=L[S.x].from;
            }

            if (vis[u]) continue;
            vis[u]=1;
            
            if (u<=n){
                modify(1,u);
                if (val[u]>0){
                    cnt++;
                    L[cnt].k=val[u],L[cnt].b=d[u]-1ll*u*val[u],L[cnt].from=u;
                    if (u<n) insert(1,u+1,n,cnt);

                    cnt++;
                    L[cnt].k=-val[u],L[cnt].b=d[u]+1ll*u*val[u],L[cnt].from=u;
                    if (u>1) insert(1,1,u-1,cnt);
                }
            }

            for (int i=h[u];i;i=ne[i]){
                int v=e[i];
                if (d[v]>w[i]+d[u]) 
                    d[v]=d[u]+w[i],lst[v]=u,q.push({d[v],v});
            }
        }
    }
};using namespace Dijkstra;

signed main(){
    n=tot=read(),m=read();
    for (int i=1;i<=n;i++) val[i]=read();
    SegmentTree_Graph::build(1);
    for (int i=1;i<=m;i++){
        int a=read(),b=read(),c=read(),d=read();
        add_edge2(1,a,b,++tot),add_edge1(1,c,d,++tot);
        add(tot-1,tot,read());
    }
    dijkstra(); 
    if (d[n]>=inf){puts("-1");return 0;}
    printf("%lld\n",d[n]);
    int u=n;
    do{
        if (u<=n) stk[++tp]=u;
        u=lst[u];
    }while (u!=1);
    stk[++tp]=1;printf("%d\n",tp);
    while (tp) printf("%d ",stk[tp--]);puts("");
    return0;
}
```
:::
