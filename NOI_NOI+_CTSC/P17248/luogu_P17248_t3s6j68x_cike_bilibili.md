咋紫的？

对于两个 $\ge 2$ 的整数 $x,y$，有式子 $xy \ge x+y \ge x\oplus y$，所以 $\ge 2$ 的数换了不如不换，考虑 $=1$ 的数，我们显然会将其放到偶数上面让其 $+1$，容易证明贪心地每次选最小的偶数是最优的。

使用主席树维护偶数，设 $k$ 为区间 $1$ 的个数，每次线段树上二分到第 $k$ 个位置即可，树上需要维护 $\frac{x+1}{x}$ 这种东西。

你发现模数在数据范围内，也就是说 $mod-1,mod$ 没有逆元，但是如果区间有一个 $mod$ 或者说有一个 $mod-1$ 且这个 $<mod-1$ 的偶数个数 $<k$，直接输 $0$ 就好了。

注意 $mod-1$ 不应放到主席树里面，时空 $O(n \log n)$

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    const int mod=998244353;
    const int V=(1<<30)-1;
    ll Pow(ll x,ll y){
        ll ans=1,push=x;
        while(y){
            if(y&1)ans=ans*push%mod;
            push=push*push%mod;
            y>>=1;
        }
        return ans;
    }
    const int N=500005;
    int n,Q;
    int a[N];
    int cm[N],cm1[N];
    struct Segment_tree{
        #define ls tree[i].lson
        #define rs tree[i].rson
        struct tree{
            int lson,rson;
            int val,inv,cnt;
        }tree[40*N];
        int tim;
        void add(int &i,int b,int l,int r,int pos,int val,int inv){
            i=++tim,tree[i]=tree[b];
            tree[i].val=1ll*tree[i].val*val%mod,tree[i].inv=1ll*tree[i].inv*inv%mod,tree[i].cnt++;
            if(l==r)return;
            int mid=l+r>>1;
            if(mid>=pos)add(ls,tree[b].lson,l,mid,pos,val,inv);
            else add(rs,tree[b].rson,mid+1,r,pos,val,inv);
        }
        int ask(int i,int j,int l,int r,int val){
            if(l==r)return Pow(1ll*(l+1)*Pow(l,mod-2)%mod,min(val,tree[i].cnt-tree[j].cnt));
            int mid=l+r>>1;
            if(tree[ls].cnt-tree[tree[j].lson].cnt<val)return 1ll*tree[ls].val*tree[tree[j].lson].inv%mod*ask(rs,tree[j].rson,mid+1,r,val-(tree[ls].cnt-tree[tree[j].lson].cnt))%mod;
            else return ask(ls,tree[j].lson,l,mid,val);
        }
        #undef ls
        #undef rs
    }T;
    int Root[N];
    ll suf[N];
    int c[N],c0[N],c2[N];
    struct Seg2{
        #define ls (i<<1)
        #define rs (i<<1|1)
        struct tree{
            int l,r;
            int val;
        }tree[N<<2];
        void build(int i,int l,int r){
            tree[i].l=l,tree[i].r=r;
            if(l==r)return tree[i].val=(a[l]==0?1:a[l]),void();
            int mid=l+r>>1;
            build(ls,l,mid),build(rs,mid+1,r);
            tree[i].val=1ll*tree[ls].val*tree[rs].val%mod;
        }
        int ask(int i,int l,int r){
            if(tree[i].l>r||tree[i].r<l)return 1;
            if(tree[i].l>=l&&tree[i].r<=r)return tree[i].val;
            return 1ll*ask(ls,l,r)*ask(rs,l,r)%mod;
        }
    }G;
    signed main(){
        T.tree[0].val=T.tree[0].inv=1;
        n=read(),Q=read();
        for(int i=1;i<=n;i++)a[i]=read();
        G.build(1,1,n);
        for(int i=1;i<=n;i++){
            cm[i]=cm[i-1]+(a[i]==mod),cm1[i]=cm1[i-1]+(a[i]==mod-1);
            c2[i]=c2[i-1]+(a[i]>1&&!(a[i]&1)&&a[i]<mod-1);
            c[i]=c[i-1]+(a[i]==1);
            Root[i]=Root[i-1];
            c0[i]=c0[i-1];
            if(!a[i]){
                ++c0[i];
                continue;
            }
            if(!(a[i]&1)&&a[i]!=mod-1)T.add(Root[i],Root[i],1,V,a[i],(a[i]+1)*Pow(a[i],mod-2)%mod,a[i]*Pow(a[i]+1,mod-2)%mod);
        }
        while(Q--){
            int l=read(),r=read();
            if(cm[r]-cm[l-1]){
                cout<<0<<"\n";
                continue;
            }
            if(c0[r]-c0[l-1]==r-l+1){
                cout<<0<<'\n';
                continue;
            }
            int k=c[r]-c[l-1];
            if(cm1[r]-cm1[l-1]&&c2[r]-c2[l-1]<k){//会将一个 mod-1 提到 mod
                cout<<0<<'\n';
                continue;
            }
            cout<<1ll*G.ask(1,l,r)*T.ask(Root[r],Root[l-1],1,V,k)%mod<<'\n';
        }
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
