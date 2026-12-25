对于固定的左端点 $i$，右端点 $j$ 右移时，区间的逆序对数不降。于是我们可以利用指针和树状数组对每个左端点 $i$ 求出满足逆序对数在 $[c,d]$ 中的合法右端点区间 $l_i,r_i$。

对于询问 $[L,R]$，即求对于 $i\in [L,R]$，$[l_i,r_i]$ 与 $[L,R]$ 的并的大小和，可以使用标记永久化的主席树实现，即对于版本 $i$，在 $[l_i,r_i]$ 区间加 $1$，查询 $R$ 版本的 $[L,R]$ 减 $L-1$ 版本的 $[L,R]$。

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
const int N=5e5+10;
int n,a[N],l[N],r[N],V,q,invalid[N];
namespace BIT{
    ll t[N];
    void init(){memset(t,0,sizeof(t));}
    int lowbit(int x){return x&-x;}
    void add(int x,int k){if(x==0)return;for(int i=x;i<=V;i+=lowbit(i)) t[i]+=k;}
    int sum(int x){int res=0;for(int i=x;i;i-=lowbit(i))res+=t[i];return res;}
}
ll c,d;
namespace PST{
    int rt[N],tot;
    struct node{
        int ls,rs;
        ll sum,tag;
    }t[N*40];
    int upd(int p,int l,int r,int nl,int nr,int k){
        t[++tot]=t[p];p=tot;
        t[p].sum+=1ll*(min(r,nr)-max(l,nl)+1)*k;
        if(nl<=l&&r<=nr) return t[p].tag+=k,p;
        int mid=(l+r)>>1;
        if(nl<=mid) t[p].ls=upd(t[p].ls,l,mid,nl,nr,k);
        if(nr>mid) t[p].rs=upd(t[p].rs,mid+1,r,nl,nr,k);
        return p;
    }
    ll query(int p,int l,int r,int nl,int nr,ll mark){
        if(nl<=l&&r<=nr) return t[p].sum+1ll*(r-l+1)*mark;
        int mid=(l+r)>>1;ll res=0;
        if(nl<=mid) res+=query(t[p].ls,l,mid,nl,nr,mark+t[p].tag);
        if(nr>mid) res+=query(t[p].rs,mid+1,r,nl,nr,mark+t[p].tag);
        return res;
    }
}
signed main(){
    // freopen("data.in","r",stdin);
    read(n,c,d);
    rep(i,1,n) read(a[i]),V=max(V,a[i]);
    ll now=0;
    rep(i,1,n){
        l[i]=l[i-1];
        if(l[i]==i-1) l[i]=i,BIT::add(a[i],1),now=0;
        while(now<c&&l[i]+1<=n){
            l[i]++;
            BIT::add(a[l[i]],1);
            now+=BIT::sum(V)-BIT::sum(a[l[i]]);
        }
        if(l[i]==n&&now<c) invalid[i]=1;
        now-=BIT::sum(a[i]-1);
        BIT::add(a[i],-1);
    }
    BIT::init();
    now=0;
    rep(i,1,n){
        r[i]=r[i-1];
        if(r[i]==i-1) r[i]=i,BIT::add(a[i],1),now=0;
        while(now<=d&&r[i]+1<=n+1){
            r[i]++;if(r[i]==n+1) break;
            BIT::add(a[r[i]],1);
            now+=BIT::sum(V)-BIT::sum(a[r[i]]);
        }
        if(r[i]<=n) now-=BIT::sum(V)-BIT::sum(a[r[i]]);
        BIT::add(a[r[i]],-1);r[i]--;

        now-=BIT::sum(a[i]-1);
        BIT::add(a[i],-1);
    }
    rep(i,1,n){
        if(!invalid[i]) PST::rt[i]=PST::upd(PST::rt[i-1],1,n,l[i],r[i],1);
        else PST::rt[i]=PST::upd(PST::rt[i-1],1,n,l[i],r[i],0);
    }
    read(q);
    rep(qwq,1,q){
        int L,R;read(L,R);
        ll ans=0;
        ans+=PST::query(PST::rt[R],1,n,L,R,0);
        if(L>1) ans-=PST::query(PST::rt[L-1],1,n,L,R,0);
        printf("%lld\n",ans);
    }
    return 0;
}
```
