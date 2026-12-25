嘟嘟嘟，思维题。

因为有操作 2，故先考虑操作 1 对前面客人的影响，就是加 $k$ 或者乘 2。所以需要维护区间加区间乘，那不就是 [P3373](https://www.luogu.com.cn/problem/P3373) 吗。

好，现在考虑处理操作 3，这个就直接考虑倒推回去。如果这次 $k=0$，判断是否是奇数，是的话答案就是这个，否则直接除以二。如果 $k\ne 0$，就看到前一个 $k=0$ 之内所有 $k$ 的和，小于 $x$ 直接跳，否则二分出答案（这个在读入的时候处理一下）。因为 $k=0$ 时都要除以二，所以复杂度时 $O(\log q)$。

总的复杂度是 $O(q\log q)$。

### code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define dep(i,r,l) for(int i=(r);i>=(l);i--)
#define ls (u<<1)
#define rs (u<<1|1)
using namespace std;
const int N=3e5+15,mod=1e9+7,MX=3e5;
namespace I_O {
//快读
} using namespace I_O;

int q,G;ll s[N];
struct node{
    int k,lt,s;
}a[N];
struct tree{
    int l,r,f1,f2;
}t[N<<3];

int add(int x,int y){x+=y;return x>=mod?x-mod:x;}

void down(int u){
    t[ls].f1=add(1ll*t[ls].f1*t[u].f2%mod,t[u].f1);
    t[rs].f1=add(1ll*t[rs].f1*t[u].f2%mod,t[u].f1);
    t[ls].f2=(1ll*t[ls].f2*t[u].f2)%mod;
    t[rs].f2=(1ll*t[rs].f2*t[u].f2)%mod;
    t[u].f2=1,t[u].f1=0;
}

void build(int u,int l,int r){
    t[u].l=l,t[u].r=r,t[u].f2=1;
    if(l==r) return ;
    int mid=(l+r)>>1;
    build(ls,l,mid),build(rs,mid+1,r);
}

void update(int u,int l,int r,int x){
    if(l<=t[u].l&&t[u].r<=r){
        if(x) t[u].f1=add(t[u].f1,x);
        else t[u].f1=2ll*t[u].f1%mod,t[u].f2=2ll*t[u].f2%mod;
        return ;
    }
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(l<=mid) update(ls,l,r,x);
    if(r>mid) update(rs,l,r,x);
}

int query(int u,int x,int v,int k){
    if(t[u].l==t[u].r){
        if(k==0) return add(1ll*(2*v-1)*t[u].f2%mod,t[u].f1);
        return add(1ll*(v-1)*t[u].f2%mod,t[u].f1);
    }
    down(u);
    int mid=(t[u].l+t[u].r)>>1;
    if(x<=mid) return query(ls,x,v,k);
    else return query(rs,x,v,k);
}

signed main(){
    cin>>q;int lt=0,pre=0;
    build(1,0,q);a[0].k=1;
    while(q--){
        int opt;cin>>opt;
        if(opt==1){
            int k;cin>>k;
            update(1,0,G,k);
            a[++G]={k,lt,pre};
            if(k) pre=G;else lt=G;
            s[G]=s[G-1]+k;
        }else if(opt==2){
            int g,x;cin>>g>>x;
            cout<<query(1,g,x,a[g].k)<<'\n';
        }else{
            int x;cin>>x;
            int d=G,ans=0;
            if(a[d].k==0){if(x&1) ans=d;else x>>=1;}
            else if(a[d].k>x) ans=d;
            while(!ans&&d){
                if(x==0){ans=a[d].s;break;}
                if(s[d]-s[a[d].lt]>x){ans=lower_bound(s,s+d+1,s[d]-x)-s;break;}
                x-=s[d]-s[a[d].lt];
                d=a[d].lt;
                if(x&1){ans=d;break;}
                x>>=1;
            }
            cout<<ans<<'\n';
        }
    }
    return 0;
}
```
