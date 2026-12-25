**update 2025.9.1：发现这是一篇由笔误构成的文章，已经进行了全文修正。**

**update 2025.10.2：修复一个小错误。**

**update 2025.10.30：将写成 $a_i$ 的 $v_i$ 改正了，我写这篇题解的时候到底在干啥啊喵。**

本文中因为一些原因将未割草称为垃圾。

首先有一个很容易想到的暴力 $O(n^2)$ 做法，设 $dp_{i,j}$ 表示扫描完 $i$ 后，箱子里装了 $j$ 数量垃圾的最小时间花费。

特别地，我们钦定垃圾余量不能为 $c$ ，因为此时垃圾一定会被清空，这个状态是无意义的。

考虑 $i$，设 $sum$ 表示初始箱子余量为 $0$ 时只考虑打扫完 $i$ 至少需要多少时间。

当 $v_i$ 为 $c$ 的倍数时，显然有 $dp_{i-1,0}+sum \rightarrow dp_{i,0}$。

对于 $1\leq j \leq c-1$，有 $dp_{i-1,j}+sum+v_i\rightarrow dp_{i,j}$，因为相比与余量 $0$，需要多向草坪跑一次清完最后一点。

当 $v_i$ 不为 $c$ 的倍数时，对于 $0\leq j \leq c-(v_i\bmod c)-1$，有 $dp_{i-1,j}+sum\rightarrow dp_{i,j+(v_i \bmod c)}$，因为清垃圾次数相同。

对于 $j=c-(v_i\bmod c)$，有 $dp_{i-1,j}+sum+b\rightarrow dp_{i,0}$，相比上一项要多清理一次垃圾。

对于 $c-(v_i\bmod c)+1\leq j \leq c-1$，有 $dp_{i-1,j}+sum+b+v_i\rightarrow dp_{i,0}$，相比上一项多跑一次草坪。

最后就是 $\min\{dp_{i,j}\}+b\rightarrow dp_{i,0}$，因为任意容量都可以清空。

我们发现这个转移被分为了至多三段，于是可以动态偏移下标 $0$ 的位置，再用上区间加，全局最小值和单点查询操作。

然后这些用线段树就可以全部做完啦，时间复杂度 $O(n\log V)$，因为要动态开点，代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200005
#define int long long
int n,c,b,pos,a[N],v[N];
struct Segment_tree{
    int rt,cnt,tr[N<<6],tag[N<<6],ls[N<<6],rs[N<<6];
    int query(int pos,int l,int r,int p){
        if(!p)  return 0;
        int mid=(l+r)>>1,sum=0;
        if(pos<=mid)  sum=query(pos,l,mid,ls[p]);
        else  sum=query(pos,mid+1,r,rs[p]);
        return sum+tag[p];
    }
    void update(int pos,int x,int l,int r,int &p){
        if(!p)  p=++cnt;
        if(l==r)  return tr[p]=x,tag[p]=x,void();
        int mid=(l+r)>>1;
        if(pos<=mid)  update(pos,x-tag[p],l,mid,ls[p]);
        else  update(pos,x-tag[p],mid+1,r,rs[p]);
        if(!ls[p])  tr[p]=tr[rs[p]]+tag[p];
        else if(!rs[p])  tr[p]=tr[ls[p]]+tag[p];
        else  tr[p]=min(tr[ls[p]],tr[rs[p]])+tag[p];
    }
    void update(int sl,int sr,int x,int l,int r,int &p){
        if(!p)  p=++cnt;
        if(sl<=l&&r<=sr)  return tr[p]+=x,tag[p]+=x,void();
        int mid=(l+r)>>1;
        if(sl<=mid)  update(sl,sr,x,l,mid,ls[p]);
        if(sr>mid)  update(sl,sr,x,mid+1,r,rs[p]);
        if(!ls[p])  tr[p]=tr[rs[p]]+tag[p];
        else if(!rs[p])  tr[p]=tr[ls[p]]+tag[p];
        else  tr[p]=min(tr[ls[p]],tr[rs[p]])+tag[p];
    }
}SGT;
void update(int l,int r,int sum){
    if(l>r){
        SGT.update(l,c-1,sum,0,c-1,SGT.rt);
        SGT.update(0,r,sum,0,c-1,SGT.rt);
    }
    else  SGT.update(l,r,sum,0,c-1,SGT.rt);
}
int mow(signed n,signed c,signed b,vector<signed> &aa,vector<signed> &vv){
    ::n=n,::c=c,::b=b;
    for(int i=1;i<=n;i++)  a[i]=aa[i-1];
    for(int i=1;i<=n;i++)  v[i]=vv[i-1];
    for(int i=1;i<=n;i++){
        int ned=v[i]/c,hs=v[i]%c,sum=(ned+1)*a[i]+ned*b;
        if(!hs){
            update(pos,pos,sum-a[i]);
            if(c!=1)  update((pos+1)%c,(pos+c-1)%c,sum);
        }
        else{
            update(pos,(pos+c-1-hs)%c,sum);
            update((pos+c-hs)%c,(pos+c-hs)%c,sum+b);
            if(hs!=1)  update((pos+c-hs+1)%c,(pos+c-1)%c,sum+a[i]+b);
        }
        pos=(pos-hs+c)%c;
        int dp=SGT.query(pos,0,c-1,SGT.rt);
        if(SGT.tr[1]+b<dp)  SGT.update(pos,SGT.tr[1]+b,0,c-1,SGT.rt);
    }
    return min(SGT.query(pos,0,c-1,SGT.rt),SGT.tr[1]+b);
}
```
