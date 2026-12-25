## 前言

亭中有奇树。

![](https://cdn.luogu.com.cn/upload/image_hosting/92dbu3t6.png)

## Solution

做这题需要一些势能线段树分析复杂度的直觉。

操作 $1$ 的暴力过程是容易的，现在考虑如何优化这个暴力。

> 第一个优化：一次性选中 $[l,r]$ 所有的最大值，并全部减去 $1$。

![](https://cdn.luogu.com.cn/upload/image_hosting/8ewsquf9.png)

如上图，相当于一次削去一层，对应地，$k$ 每次减少区间最大值个数。

> 第二个优化：一次性选中 $[l,r]$ 所有的最大值，并一次性全部**减少至区间次大值**。

![](https://cdn.luogu.com.cn/upload/image_hosting/5njj2wlq.png)

一次削掉一个长方形。

---

发现第二个优化后的一个性质是：操作后，区间内不同数的种类数会减少。

我们发现可以在这个上面设计一些势能，但这其实并不需要我们来做，因为这就是吉司机线段树。

具体地，每个操作 $1$ 中，检查区间 $[l,r]$ 的最大值 $\mathrm{vmax}$、次大值 $\mathrm{vcmax}$ 和最大值数量 $\mathrm{vmaxcnt}$。

如果 $k\ge (\mathrm{vmax}-\mathrm{vsmax})\mathrm{vmaxcnt}$，即足够将区间所有最大值全都减成次大值，则直接对整个区间 $\operatorname{checkmin}$。

否则，依据剩下的 $k$，尽可能减更多的值即可。

---

复杂度依据势能分析，应该是 $O(n\log n+q\log n)$。

## Code

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

struct info{
    long long sum;
    int val_max,val_smax,val_max_cnt;

    info():sum(0),val_max(0),val_smax(0),val_max_cnt(0){}
    info(long long _v):sum(_v),val_max(_v),val_smax(0),val_max_cnt(1){}

    friend info operator+(info x,info y){
        info v;
        v.sum=x.sum+y.sum;
        v.val_max=max(x.val_max,y.val_max);

        if(x.val_max!=v.val_max) v.val_smax=max(v.val_smax,x.val_max);
        else v.val_max_cnt+=x.val_max_cnt;
        if(x.val_smax!=v.val_max) v.val_smax=max(v.val_smax,x.val_smax);

        if(y.val_max!=v.val_max) v.val_smax=max(v.val_smax,y.val_max);
        else v.val_max_cnt+=y.val_max_cnt;
        if(y.val_smax!=v.val_max) v.val_smax=max(v.val_smax,y.val_smax);

        return v;
    }
};

struct node{
    int l,r;
    info v;
    int lz_cmin;
}t[1200010];

void pushup(int p){
    t[p].v=t[p<<1].v+t[p<<1|1].v;
}

void update_cmin(int p,int v){
    if(t[p].v.val_max<v) return;
    t[p].v.sum+=1ll*(v-t[p].v.val_max)*t[p].v.val_max_cnt;
    t[p].v.val_max=v;
    t[p].lz_cmin=min(t[p].lz_cmin,v);
}

void pushdown(int p){
    if(t[p].lz_cmin==inf) return;
    update_cmin(p<<1,t[p].lz_cmin);
    update_cmin(p<<1|1,t[p].lz_cmin);
    t[p].lz_cmin=inf;
}

void build(int l,int r,int *a,int p=1){
    t[p]={l,r,0,inf};
    if(l==r) return t[p].v=a[l],void();
    int mid=(l+r)>>1;
    build(l,mid,a,p<<1);
    build(mid+1,r,a,p<<1|1);
    pushup(p);
}

void assign(int x,int v,int p=1){
    if(t[p].l==t[p].r) return t[p].v=v,void();
    int mid=(t[p].l+t[p].r)>>1;
    pushdown(p);
    if(x<=mid) assign(x,v,p<<1);
    else assign(x,v,p<<1|1);
    pushup(p);
}

void modify_cmin(int l,int r,int v,int p=1){
    if(t[p].v.val_max<=v) return;
    if(l<=t[p].l&&t[p].r<=r&&t[p].v.val_smax<v) return update_cmin(p,v);
    int mid=(t[p].l+t[p].r)>>1;
    pushdown(p);
    if(l<=mid) modify_cmin(l,r,v,p<<1);
    if(r>mid) modify_cmin(l,r,v,p<<1|1);
    pushup(p);
}

void modify_prefix_cmin(int l,int r,int v,int &nt,int p=1){
    if(t[p].v.val_max<v||!nt) return;
    if(l<=t[p].l&&t[p].r<=r&&t[p].v.val_max_cnt<=nt){
        nt-=t[p].v.val_max_cnt;
        return modify_cmin(l,r,v-1,p);
    }
    int mid=(t[p].l+t[p].r)>>1;
    pushdown(p);
    if(l<=mid) modify_prefix_cmin(l,r,v,nt,p<<1);
    if(r>mid) modify_prefix_cmin(l,r,v,nt,p<<1|1);
    pushup(p);
}

long long query_sum(int l,int r,int p=1){
    if(l<=t[p].l&&t[p].r<=r) return t[p].v.sum;
    int mid=(t[p].l+t[p].r)>>1;
    pushdown(p);
    if(l>mid) return query_sum(l,r,p<<1|1);
    if(r<=mid) return query_sum(l,r,p<<1);
    return query_sum(l,r,p<<1)+query_sum(l,r,p<<1|1);
}

info query(int l,int r,int p=1){
    if(l<=t[p].l&&t[p].r<=r) return t[p].v;
    int mid=(t[p].l+t[p].r)>>1;
    pushdown(p);
    if(l>mid) return query(l,r,p<<1|1);
    if(r<=mid) return query(l,r,p<<1);
    return query(l,r,p<<1)+query(l,r,p<<1|1);
}

void initialise(int N,int Q,int h[]){
    build(1,N,h);
}

void cut(int l,int r,int k){
    while(k){
        info v=query(l,r);
        if(!v.val_max) break;
        if(v.val_max_cnt>k) modify_prefix_cmin(l,r,v.val_max,k);
        else{
            int tgt=max(v.val_smax,v.val_max-k/v.val_max_cnt);
            k-=(v.val_max-tgt)*v.val_max_cnt;
            modify_cmin(l,r,tgt);
        }
    }
}

void magic(int i,int x){
    assign(i,x);
}

long long int inspect(int l,int r){
    return query_sum(l,r);
}
```
:::
