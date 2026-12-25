无处不在的车万众……

---

## 初步分析

首先，这个期望是假的，答案最后再除以一个方案数即可，所以就转变成了所有方案的权值之和。

题面里说了**注意**的部分告诉我们不妨利用并查集来维护连通性，每个符卡看做节点，然后兼容性看做连边，考虑暴力如何计算价值。显然，只有每一个大小大于 $1$ 的联通块内的符卡才是有价值的。设 $sum_u$ 表示以 $u$ 为祖先的连通块中所有点的 $a$ 之和，那么合并 $u$ 和 $v$ 时，会产生 $sum_u\cdot sum_v$ 的贡献，就是两个联通块中两两配对。

## 完整解法

考虑**莫队**，发现其实加入一条边是好做的，但是删去一条边很麻烦，因为不知道连通性会不会改变，故使用回滚莫队。每一次的增加贡献可以用上面的方法维护，然后回滚时就相当于在并查集中撤销一些边，用**可撤销并查集**维护即可，然后时间复杂度就是 $\mathcal O(m\sqrt m\log n)$，可过。

贴一下代码：

```cpp
constexpr int N=1e5+5,mod=1e9+7;
int n,m,q,sz;
int a[N],x[N],y[N],blk[N],ans[N];
class Nygglatho{
public:
    int l,r,id;
    void init(int _id){ l=read(),r=read(),id=_id;}
    bool operator < (const Nygglatho &as) const{
        if(blk[l]!=blk[as.l]) return blk[l]<blk[as.l];
        return r<as.r;
    }
}qs[N];

class Nikaidou{
public:
    int f[N],sz[N],sum[N],cal;
    int stku[2*N],stkc[2*N],top;
    void init(){
        for(int i=1;i<=n;i++) f[i]=i,sz[i]=1,sum[i]=a[i]%mod;
        cal=0,top=0;
    }
    int find(int u){ return u==f[u]?u:find(f[u]);}
    void merge(int u,int v){
        u=find(u),v=find(v);
        if(u==v){ stku[++top]=0,stkc[top]=cal; return;}
        if(sz[u]>sz[v]) swap(u,v);
        stku[++top]=u,stkc[top]=cal;
        cal=(cal+sum[u]*sum[v]%mod)%mod;
        f[u]=v,sz[v]+=sz[u],sum[v]=(sum[v]+sum[u])%mod;
    }
    void del(int tar){
        for(;top>tar;){
            int u=stku[top]; cal=stkc[top]; top--;
            if(u) sz[f[u]]-=sz[u],sum[f[u]]=(sum[f[u]]-sum[u]+mod)%mod,f[u]=u;
        }
    }
}D;

int fastpow(int a,int b){
    if(b==0) return 1;
    int tmp=fastpow(a,b>>1);
    if(b&1) return tmp*tmp%mod*a%mod;
    else return tmp*tmp%mod;
}

signed main(){
    n=read(),m=read(),q=read();
    for(int i=1;i<=n;i++) a[i]=read();
    for(int i=1;i<=m;i++) x[i]=read(),y[i]=read();
    sz=max(1ll,(int)sqrt(m));
    for(int i=1;i<=m;i++) blk[i]=(i-1)/sz+1;
    for(int i=1;i<=q;i++) qs[i].init(i);
    sort(qs+1,qs+q+1);
    D.init();
    int curblk=0,R=0;
    for(int i=1;i<=q;i++){
        int l=qs[i].l,r=qs[i].r,id=qs[i].id;
        int bl=blk[l],br=min(bl*sz,m);
        if(bl==blk[r]){
            D.del(0);
            for(int j=l;j<=r;j++) D.merge(x[j],y[j]);
            ans[id]=D.cal;
            D.del(0);
        }
        else{
            if(bl!=curblk){
                D.del(0);
                curblk=bl;
                R=br;
            }
            for(;R<r;) R++,D.merge(x[R],y[R]);
            int t=D.top;
            for(int j=br;j>=l;j--) D.merge(x[j],y[j]);
            ans[id]=D.cal;
            D.del(t);
        }
    }
    int inv=fastpow(n*(n-1)%mod,mod-2);
    for(int i=1;i<=q;i++) write(ans[i]*2%mod*inv%mod),writec('\n');
    chtholly();
}
```

## 后记

不知道有没有人一开始看成**节点**在 $[l,r]$ 之内的兼容性才生效？害得我调了半天发现题读错了。
