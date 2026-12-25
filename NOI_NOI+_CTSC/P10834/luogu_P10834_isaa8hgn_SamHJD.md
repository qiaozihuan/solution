只考虑正方形的右上角四分之一，每一个图案用线段树维护，一段黑色 $(l,r)$ 的面积即为 $r^2-(l-1)^2$。

合并即线段树合并，但需注意如果其中一棵线段树的当前节点没有子节点，则无需 pushdown，在另一棵线段树的对应节点处理标记并返回该节点即可，答案在最深一层节点处计算。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define rep(i,k,n) for(int i=k;i<=n;++i)
#define per(i,n,k) for(int i=n;i>=k;--i)
using namespace std;
template<typename T>
inline void read(T &x){
    x=0;int f=1;char c=getchar();
    for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
    for(;isdigit(c);c=getchar()) x=(x<<3)+(x<<1)+(c-'0');
    x*=f;
}
template<typename T,typename ...Args>
inline void read(T &x,Args &...rest){read(x);read(rest...);}
const int N=1e6+10;
int n,rt[N],a[N];
namespace SGT{
    int tot;
    struct node{int ls,rs,tag;ll sum;}t[N*20];
    void lazy(int &p,int l,int r){
        if(!p) p=++tot;
        t[p].tag^=1;
        t[p].sum=1ll*r*r-1ll*(l-1)*(l-1)-t[p].sum;
    }
    void pushdown(int p,int l,int r){
        if(!t[p].tag) return;
        int mid=(l+r)>>1;
        lazy(t[p].ls,l,mid);lazy(t[p].rs,mid+1,r);
        t[p].tag=0;
    }
    void upd(int &p,int l,int r,int nl,int nr){
        if(!p) p=++tot;
        if(nl<=l&&r<=nr) return lazy(p,l,r);
        int mid=(l+r)>>1;
        pushdown(p,l,r);
        if(nl<=mid) upd(t[p].ls,l,mid,nl,nr);
        if(nr>mid) upd(t[p].rs,mid+1,r,nl,nr);
        t[p].sum=t[t[p].ls].sum+t[t[p].rs].sum;
    }
    int merge(int px,int py,int l,int r,ll &ans){
        if(!px||!py) return px+py;
        if(l==r){
            ans+=min(t[px].sum,t[py].sum);
            t[px].sum^=t[py].sum;
            return px;
        }
        int mid=(l+r)>>1;
        if(!t[px].ls&&!t[px].ls){
            ans+=min(t[px].sum,t[py].sum);
            if(t[px].tag) lazy(py,l,r);
            return py;
        }
        if(!t[py].ls&&!t[py].ls){
            ans+=min(t[px].sum,t[py].sum);
            if(t[py].tag) lazy(px,l,r);
            return px;
        }
        pushdown(px,l,r);pushdown(py,l,r);
        t[px].ls=merge(t[px].ls,t[py].ls,l,mid,ans);
        t[px].rs=merge(t[px].rs,t[py].rs,mid+1,r,ans);
        t[px].sum=t[t[px].ls].sum+t[t[px].rs].sum;
        return px;
    }
}
int main(){
    read(n);
    rep(i,1,n){
        read(a[i]);
        SGT::upd(rt[i],1,5e5,1,a[i]/2);
    }
    rep(i,1,n-1){
        int x,y;read(x,y);ll ans=0;
        rt[n+i]=SGT::merge(rt[x],rt[y],1,5e5,ans);
        printf("%lld\n",ans*4ll);
    }
    return 0;
}
```
