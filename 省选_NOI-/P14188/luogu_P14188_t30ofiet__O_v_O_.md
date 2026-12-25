显然考虑按位贪心，首先把整个区间的按位与求出来，然后从高位到低位考虑能否把一个 $0$ 变成 $1$。发现这种事可能发生的条件是区间中仅有一个数该位为 $0$。于是线段树二分找出区间第一个该位为 $0$ 的数，计算把它去掉后的区间与，判断是否满足条件即可。复杂度 $O(n\log^2 n)$，无法通过。

考虑把“区间中是否仅有一个数满足某位为 $0$”的信息放到线段树上记录，我们发现这个信息是容易合并的。于是询问时我们可以轻松找到第一个可以 $0$ 变成 $1$ 的位，然后线段树二分找到这个唯一的该位为 $0$ 的数，输出区间去掉这个数后的与和即可。如果没有可以 $0$ 变 $1$ 的位直接就输出区间与。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lid id<<1
#define rid id<<1|1
const int N=1e6+5,M=(1ull<<63)-1;
int n,q,a[N];
struct s_t{int l,r,s,p,la;}tr[N*4];
s_t mg(s_t x,s_t y){
    s_t re;re.l=x.l,re.r=y.r,re.la=M;
    re.s=x.s&y.s,re.p=(x.p&y.s)|(y.p&x.s);
    return re;
}
void pu(int id){
    tr[id].s=tr[lid].s&tr[rid].s;
    tr[id].p=(tr[lid].p&tr[rid].s)|(tr[rid].p&tr[lid].s);
}
void pd(int id){
    if(tr[id].la==M)return;
    int x=tr[id].la;tr[id].la=M;
    tr[lid].s&=x,tr[rid].s&=x;
    tr[lid].p&=x,tr[rid].p&=x;
    tr[lid].la&=x,tr[rid].la&=x;
    if(tr[lid].l==tr[lid].r)tr[lid].p=tr[lid].s^M;
    if(tr[rid].l==tr[rid].r)tr[rid].p=tr[rid].s^M;
}
void bd(int id,int l,int r){
    tr[id].l=l,tr[id].r=r,tr[id].la=M;
    if(l==r){
        tr[id].s=a[l],tr[id].p=a[l]^M;
        return;
    }
    int mi=l+r>>1;
    bd(lid,l,mi),bd(rid,mi+1,r),pu(id);
}
void md(int id,int l,int r,int x){
    if(tr[id].l==l&&tr[id].r==r){
        tr[id].la&=x,tr[id].s&=x,tr[id].p&=x;
        if(l==r)tr[id].p=tr[id].s^M;
        return;
    }
    int mi=tr[id].l+tr[id].r>>1;pd(id);
    if(r<=mi)md(lid,l,r,x);
    else if(l>mi)md(rid,l,r,x);
    else md(lid,l,mi,x),md(rid,mi+1,r,x);
    pu(id);
}
void md1(int id,int x,int v){
    if(tr[id].l==tr[id].r){
        tr[id].s=v,tr[id].p=v^M;
        return;
    }
    int mi=tr[id].l+tr[id].r>>1;pd(id);
    md1(x<=mi?lid:rid,x,v),pu(id);
}
s_t qr(int id,int l,int r){
    if(l>r)return {0,0,M,0,M};
    if(tr[id].l==l&&tr[id].r==r)return tr[id];
    int mi=tr[id].l+tr[id].r>>1;pd(id);
    if(r<=mi)return qr(lid,l,r);
    if(l>mi)return qr(rid,l,r);
    return mg(qr(lid,l,mi),qr(rid,mi+1,r));
}
int q1(int id,int l,int r,int x){
    if(tr[id].l==tr[id].r)return tr[id].r;
    int mi=tr[id].l+tr[id].r>>1;pd(id);
    if(r<=mi)return q1(lid,l,r,x);
    if(l>mi)return q1(rid,l,r,x);
    if(qr(lid,l,mi).s&(1ull<<x))return q1(rid,mi+1,r,x);
    return q1(lid,l,mi,x);
}
signed main(){
    ios::sync_with_stdio(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    bd(1,1,n);
    while(q--){
        int op,l,r,s,x;cin>>op;
        if(op==1)cin>>l>>r>>x,md(1,l,r,x);
        else if(op==2)cin>>s>>x,md1(1,s,x);
        else{
            cin>>l>>r;int su=qr(1,l,r).p,po=-1;
            for(int i=62;i>=0;i--)
                if(su&(1ull<<i)){po=i;break;}
            if(po==-1)cout<<qr(1,l,r).s<<'\n';
            else{
                int k=q1(1,l,r,po);
                cout<<(qr(1,l,k-1).s&qr(1,k+1,r).s)<<'\n';
            }
        }
    }
    return 0;
}
```
