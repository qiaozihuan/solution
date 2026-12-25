这是一个无需大量数学推导纯乱搞做法。

若 $x,y$ 间的简单路径经过 $u$ 当且仅当树以 $u$ 为根时 $x,y$ 在不同子树内。

所以无解当且仅当 $d_u=1$，$d_u$ 指 $u$ 的度数。此时只有一个子树，不会经过 $u$。

离线处理询问，按照询问的 $u$ 分类。对每一个 $u$ 处理每一个子树内的答案。

容易发现，同一子树内结点答案相同。因为对于同一终点 $y$ 同一子树内结点到 $y$ 的路径要么同时经过 $u$ 要么同时不经过。

相同大小子树答案也是相同的。这些子树对称。

设 $u$ 的子树大小为 $s_1,s_2,\dots ,s_{d_u}$，设大小为 $x$ 的子树内结点答案为 $f_x$，则有 $f_x=1+\frac{x}{n-1}f_x+\sum_{i=1}^{d_u} (1-p)\frac{s_i}{n-1}f_i-(1-p)\frac{x}{n-1}f_x$。

将方程移项可以达一个线性方程组。容易想到的是直接解这个方程，得到 $f$，然后回答所有问题。

回答问题注意要进行一定的优化。例如，先求出 dfs 序，然后先判断是否在外面，然后双指针找在哪个儿子。

这个算法复杂度看似是错的，实则是对的。证明非常麻烦，见文末。

:::info[code]
<https://www.luogu.com.cn/record/296707001>

```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define mp make_pair
#define pb push_back
using namespace std;
namespace IO{
    char ibuf[(1<<20)+1],*iS,*iT;
    #if ONLINE_JUDGE
        #define getc() (iS==iT?iT=(iS=ibuf)+fread(ibuf,1,(1<<20)+1,stdin),(iS==iT?EOF:*iS++):*iS++)
    #else
        #define getc() getchar()
    #endif
    inline int r(){
        int o=1,p=0;
        char c=getc();
        while(c<'0'||c>'9'){if(c=='-')o=-1;c=getc();}
        while(c>='0'&&c<='9'){p=(p<<1)+(p<<3)+(c^48);c=getc();}
        return o*p;
    }
    inline char gc(){char q=getc();while(q<=' ')q=getc();return q;}
    inline string gs(){string s="";char g=getc();while(g<=' ')g=getc();while(g>' '){s+=g;g=getc();}return s;}
    inline void Wi(int a){
        if(a==0)return;if(a<0){a=-a;putchar('-');}
        Wi(a/10);putchar((a%10)^48);
    }
    inline void wln(int a){if(a==0)putchar('0');else Wi(a);putchar('\n');}
    inline void w(int a){if(a==0)putchar('0');else Wi(a);}
    inline void ww(int a){if(a==0)putchar('0');else Wi(a);putchar(' ');}
}
using namespace IO;
const int N=2e5+3,M=505,inf=2e18,p=998244353;
namespace D1n0{
    inline int mul(int x,int y){return x*y%p;}
    inline int ksm(int x,int y){
        int ans=1;
        while(y){
            if(y&1)ans=mul(ans,x);
            x=mul(x,x);
            y>>=1;
        }
        return ans;
    }
    inline int add(int x,int y){if(x+y>=p)return x+y-p;return x+y;}
    inline int sub(int x,int y){if(x>=y)return x-y;return x+p-y;}
    inline int div(int x,int y){return mul(x,ksm(y,p-2));}
    inline void Add(int &x,int y){x=add(x,y);}
    inline void Sub(int &x,int y){x=sub(x,y);}
    inline void Mul(int &x,int y){x=mul(x,y);}
    inline void Div(int &x,int y){x=div(x,y);}
    int n,pr,q,id[N],siz[N],dfn[N],lst[N],cnt,ans[N],sz[N];
    vector<int>ve[N];
    vector<pii>qu[N];
    int a[M][M];
    inline void dfs(int x,int fa){
        dfn[x]=++cnt;
        vector<int>son;
        for(auto i:ve[x])if(i!=fa)dfs(i,x),son.pb(i);
        lst[x]=cnt;
        ve[x]=son;
    }
    inline void work(int n){
        for(int i=1;i<=n;++i){
            int pos=i;
            for(int j=i+1;j<=n;++j)if(a[j][i])pos=j;
            if(pos!=i)swap(a[i],a[pos]);
            int x=a[i][i];
            for(int j=1;j<=n+1;++j)Div(a[i][j],x);
            for(int j=1;j<=n;++j)if(i!=j&&a[j][i]){
                int d=a[j][i];
                for(int k=i;k<=n+1;++k)Sub(a[j][k],mul(a[i][k],d));
            }
        }
    }
    inline void _(){
        n=r();pr=r();q=r();
        Div(pr,100);
        for(int i=1;i<n;++i){
            int x=r(),y=r();
            ve[x].pb(y);ve[y].pb(x);
        }
        for(int i=1;i<=q;++i){
            int x=r(),y=r();
            if(ve[y].size()<=1)ans[i]=-1;
            else qu[y].pb({x,i});
        }
        dfs(1,0);
        for(int i=1;i<=n;++i)
        if(qu[i].size()){
            int tot=0;
            vector<int>SZ;
            for(auto j:ve[i])sz[++tot]=lst[j]-dfn[j]+1,SZ.pb(sz[tot]);
            if(i!=1)sz[++tot]=n-(lst[i]-dfn[i]+1),SZ.pb(sz[tot]);
            sort(sz+1,sz+1+tot);
            tot=unique(sz+1,sz+1+tot)-sz-1;
            assert(tot<=500);
            for(int i=1;i<=tot;++i)id[sz[i]]=i;
            for(int i=1;i<=tot;++i){
                for(int j=1;j<=tot;++j)a[i][j]=0;
                a[i][tot+1]=n-1;
            }
            for(int i=1;i<=tot;++i){
                bool ck=0;
                for(auto j:SZ){
                    if(j==sz[i]){
                        if(!ck){ck=1;continue;}
                    }
                    Add(a[i][id[j]],mul(j,sub(pr,1)));
                }
                Add(a[i][i],n-1-sz[i]);
            }
            work(tot);
            sort(qu[i].begin(),qu[i].end(),[](pii x,pii y){return dfn[x.fi]<dfn[y.fi];});
            int t=0;
            for(auto [x,y]:qu[i]){
                int siz=0;
                if(dfn[x]<dfn[i]||dfn[x]>lst[i])siz=n-(lst[i]-dfn[i]+1);
                else{
                    while(dfn[x]>lst[ve[i][t]])++t;
                    siz=lst[ve[i][t]]-dfn[ve[i][t]]+1;
                }
                ans[y]=a[id[siz]][tot+1];
            }
        }
        for(int i=1;i<=q;++i)wln(ans[i]);
    }
}
signed main(){
    D1n0::_();
}
```
:::
:::info[复杂度证明]
单个结点方程数量为不同子树大小个数。设这个数为 $x$，则复杂度为 $O(x^3)$。总复杂度为 $O(\sum x^3)$。

首先，由经典结论，若可重集 $s$ 满足 $\sum _{x\in s}=n$，$s$ 中不同元素个数为 $O(\sqrt n)$ 个。

接下来进行点分治，建立点分树。

接下来考虑点分树每一个点对应的子树。设这个子树大小为 $s$，则点分树上不同子树大小个数 $X$ 个数为 $O(\sqrt s)$ 的。

回到原树。这里不同子树大小个数相较于点分树上只多了点分树祖先带来的影响。祖先只有 $O(\log n)$ 个，每一个祖先只会影响一个子树，所以，这些祖先最多只会影响 $O(\log n)$ 个子树。不同子树大小最多只有 $O(\sqrt s+\log n)$ 个。

因此，$O(\sum x^3)=O(\sum (\sqrt s+\log n)^3)=O(\sum s\sqrt s+ \sum s \log n + \sum \sqrt x \log^2 n +n\log^3 n)$。

由点分树性质得 $O(\sum s)=O(n\log n)$。带入 $O(\sum s\sqrt s) = O(n\log n\sqrt n)$，$O(\sum \sqrt s) = O(n\sqrt n)$。

总复杂度 $O(n\log n\sqrt n+n\log^3 n)$，但是远远跑不满。可以通过。
:::
