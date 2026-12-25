第一次独立做出集训队胡策题，感谢我的学长 xde（出题人）！虽然这只是我做的第二道胡策 /qd。

不需要脑子的做法，复杂度 $\Theta(n\log n\sqrt{n\log n})$（其实就是分块方式差了点，但常数超级小，没想到这个随便冲都能冲过）。

考虑 B 性质怎么做。

无非就是给两个排列 $p1,p2$，对 $p1_{[l,r]}$ 做加操作，对 $p2_{[l,r]}$ 求和。

容易想到构造一个排列 $p$（具体求法可以自己推一下，实在不会去参考我代码吧），使得操作可以转化为对 $p_{[l,r]}$ 加，对 $[l,r]$ 求和。

这个线段树肯定不好做，考虑分块，设块长为 $B$。

我们维护每个块的总和 $sum_i$，这样询问的时候可以快速处理整块部分。那我们需要在做加操作的时候，动态修改 $sum_i$。

考虑记 $cnt_{i,j}$ 表示前 $i$ 块中，$p_t$ 属于第 $j$ 块的下标 $j$ 的个数。整块和散块修改 $sum$ 数组都是容易的。

查询的时候散块可能不好处理，因为我懒，所以求出排列 $ip=p^{-1}$，直接树状数组区间加，查询的时候做 $\Theta(B)$ 次单点求值。

上述做法在 B 性质部分的复杂度是 $\Theta((\frac{n}{B})^2+m((\log n+B+\frac{n}{B})+(B\log n+\frac{n}{B}))$。假设 $n,m$ 同阶，则 $B$ 取 $\sqrt{\frac{n}{\log n}}$ 时最优，复杂度达到 $\Theta(n\sqrt{n\log n})$。

现在回到原题，对两棵树分别树剖，把所有操作拍到序列上，做完了，复杂度 $\Theta(n\log n\sqrt{n\log n})$。

时限非常宽松，块长取 $\sqrt n$ 都是能通过的，这个做法跑得也不算慢。

更优的分块方式是把 $p$ 也做值域分块。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int unsigned long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=2e5+5,SN=2e3+5;
int n,Q,p[N],ip[N];
int a[N],rs[N];
struct opt{
    int op,x,y,k;
};
vector<opt>opst;
namespace treesplit{
    struct tree{
        vector<int>e[N];
        int dep[N],fa[N],siz[N],son[N];
        void dfs1(int u){
            dep[u]=dep[fa[u]]+1;
            siz[u]=1;
            for (auto v:e[u]){
                if (v==fa[u])
                    continue;
                fa[v]=u;
                dfs1(v);
                siz[u]+=siz[v];
                if (siz[v]>siz[son[u]])
                    son[u]=v;
            }
        }
        int dfn[N],top[N],tip;
        void dfs2(int u){
            dfn[u]=++tip;
            if (son[u]){
                top[son[u]]=top[u];
                dfs2(son[u]);
            }
            for (auto v:e[u]){
                if (v==fa[u]||v==son[u])
                    continue;
                top[v]=v;
                dfs2(v);
            }
        }
        void init(int rt){
            dfs1(rt);
            top[rt]=rt;
            dfs2(rt);
        }
    }f,g;
    void AddPath(int x,int y,int k){
        while (f.top[x]!=f.top[y]){
            if (f.dep[f.top[x]]<f.dep[f.top[y]])
                swap(x,y); 
            opst.push_back({1,f.dfn[f.top[x]],f.dfn[x],k});
            x=f.fa[f.top[x]];
        }
        if (f.dep[x]>f.dep[y])
            swap(x,y);
        opst.push_back({1,f.dfn[x],f.dfn[y],k});
    }
    void QueryPath(int x,int y,int id){
        while (g.top[x]!=g.top[y]){
            if (g.dep[g.top[x]]<g.dep[g.top[y]])
                swap(x,y);
            opst.push_back({2,g.dfn[g.top[x]],g.dfn[x],id});
            x=g.fa[g.top[x]];
        }
        if (g.dep[x]>g.dep[y])
            swap(x,y);
        opst.push_back({2,g.dfn[x],g.dfn[y],id});
    }
}
using namespace treesplit;
namespace BIT{
    #define lb (x&-x)
    int tc[N];
    void add(int x,int k){
        for (;x<=n;x+=lb)
            tc[x]+=k;
    }
    int query(int x){
        int rs=0;
        for (;x;x-=lb)
            rs+=tc[x];
        return rs;
    }
}
using namespace BIT;
namespace BlockArray{
    #define lc(x) ((x)*B-B+1)
    #define rc(x) min(n,(x)*B)
    int bk[N],B,cnt,c[SN][SN];
    int tag[SN];
    void build(){
        B=108;
        fo(i,1,n)
            bk[i]=(i-1)/B+1;
        fo(i,1,n)
            c[bk[i]][bk[p[i]]]++;
        cnt=bk[n];
        fo(i,1,cnt)
            fo(j,1,cnt)
                c[i][j]+=c[i-1][j];
    }
    void modify(int l,int r,int k){
        add(l,k),add(r+1,-k);
        if (bk[l]==bk[r]){
            fo(i,l,r)
                tag[bk[p[i]]]+=k;
            return;
        }
        fo(i,l,rc(bk[l]))
            tag[bk[p[i]]]+=k;
        fo(i,lc(bk[r]),r)
            tag[bk[p[i]]]+=k;
        fo(i,1,cnt)
            tag[i]+=k*(c[bk[r]-1][i]-c[bk[l]][i]);
    }
    int querybk(int l,int r){
        int rs=0;
        if (bk[l]==bk[r]){
            fo(i,l,r)
                rs+=query(ip[i]);
            return rs;
        }
        rs+=querybk(l,rc(bk[l]));
        rs+=querybk(lc(bk[r]),r);
        fo(i,bk[l]+1,bk[r]-1)
            rs+=tag[i];
        return rs;
    }
}
using namespace BlockArray;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>Q;
    fo(i,1,n)
        cin>>a[i];
    fo(i,1,n-1){
        int u,v;
        cin>>u>>v;
        f.e[u].push_back(v);
        f.e[v].push_back(u);
    }
    fo(i,1,n-1){
        int u,v;
        cin>>u>>v;
        g.e[u].push_back(v);
        g.e[v].push_back(u);
    }
    f.init(1);
    g.init(1);
    fo(i,1,n)
        p[f.dfn[i]]=g.dfn[i];
    fo(i,1,n)
        ip[p[i]]=i;
    fo(i,1,Q){
        int x,y,k;
        cin>>x>>y>>k;
        AddPath(x,y,k);
        QueryPath(x,y,i);
    }
    build();
    fo(i,1,n){
        assert(1<=f.dfn[i]&&f.dfn[i]<=n);
        add(f.dfn[i],a[i]);
        add(f.dfn[i]+1,-a[i]);
        tag[bk[g.dfn[i]]]+=a[i];
    }
    for (auto i:opst){
        int op=i.op,l=i.x,r=i.y;
        if (op==1)
            modify(l,r,i.k);
        else rs[i.k]+=querybk(l,r);
    }
    fo(i,1,Q)
        cout<<rs[i]<<'\n';
    return 0;
}
```
