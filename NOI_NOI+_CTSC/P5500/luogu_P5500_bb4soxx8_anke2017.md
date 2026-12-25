UPD：修改了一些描述。

这期神了。看到 $k\le1000$ 差点想 $O(mk)$ 了。

首先，如果能执行的操作用处很大，这种 $k\le1000$ 就很难办了。所以我们只能祈祷能执行的操作的用处不大。

然后发现题目居然有不能进行操作的部分分，容易发现此时的答案一定是最长连续段长度。于是问题不弱于区间推平、区间最长连续段，这是经典的线段树问题。

然后注意到进行操作是翻转区间的前半部分和后半部分，这等价于翻转整个序列，然后将序列的一个前缀移到最后（即循环移位一次）。\
翻转序列不影响最长连续段，所以我们只要管循环移位造成的答案增加就好了。容易发现它最多就是让首尾两个连续段拼起来而已。此时我们只要取出前后两个连续段，然后尝试合并起来更新答案。


这下知道为什么女装只有 $0$ 次和 $\inf$ 次了。

:::info[Something interesting]
一定程度上，作者想这个题的时候受到了上一句话的启发。

:::

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[201010];
struct node{
    int lmx,rmx,mx;
    int lc,rc;
    int same;
};
node operator +(node a,node b){
    return node{
        (a.same&&a.rc==b.lc)?a.mx+b.lmx:a.lmx,
        (b.same&&b.lc==a.rc)?b.mx+a.rmx:b.rmx,
        max(max(a.mx,b.mx),(a.rc==b.lc?a.rmx+b.lmx:0)),
        a.lc,b.rc,(a.same&&b.same&&a.rc==b.lc)
    };
}
node _node(int x=0){
    node ans;
    ans.lmx=ans.rmx=ans.mx=1;
    ans.lc=ans.rc=x;
    ans.same=1;
    return ans;
}
struct tr{
    node v[801010];
    int tag[801010];
    #define ls (now<<1)
    #define rs ((now<<1)+1)
    #define mid ((l+r)>>1)
    __inline void push_up(int now){
        v[now]=v[ls]+v[rs];
    }
    void build(int now,int l,int r){
        tag[now]=-1;
        if(l==r)return (void)(v[now]=_node(a[l]));
        build(ls,l,mid);
        build(rs,mid+1,r);
        push_up(now);
    }
    __inline void add_tag(int now,int l,int r,int tg){
        tag[now]=tg;
        v[now].lmx=v[now].rmx=v[now].mx=r-l+1;
        v[now].lc=v[now].rc=tg;
        v[now].same=1;
    }
    __inline void push_down(int now,int l,int r){
        if(tag[now]==-1)return;
        add_tag(ls,l,mid,tag[now]);
        add_tag(rs,mid+1,r,tag[now]);
        tag[now]=-1;
    }
    void change(int now,int l,int r,int ql,int qr,int x){
        if(ql<=l&&r<=qr)return add_tag(now,l,r,x);
        push_down(now,l,r);
        if(ql<=mid)change(ls,l,mid,ql,qr,x);
        if(mid<qr)change(rs,mid+1,r,ql,qr,x);
        push_up(now);
    }
    node query(int now,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr)return v[now];
        push_down(now,l,r);
        if(ql<=mid&&mid<qr)return query(ls,l,mid,ql,qr)+query(rs,mid+1,r,ql,qr);
        if(ql<=mid)return query(ls,l,mid,ql,qr);
        if(mid<qr)return query(rs,mid+1,r,ql,qr);
        assert(false);
        return _node();
    }
}sgt;
int main(){
    ios::sync_with_stdio(false);cin.tie(0);
    int n;cin>>n;
    int m;cin>>m;
    for(int i=1;i<=n;i++)cin>>a[i];
    sgt.build(1,1,n);
    node x=sgt.v[1];
    for(int i=1;i<=m;i++){
        char op;cin>>op;
        int l,r,c;cin>>l>>r>>c;
        if(op=='Q'){
            node x=sgt.query(1,1,n,l,r);
            if(c&&x.lc==x.rc&&!x.same)cout<<max(x.mx,x.lmx+x.rmx)<<'\n';
            else cout<<x.mx<<'\n';
        }
        else sgt.change(1,1,n,l,r,c);
    }
}
```
