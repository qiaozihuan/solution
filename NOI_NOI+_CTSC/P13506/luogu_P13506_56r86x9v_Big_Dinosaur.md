令 Berlandia 照明公路构成的图为 $G_1$， Cherlandia 照明公路构成的图为 $G_2$。

首先，如果只考虑 $G_2$，若对于一条 $G_2$ 的边 $a,b$，对于任意 $c(c \neq a,b)$，对 $a,c$ 操作与 $b,c$ 操作至少有一个合法。因为，如果 $a,c$ 和 $b,c$ 两条公路中至少一条不存在，则对不存在的路操作一定不会让它不连通；而当两条都存在，删去任意一条都合法，因为这三条边构成一个环，不妨删 $a,c$，原来经过删去的边的路 $x\to \dots \to a \to c \to \dots \to y$ 都可以从环上另外两条边绕即变为 $x\to \dots \to a \to b\to c \to \dots \to y$，图仍连通。

那么，若 $G_2$ 存在一条边 $a,b$，满足 $a,b$ 在 $G_1$ 中连通，那么有一种构造方案：对于 $G_1$ 中所有连通块（$a,b$ 所在的除外），选出一个点 $c$，进行上述操作，这样就可以使全图连通。

若没有这样的边，可以通过操作变出一个：若存在 $a,b$ 是 $a,b$ 边都不在两张图中，那么对 $a,b$ 操作后就可以变成上述情况。

还有一种方案：若 $a,b$ 在 $G_1$ 中出现而在 $G_2$ 中不出现，在 $G_1$ 中删去这条边 $a,b$ 仍然连通，则对于 $a,b$ 操作后也满足条件。

可是，仍然有一些图不满足上述条件。首先，对于任意 $a,b$ 边，两张图恰好一张包含这条边，不然，就会满足前两种情况。

其次，若有一个 $G_1$ 中连通块不是完全图，那么就有在一个连通块中的两个点 $x,y$，$x,y$ 边在 $G_2$ 中，满足了第一种情况。

此外，每一个连通块大小小于等于 $2$。否则就会有符合第三种情况的边。

对于这种图，若没有大小为 $2$ 的连通块直接对任意一对点进行操作。接下来，找到一个大小为 $2$ 的连通块，设两点为 $a,b$，则考虑其他连通块，各选出一个点，依次为 $k_1,k_2,\dots k_x$，则对于第一个点进行操作 $k_1,a$，其余点操作 $k_i,b$。这样，除了 $n=3$，$G_1,G_2$ 都连通。而当 $n=3$，则无解。

:::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define ri int
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #if ONLINE_JUDGE
        #define gh() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #else
        #define gh() getchar()
    #endif
    inline int r(){
        int o=1,p=0;
        char q=gh();
        while(q<'0'||q>'9'){if(q=='-')o=-1;q=gh();}
        while(q>='0'&&q<='9'){p=(p<<1)+(p<<3)+(q^48);q=gh();}
        return o*p;
    }
    inline char gc(){char q=gh();while(q<=' ')q=gh();return q;}
    inline string gs(){string s="";char g=gh();while(g<=' ')g=gh();while(g>' '){s+=g;g=gh();}return s;}
    inline void Wi(int E){
        if(E==0)return;if(E<0){E=-E;putchar('-');}
        Wi(E/10);putchar((E%10)^48);
    }
    inline void wln(int J){if(J==0)putchar('0');else Wi(J);putchar('\n');}
    inline void w(int J){if(J==0)putchar('0');else Wi(J);}
    inline void ww(int J){if(J==0)putchar('0');else Wi(J);putchar(' ');}
}
using namespace IO;
const int N=3e5+3,inf=1e18;
namespace D1n0{
    vector<pii>ans;
    int n,m1,m2;
    pii e1[N],e2[N];
    map<pii,int>p1,p2;
    int fa[N],siz[N];
    inline int getfa(int x){if(fa[x]==x)return x;return fa[x]=getfa(fa[x]);}
    inline bool merge(int x,int y){
        x=getfa(x);y=getfa(y);
        if(x==y)return 0;
        siz[x]+=siz[y];
        fa[y]=x;return 1;
    }
    inline void upd(int x,int y){
        ans.pb({x,y});
        merge(x,y);
    }
    inline void solve(){
        n=r();m1=r();m2=r();
        p1.clear();p2.clear();
        ans.clear();
        for(ri i=1;i<=n;++i)fa[i]=i,siz[i]=1;
        pii p={-1,-1};
        for(ri i=1;i<=m1;++i){
            e1[i].fi=r();e1[i].se=r();
            p1[e1[i]]=i;
            p1[{e1[i].se,e1[i].fi}]=i;
            if(!merge(e1[i].fi,e1[i].se))p=e1[i];
        }
        for(ri i=1;i<=m2;++i){
            e2[i].fi=r();e2[i].se=r();
            p2[e2[i]]=i;
            p2[{e2[i].se,e2[i].fi}]=i;
            if(p.fi==-1&&getfa(e2[i].fi)==getfa(e2[i].se))p=e2[i];
        }
        if(p.fi!=-1&&!p2.count(p))upd(p.fi,p.se);
        if(p.fi==-1)
        for(ri i=1;i<=n;++i){
            for(ri j=i+1;j<=n;++j)
            if(!p1.count({i,j})&&!p2.count({i,j})){
                p={i,j};
                upd(i,j);break;
            }
            if(p.fi!=-1)break;
        }
        if(p.fi!=-1){
            int a=p.fi,b=p.se;
            int k=getfa(a);
            for(ri i=1;i<=n;++i)if(fa[i]==i&&i!=k){
                if(!p2.count({a,i}))upd(a,i);
                else if(!p2.count({b,i}))upd(b,i);
                else upd(a,i);
            }
        }
        else{
            if(n==3){puts("No");return;}
            int rt=0,a=0;
            for(ri i=1;i<=n;++i)if(fa[i]==i&&siz[i]==2)rt=i;
            if(!rt){
                upd(1,2);
                rt=1;
            }
            for(ri i=1;i<=n;++i)if(i!=rt&&getfa(i)==rt)a=i;
            bool fir=1;
            for(ri i=1;i<=n;++i)if(i!=rt&&fa[i]==i){
                if(fir)upd(rt,i);
                else upd(a,i);
                fir=0;
            }
        }
        puts("Yes");
        wln(ans.size());
        for(auto [i,j]:ans)ww(i),wln(j);
    }
    inline void _(){
        int T=r(),id=r();
        while(T--)solve();
    }
}
signed main(){
    D1n0::_();
}
```
:::
