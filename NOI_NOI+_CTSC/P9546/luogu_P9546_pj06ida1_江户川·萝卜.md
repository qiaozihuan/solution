先不管修改，观察答案形式。

视 $a_i=0$ 为断边，若有断边则断开部分分别考虑。

观察边数为奇的链，起点为一端时的策略，即不断断当前边。

- 若对面断边则继续断，根据奇偶性最后对面输；
- 若对面没断，则直接返回并置边权为 $0$，对面输。

拓展得（记 $len$ 表示边数）：

- 奇链：对于任意点，左右两边至少有一条为奇链，贡献为 $len+1$。
- 偶链：一半的点左右均偶链，另一半左右均奇链，贡献为 $\frac{len}2$。
- 奇环：断环即可，同奇链，贡献为 $len$。

偶环比较特殊，考虑对最小值进行归纳。

若最小值为 $1$，则不能走这条边。走过后变成奇链的形式，此时为后手，必输。即 $1$ 成为断边。

若最小值为 $2$，则不能走这条边，否则走完后这条边权值为 $0$ 或 $1$，成为断边，转化成奇链，必输。则 $2$ 成为断边。

归纳即得，可视最小值为断边，再参考上面计算贡献即可。

总结一下，即对区间按最小值分成若干段计算权值。这是容易用线段树维护的。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int maxn=3e5+5;
int n,q,a[maxn];
inline int f(int x){return ((x&1)?x+1:(x>>1));}
struct node{
    int len,l,r,mn,tt;
    node(int len=0,int l=0,int r=0,int mn=0,int tt=0):
    len(len),l(l),r(r),mn(mn),tt(tt){}
    inline node operator +(const node&o) const{
        int M=min(mn,o.mn);
        return node(len+o.len,(mn==M?l:len+o.l),(o.mn==M?o.r:o.len+r),M,(mn==M?tt:0)+(o.mn==M?o.tt:0)+(mn==o.mn?f(r+o.l):0));
    }
}t[maxn<<2];
#define ls p<<1
#define rs p<<1|1
inline node newp(int x){return node(1,0,0,x,0);}
void build(int p,int l,int r){
    if(l==r) return t[p]=newp(a[l]),void();
    int mid=l+r>>1;build(ls,l,mid),build(rs,mid+1,r);
    t[p]=t[ls]+t[rs];
}
void modify(int p,int l,int r,int k,int w){
    if(l==r) return t[p]=newp(w),void();
    int mid=l+r>>1;
    if(k<=mid) modify(ls,l,mid,k,w);
    else modify(rs,mid+1,r,k,w);
    t[p]=t[ls]+t[rs];
}
node query(int p,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr) return t[p];
    int mid=l+r>>1;
    if(qr<=mid) return query(ls,l,mid,ql,qr);
    if(ql>mid) return query(rs,mid+1,r,ql,qr);
    return query(ls,l,mid,ql,qr)+query(rs,mid+1,r,ql,qr);
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>q;for(int i=1;i<=n;i++) cin>>a[i];
    build(1,1,n);
    while(q--){
        int op,x,y;cin>>op>>x>>y;
        if(op==1) modify(1,1,n,x,y);
        else{
            auto p=query(1,1,n,x,y);
            // cout<<p.tt<<' '<<p.len<<' '<<p.l<<' '<<p.r<<' '<<p.mn<<'\n';
            if(p.mn&&(p.len&1)) cout<<p.len<<'\n';
            else cout<<p.tt+f(p.l+p.r)<<'\n';
        }
    }
}
```
