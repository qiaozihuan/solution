### Part1 前言

CSP-S 前发题解 rp++！

当时被 T3 卡了太久没时间做 T4 了。

听别人说 T4 比 T3 更简单，或许是我策略失误？

不过这道题应该算是能够使用线段树大力维护的题。

似乎不是正解且代码较长，不过细节极少所以还是比较有价值。

### Part2 考场思路

考虑复制覆盖操作不会改变全体或和，于是整个区间最初所有数字的或和就等于初始所有数字的或和，但是最后要求所有数字相同，所以最后所有数字都会等于初始的区间或和。

因为长度为 $1$ 的区间一定合法，所以只考虑长度 $\ge2$ 的区间，不妨设等于或和的数字为 $1$，其余为 $0$。

我们需要让序列获得更多的 $1$，对于一个序列 $110$，我们可以操作一次 $[1,2],[2,3]$ 使其变为 $111$，由此类推得出只要两个相连的 $1$ 序列就合法。

对于序列 $10001$，可以操作一次 $[2,5],[1,4]$ 变为 $00011$，由此可见只要有两个 $1$，就一定合法。

考虑移动一个 $1$，形如 $010$，可以进行一次 $[1,2],[2,3]$ 操作，得到 $001$ 寻找不变量我们发现 $1$ 前后的或和不会增加。

假设 $1$ 某一边的或和等于 $1$，例如序列 $123$，我们可以做一次操作 $[2,3],[1,2]$ 得到 $133$，即获得了两个 $1$，于是可以判定其为合法。

于是猜测只有某一个 $1$ 前面或后面的或和等于 $1$ 才合法，发现可以过大样例！

于是我们得出了 $O(n^3)$ 的做法，也即我的考场得分 $28$ 分。

### Part3 基于单调性的小优化

容易发现一个区间 $[l,r]$ 如果存在一个或和等于自身的子区间合法，自己也一定合法，我们可以考虑每一个数字作为 $1$ 的贡献。

首先打一个对于或和的 ST 表，于是可以 $O(1)$ 查询区间的或和。

对于一个数 $a_x$ 二分找到最小的 $p$，最大的 $q$ 使得 $[p,x],[x,q]$ 的或和均为 $a_x$，再找到最大的 $p'$，最小的 $q'$ 使得 $[p',x),(x,q']$ 的或和等于 $a_x$，于是对于左端点在 $[p,p']$，右端点在 $[q',q]$ 之间的区间都是合法的。

这样子暴力维护就已经可以做到 $O(n^2+q)$ 了。

### Part4 扫描线线段树

这种问题的解决方法一般都会往几个方向发展，其中一个就是扫描线线段树。

具体地，我们扫右端点，对于 $r\in[q',q]$ 和 $r\in(q,n]$ 的分开考虑，具体地，前者的最优区间右端点为 $r$，后者为 $q$。

对于前者，我们可以在 $q'$ 处对 $[p,p']$ 区间加一，在 $q+1$ 处减一，然后求线段树上从 $l$ 开始第一个值不为 $0$ 的位置 $l'$，然后 $[l',r]$ 可以作为答案。

对于后者，我们可以在 $q$ 处将 $[p,p']$ 区间的最大右端点设为 $r$，这大致形如一个区间对一个一次函数取 $\max$，并且这个一次函数还形如 $y=-x+k$ 是单调的，所以可以轻松维护区间最值。

于是我们得到了本题的做法，时间 $O((n+q)\log n)$，空间 $O(n\log n+q)$，可以通过。

### Part5 后记

希望今年 CSP-S 能够通过所有自己能做出来的题目！

祝大家 CSP-S 2023 rp++！

AC 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+6,P=4.2e6+7,M=998244353;
using ll=long long;
using ul=unsigned long long;
int T,n,m,a[N],st[N][23],ans[N];
int gor(int l,int r){
    int k=__lg(r-l+1);
    return st[l+(1<<k)-1][k]|st[r][k];
}
struct dat{int l,r;};
vector<dat>ad[N],dl[N],qr[N];
void add(int l,int r,int p,int q){
    ad[p].push_back({l,r});
    dl[q].push_back({l,r});
}
#define ls x<<1
#define rs x<<1|1
namespace Zyf_SGT1{
    int tg[P],mx[P],mst,up;
    void build(int x,int l,int r){
        tg[x]=mx[x]=0;
        if(l<r){
            int md=l+r>>1;
            build(ls,l,md);
            build(rs,md+1,r);
        }
    }
    void atg(int x,int d){tg[x]+=d,mx[x]+=d;}
    void pd(int x){
        if(tg[x]){
            atg(ls,tg[x]);
            atg(rs,tg[x]),tg[x]=0;
        }
    }
    void cg(int x,int l,int r,int L,int R,int d){
        if(l>=L&&r<=R)atg(x,d);
        else{
            int md=l+r>>1;pd(x);
            if(L<=md)cg(ls,l,md,L,R,d);
            if(md<R)cg(rs,md+1,r,L,R,d);
            mx[x]=max(mx[ls],mx[rs]);
        }
    }
    void ask(int x,int l,int r){
        if(mx[x]<=0)return;
        if(l==r){mst=l;return;}
        int md=l+r>>1;pd(x);
        if(up<=md){
            ask(ls,l,md);
            if(mst)return;
        }ask(rs,md+1,r);
    }
    int qry(int L){
        mst=0,up=L,ask(1,1,n);
        return mst?mst:1e9;
    }
}
namespace Zyf_SGT2{
    int tg[P],mx[P],lc[P];
    void build(int x,int l,int r){
        tg[x]=0,mx[x]=1,lc[x]=l;
        if(l<r){
            int md=l+r>>1;
            build(ls,l,md);
            build(rs,md+1,r);
        }
    }
    void atg(int x,int d){
        mx[x]=max(mx[x],d-lc[x]+1);
        tg[x]=max(tg[x],d);
    }
    void pd(int x){
        if(tg[x]){
            atg(ls,tg[x]);
            atg(rs,tg[x]),tg[x]=0;
        }
    }
    void cg(int x,int l,int r,int L,int R,int d){
        if(l>=L&&r<=R)atg(x,d);
        else{
            int md=l+r>>1;pd(x);
            if(L<=md)cg(ls,l,md,L,R,d);
            if(md<R)cg(rs,md+1,r,L,R,d);
            mx[x]=max(mx[ls],mx[rs]);
        }
    }
    int res;
    void ask(int x,int l,int r,int L){
        if(l>=L)res=max(res,mx[x]);
        else{
            int md=l+r>>1;pd(x);
            if(L<=md)ask(ls,l,md,L),res=max(res,mx[rs]);
            else ask(rs,md+1,r,L);
        }
    }
    int qry(int l){
        res=0,ask(1,1,n,l);
        return res;
    }
}
int main(){
    ios::sync_with_stdio(false);
    int i,j,k,l,r,md,x,y,z,p,q;
    for(cin>>T>>k;T--;){
        cin>>n>>m;
        for(r=1;r<=n;++r){
            cin>>a[r];
            for(k=0;k<22;++k)st[r][k]=0;
            st[r][0]=a[r];
            for(k=1;r>>k;++k)
                st[r][k]=st[r-(1<<k-1)][k-1]|st[r][k-1];
        }
        for(x=1;x<=n;++x){
            l=1,r=x-1,p=x;
            while(l<=r){
                md=l+r>>1;
                if(gor(md,x)==a[x])p=md,r=md-1;
                else l=md+1;
            }
            l=x+1,r=n,q=x;
            while(l<=r){
                md=l+r>>1;
                if(gor(x,md)==a[x])q=md,l=md+1;
                else r=md-1;
            }
            if(!a[x]){
                add(p,x,x,q);
                continue;
            }z=q+1,l=x+1,r=q;
            while(l<=r){
                md=l+r>>1;
                if(gor(x+1,md)==a[x])z=md,r=md-1;
                else l=md+1;
            }if(z<=q)add(p,x,z,q);
            z=p-1,l=p,r=x-1;
            while(l<=r){
                md=l+r>>1;
                if(gor(md,x-1)==a[x])z=md,l=md+1;
                else r=md-1;
            }if(p<=z)add(p,z,x,q);
        }
        for(i=1;i<=m;++i){
            cin>>l>>r;
            qr[r].push_back({l,i});
        }
        Zyf_SGT1::build(1,1,n);
        Zyf_SGT2::build(1,1,n);
        for(r=1;r<=n;++r){
            for(dat at:ad[r])
                Zyf_SGT1::cg(1,1,n,at.l,at.r,1);
            for(dat at:qr[r]){
                l=Zyf_SGT1::qry(at.l);
                if(l>r)ans[at.r]=1;
                else ans[at.r]=r-l+1;
                ans[at.r]=max(ans[at.r],Zyf_SGT2::qry(at.l));
            }
            for(dat at:dl[r]){
                Zyf_SGT1::cg(1,1,n,at.l,at.r,-1);
                Zyf_SGT2::cg(1,1,n,at.l,at.r,r);
            }
        }
        for(i=1;i<=m;++i)
            printf("%d\n",ans[i]);
        for(x=1;x<=n;++x)ad[x].clear(),dl[x].clear(),qr[x].clear();
    }
    return 0;
}
```
