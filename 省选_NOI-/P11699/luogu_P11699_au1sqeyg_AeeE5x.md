## 前言

好玩啊。

提供一种没有脑子的暴力做法。

## Solution

区间合并考虑启发式合并。

考虑拆式子，$\min(l_p,r_p)-h_p$ 拆成 $l_p+r_p-\max(l_p,r_p)-h_p$。

发现 $\max(l_p,r_p)$ 是区间 $\max$，所以只需要计算前缀 $\max$ 和后缀 $\max$ 的和就行。

合并的时候遍历小区间，尝试利用大区间的整体 $\max$ 更新自己的前后缀 $\max$，使用自己的值对大区间 $\operatorname{checkmax}$ 即可。

因为我赛时没有注意到覆盖的始终也是一段前后缀，所以我直接用了吉司机线段树。

写一个线段树二分用来找区间左右端点，写两个吉司机用来维护前后缀 $\max$，ST 表不是必须的。

时间复杂度 $O(n\log^2 n)$。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

template <typename Tp> static inline void cmax(Tp &x,Tp y){x=max(x,y);}
template <typename Tp> static inline void cmin(Tp &x,Tp y){x=min(x,y);}

class segmenttree1{
    private:
        struct node{
            int v;
        }t[400010];

    public:
        void pushup(int p){
            t[p].v=(t[p<<1].v+t[p<<1|1].v);
        }

        void build(int l,int r,int p=1){
            t[p].v=0;
            if(l==r) return t[p].v=1,void();
            int mid=(l+r)>>1;
            build(l,mid,p<<1),build(mid+1,r,p<<1|1);
            pushup(p);
        }

        void assign(int x,int v,int nowl,int nowr,int p=1){
            if(nowl==nowr) return t[p].v=v,void();
            int mid=(nowl+nowr)>>1;
            if(x<=mid) assign(x,v,nowl,mid,p<<1);
            else assign(x,v,mid+1,nowr,p<<1|1);
            pushup(p);
        }

        int query(int k,int nowl,int nowr,int p=1){
            if(nowl==nowr) return nowl;
            int mid=(nowl+nowr)>>1;
            if(k<=t[p<<1].v) return query(k,nowl,mid,p<<1);
            else return query(k-t[p<<1].v,mid+1,nowr,p<<1|1);
        }
}segs; 

class segmenttree2{
    private:
        struct node{
            long long vmin,vsmin,cntmin;
            long long sum;
            long long lz_cmax;
            node(long long _v=0):vmin(_v),vsmin(infll),cntmin(1),sum(_v),lz_cmax(-infll){}
        }t[400010];

    public:
        void pushup(int p){
            t[p].sum=t[p<<1].sum+t[p<<1|1].sum;
            t[p].vmin=min(t[p<<1].vmin,t[p<<1|1].vmin);

            t[p].vsmin=infll;
            if(t[p<<1].vmin!=t[p].vmin) cmin(t[p].vsmin,t[p<<1].vmin);
            if(t[p<<1].vsmin!=t[p].vmin) cmin(t[p].vsmin,t[p<<1].vsmin);
            if(t[p<<1|1].vmin!=t[p].vmin) cmin(t[p].vsmin,t[p<<1|1].vmin);
            if(t[p<<1|1].vsmin!=t[p].vmin) cmin(t[p].vsmin,t[p<<1|1].vsmin);

            t[p].cntmin=0;
            if(t[p<<1].vmin==t[p].vmin) t[p].cntmin+=t[p<<1].cntmin;
            if(t[p<<1|1].vmin==t[p].vmin) t[p].cntmin+=t[p<<1|1].cntmin;
        }
    
        void build(int l,int r,long long *a,int p=1){
            t[p]=0;
            if(l==r) return t[p]=a[l],void();
            int mid=(l+r)>>1;
            build(l,mid,a,p<<1),build(mid+1,r,a,p<<1|1);
            pushup(p);
        }

        void update(int p,long long v){
            if(v<t[p].vmin) return;
            t[p].sum+=(v-t[p].vmin)*t[p].cntmin;
            t[p].vmin=v;
            cmax(t[p].lz_cmax,v);
        }

        void pushdown(int p){
            if(t[p].lz_cmax!=-infll) update(p<<1,t[p].lz_cmax);
            if(t[p].lz_cmax!=-infll) update(p<<1|1,t[p].lz_cmax);
            t[p].lz_cmax=-infll;
        }

        void assign_cmax(int x,long long v,int nowl,int nowr,int p=1){
            if(nowl==nowr) return cmax(t[p].vmin,v),t[p].sum=t[p].vmin,void();
            int mid=(nowl+nowr)>>1;
            pushdown(p);
            if(x<=mid) assign_cmax(x,v,nowl,mid,p<<1);
            else assign_cmax(x,v,mid+1,nowr,p<<1|1);
            pushup(p);
        }

        void modify_cmax(int l,int r,long long v,int nowl,int nowr,int p=1){
            if(t[p].vmin>=v) return;
            if(l<=nowl&&nowr<=r&&t[p].vsmin>v) return update(p,v);
            int mid=(nowl+nowr)>>1;
            pushdown(p);
            if(l<=mid) modify_cmax(l,r,v,nowl,mid,p<<1);
            if(r>mid) modify_cmax(l,r,v,mid+1,nowr,p<<1|1);
            pushup(p);
        }

        long long query(int l,int r,int nowl,int nowr,int p=1){
            if(l<=nowl&&nowr<=r) return t[p].sum;
            int mid=(nowl+nowr)>>1;
            pushdown(p);
            if(l>mid) return query(l,r,mid+1,nowr,p<<1|1);
            if(r<=mid) return query(l,r,nowl,mid,p<<1);
            return query(l,r,nowl,mid,p<<1)+query(l,r,mid+1,nowr,p<<1|1);
        }
}seg_pre,seg_suf;

class ST{
    private:
        long long st[20][100010];

    public:
        void build(int n,long long *a){
            for(int i=1;i<=n;i++) st[0][i]=a[i];
            for(int j=1;(1<<j)<=n;j++) for(int i=1;i+(1<<j)-1<=n;i++) st[j][i]=max(st[j-1][i],st[j-1][i+(1<<(j-1))]);
        }

        long long query(int l,int r){
            int plen=__lg(r-l+1);
            return max(st[plen][l],st[plen][r-(1<<plen)+1]);
        }
}st;

int n;
long long a[100010],presum[100010];

long long merge(int ll,int lr,int rl,int rr){
    int llen=lr-ll+1,rlen=rr-rl+1;
    if(llen<rlen){
        long long vr=st.query(rl,rr);
        for(int i=ll;i<=lr;i++){
            seg_suf.assign_cmax(i,vr,1,n);
            seg_pre.modify_cmax(rl,rr,a[i],1,n);
        }
    }else{
        long long vl=st.query(ll,lr);
        for(int i=rl;i<=rr;i++){
            seg_pre.assign_cmax(i,vl,1,n);
            seg_suf.modify_cmax(ll,lr,a[i],1,n);
        }
    }
    return (seg_pre.query(ll,rr,1,n)+seg_suf.query(ll,rr,1,n))-st.query(ll,rr)*(llen+rlen)-(presum[rr]-presum[ll-1]);
}

int main(){
    // freopen("samples\\a\\2.in","r",stdin);
    // freopen("samples\\a\\a.out","w",stdout);
    // freopen("a.in","r",stdin);
    // freopen("a.out","w",stdout);
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],presum[i]=presum[i-1]+a[i];
    segs.build(1,n+1);
    seg_pre.build(1,n,a),seg_suf.build(1,n,a);
    st.build(n,a);

    for(int i=1;i<=n-1;i++){
        int pos;cin>>pos;
        int ll=segs.query(pos,1,n+1),rl=segs.query(pos+1,1,n+1);
        int lr=rl-1,rr=segs.query(pos+2,1,n+1)-1;

        segs.assign(rl,0,1,n+1);
        cout<<merge(ll,lr,rl,rr)<<"\n";
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}

/*

转化成求区间每个点的两侧最大值之和。

启发式合并直接做吧。小区间暴力更新，用小区间的数对大区间 checkmax。

简单数据结构。

7:52（22min） 会了。

8
9 1 8 1 5 2 3 6
3 3 1 3 3 2 1

[1][2][3][4][5][6][7][8]
[1][2][3,4][5][6][7][8]
[1][2][3,4,5][6][7][8]
[1,2][3,4,5][6][7][8]
[1,2][3,4,5][6,7][8]
[1,2][3,4,5][6,7,8]
[1,2][3,4,5,6,7,8]
[1,2,3,4,5,6,7,8]

为什么我写了三个线段树一个 ST 表啊。

8:53（1h27min） 写完了。还挺好写的。

*/
```
:::
