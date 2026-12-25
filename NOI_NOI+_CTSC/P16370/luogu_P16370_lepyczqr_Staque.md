我是奶龙。

首先有简单 dp，设 $f_{i}$ 为打完 $1$ 到 $i-1$，剩余的最大值。

为了方便转移，我们不妨把剑整理一下，发现对于二元组 $(i,j)$，如果 $s_i\ge s_j$ 且 $c_i\le c_j$ 那么 $j$ 一定是不优的，消除这些不优的剑之后剩下的按 $c$ 从小到大排，那么 $s$ 也是单调递增的。

到这里 $n^2$ 转移就呼之欲出了，只需要在这个序列上二分出第一个能打败怪物的剑即可，设 $P_{l,r}$ 为能打败 $[l,r]$ 中怪物的价格最小的剑的编号。

$$f_{i}-c_{P_{i,j-1}}+\sum_{k=i}^{j-1}r_k\to f_{j}$$

这个肯定要优化，发现对于同一个左端点 $i$，其 $P$ 随右端点右移单调不降，经常做比赛的小朋友们都知道，我们可以使用单调栈暴力维护连续段然后用线段树维护贡献即可。

但是还有一些转移点可能会在中途因为无法支付而失效，同样因为一个左端点的花费单调不降，所以这个点删去之后无法添加，考虑再开一棵线段树维护左端点的 $f_i-P_{i,j}$，每次改变花费的时候线段树暴力剪枝删去贡献，然后这个题就做完了。

时间复杂度 $O(n\log n)$，空间复杂度 $O(n)$。

::::success[AC Code]
```
#include<bits/stdc++.h>
bool MED;
namespace IO_Staque{
    #define i128 __int128
    #define i64 long long
    #define u64 unsigned long long
    #define u32 unsigned int
    #define ld long double
    #define PII pair<int,int>
    #define fi first
    #define se second
    #define il inline
    #define inf 0x3f3f3f3f
    #define inf64 0x3f3f3f3f3f3f3f3fll
    #define rep(i,j,k) for(int (i)=(j);(i)<=(k);(i)++)
    #define per(i,j,k) for(int (i)=(j);(i)>=(k);(i)--)
    #define debug(...) fprintf(stderr,__VA_ARGS__)
    #define pb push_back
    #define mkp make_pair
    #define SIZ(x) ((int)x.size())
    #define clr(x,y) memset((x),(y),sizeof(x))
    #define popcnt(x) __builtin_popcount((x))
    void Fopen(){freopen("x.in","r",stdin);freopen("x.out","w",stdout);}
    template<typename T,typename U>il bool gmin(T &x,const U &y){return x>y?(x=y,1):0;}
    template<typename T,typename U>il bool gmax(T &x,const U &y){return x<y?(x=y,1):0;}
    template<typename T>il void read(T &x){
        char c=getchar();
        T f=0,w=0;
        for(;c<'0'||c>'9';c=getchar())f|=(c=='-');
        for(;c>='0'&&c<='9';c=getchar())w=(w<<3)+(w<<1)+(c^48);
        x=(f?-w:w);
    }
}
using namespace IO_Staque;
using namespace std;
const int N=500005,K=20;
int n,m,k,x,w[N],c[N],delque[N],len;
i64 f[N],pre[N];
struct node{int l,r,x;}stk[N];
struct item{i64 x,y;}b[N],a[N];
struct segtree{
    i64 mx[N<<2],tg[N<<2];
    segtree(){
        memset(mx,0,sizeof mx);
        memset(tg,0,sizeof tg);
    }
    il void pushtag(int u,i64 x){
        mx[u]+=x,tg[u]+=x;
    }
    il void pushdown(int u){
        if(!tg[u])return;
        pushtag(u<<1,tg[u]),pushtag(u<<1|1,tg[u]),tg[u]=0;
    }
    il void pushup(int u){
        mx[u]=max(mx[u<<1],mx[u<<1|1]);
    }
    void update(int u,int l,int r,int L,int R,i64 p){
        if(l>=L&&r<=R)return pushtag(u,p),void();
        int mid=l+r>>1;
        pushdown(u);
        if(L<=mid)update(u<<1,l,mid,L,R,p);
        if(R>mid)update(u<<1|1,mid+1,r,L,R,p);
        pushup(u);
    }
    i64 qry(int u,int l,int r,int L,int R){
        if(l>=L&&r<=R)return mx[u];
        int mid=l+r>>1;
        i64 res=-inf64;
        pushdown(u);
        if(L<=mid)gmax(res,qry(u<<1,l,mid,L,R));
        if(R>mid)gmax(res,qry(u<<1|1,mid+1,r,L,R));
        return res;
    }
}st;
struct segtree2{
    i64 mi[N<<2],tg[N<<2];
    segtree2(){
        memset(mi,0,sizeof mi);
        memset(tg,0,sizeof tg);
    }
    il void pushtag(int u,i64 x){
        mi[u]+=x,tg[u]+=x;
    }
    il void pushdown(int u){
        if(!tg[u])return;
        pushtag(u<<1,tg[u]),pushtag(u<<1|1,tg[u]),tg[u]=0;
    }
    il void pushup(int u){
        mi[u]=min(mi[u<<1],mi[u<<1|1]);
    }
    void update(int u,int l,int r,int L,int R,i64 p){
        if(l>=L&&r<=R)return pushtag(u,p),void();
        int mid=l+r>>1;
        pushdown(u);
        if(L<=mid)update(u<<1,l,mid,L,R,p);
        if(R>mid)update(u<<1|1,mid+1,r,L,R,p);
        pushup(u);
    }
    void del(int u,int l,int r){
        if(mi[u]>=0)return;
        if(l==r){
            delque[++len]=l,mi[u]=inf64;
            return;
        }
        int mid=l+r>>1;
        pushdown(u);
        del(u<<1,l,mid),del(u<<1|1,mid+1,r);
        return pushup(u),void();
    }
}st2;
il int qry(i64 x){
    int l=1,r=m,mid,res=0;
    while(l<=r){
        mid=l+r>>1;
        if(a[mid].y>=x)res=mid,r=mid-1;
        else l=mid+1;
    }
    return res;
}
bool MST;
signed main(){
    read(n),read(m),read(k),read(x);
    rep(i,1,n){
        read(w[i]),read(c[i]);
        pre[i]=pre[i-1]+c[i];
    }
    rep(i,1,m)read(b[i].y),read(b[i].x);
    sort(b+1,b+1+m,[&](item a,item b){
        if(a.x==b.x)return a.y>b.y;
        return a.x<b.x;
    });
    int nowm=m,mxw=0;m=0;
    rep(i,1,nowm){
        if(b[i].y<=mxw)continue;
        mxw=b[i].y,a[++m]=b[i];
    }
    a[++m]={inf64,inf64};
    int top=1,fl=1;f[1]=x;
    stk[1]={1,1,qry(w[1])};
    if(x-a[stk[1].x].x<0)fl=0;
    st.update(1,1,n,1,1,x+c[1]-a[stk[1].x].x);
    st2.update(1,1,n,1,1,x-a[stk[1].x].x);
    for(int i=2;i<=n+1;i++){
        f[i]=st.qry(1,1,n,max(1,i-k),i-1);
        if(i==n+1)continue;
        st.update(1,1,n,i,i,f[i]);
        st2.update(1,1,n,i,i,f[i]);
        int lst=i;
        while(top){
            if(a[stk[top].x].y>=w[i])break;
            node now=stk[top];
            st.update(1,1,n,now.l,now.r,a[now.x].x);
            st2.update(1,1,n,now.l,now.r,a[now.x].x);
            lst=now.l,top--;
        }
        int nw=qry(w[i]);
        st.update(1,1,n,lst,i,-a[nw].x);
        st.update(1,1,n,1,i,c[i]);
        st2.update(1,1,n,lst,i,-a[nw].x);
        stk[++top]={lst,i,nw};
        len=0,st2.del(1,1,n);
        rep(i,1,len)st.update(1,1,n,delque[i],delque[i],-inf64);
    }
    fl&=(f[n+1]>=0);
    if(fl)cout<<"Yes\n";
    else cout<<"No\n";
    debug("MEMO:%.3lfMB\n",(&MED-&MST)/1048576.0);
    debug("TIME:%.3Lfs\n",(ld)clock()/CLOCKS_PER_SEC);
}
```
::::
