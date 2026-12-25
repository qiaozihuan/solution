讲一个 vp 时的神秘做法。

首先这个题看起来就不好 polylog，考虑根号。

首先，这种问题可以通过树链剖分转化为序列上问题。

考虑接下来怎么做，按照 DFS 序进行序列分块，设块长为 $B$，则每次修改会涉及到 $O(\dfrac{n}{B})$ 个整块和 $O(B\log n)$ 个散块。

接下来把查询的贡献拆成初始 $a$ 的贡献，整块的贡献和散块的贡献。第一部分可以通过简单的树上前缀和解决。

先考虑散块的贡献。这一部分相当于路径加单点查询，使用上文的分块方法维护，修改复杂度 $O(\dfrac{n}{B}+B\log n)$，查询复杂度 $O(1)$。可以通过标记永久化来减小常数。

接下来是整块的贡献，先使用 bitset 预处理哪些查询会涉及到第 $i$ 个整块，然后逐块处理。

对于每一个块，先对第一棵树做树上前缀和，这样每次修改时可以快速求出有多少个当前块内的数会被影响。然后就可以维护这一块整体的答案了。对于每一个块复杂度为 $O(n+q)$。

对于求树上前缀和的部分，可以直接按 DFS 序求，可以规避掉 DFS，减小常数。

这样就做完了，总复杂度 $O(qB\log n+\dfrac{nq+n^2}{B})$，取 $B=\sqrt \dfrac{n}{\log n}$ 可以得到复杂度 $O((n+q)\sqrt{n\log n})$。

不过由于树链剖分的小常数，所以 $B$ 可能要取到近似 $O(\sqrt n)$ 的量级，下面代码中 $B$ 取的 $200$。

代码：

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
const int N=2e5+10,B=200,BC=N/B;
ull a[N],qv[N];
int qx[N],qy[N],qw[N],n,q;
struct Tree{
    vector<int> E[N];
    int fa[N],dep[N],dfn[N],idfn[N],siz[N],hs[N],top[N],dc=0;
    void pdfs(int u,int pa){
        fa[u]=pa;dep[u]=dep[pa]+1;siz[u]=1;hs[u]=0;
        for(auto v:E[u]){
            if(v==pa) continue;
            pdfs(v,u);siz[u]+=siz[v];
            if(siz[v]>siz[hs[u]]) hs[u]=v;
        }
    }
    void pdfs2(int u,int pa,int tp){
        dfn[u]=++dc;idfn[dc]=u;top[u]=tp;
        if(hs[u]) pdfs2(hs[u],u,tp);
        for(auto v:E[u]){
            if(v==pa||v==hs[u]) continue;
            pdfs2(v,u,v);
        }
    }
    void init(){
        pdfs(1,0);pdfs2(1,0,1);
    }
    void read_edges(int n){
        for(int i=1;i<n;i++){
            int u,v;cin>>u>>v;
            E[u].push_back(v);
            E[v].push_back(u);
        }init();
    }
}T1,T2;
int bel[N],L[N],R[N];ull ans[N];
bitset<N> qc[BC+10];
ull sum1[BC+10],sum2[N];
void upd(int x,int y,ull k){
    if(bel[x]==bel[y]){
        for(int i=x;i<=y;i++) sum2[i]+=k;
    }else{
        for(int i=x;i<=R[bel[x]];i++) sum2[i]+=k;
        for(int i=L[bel[y]];i<=y;i++) sum2[i]+=k;
        for(int i=bel[x]+1;i<=bel[y]-1;i++) sum1[i]+=k;
    }
}
inline ull qry(int x){
    int id=T1.dfn[T2.idfn[x]];
    return sum1[bel[id]]+sum2[id];
}
ull qry(int x,int y,int id){
    ull ans=0;
    if(bel[x]==bel[y]){
        for(int i=x;i<=y;i++) ans+=qry(i);
    }else{
        for(int i=x;i<=R[bel[x]];i++) ans+=qry(i);
        for(int i=L[bel[y]];i<=y;i++) ans+=qry(i);
        for(int i=bel[x]+1;i<=bel[y]-1;i++) qc[i].set(id,1);
    }return ans;
}
ull sum[N];
void solve(int idx){
    for(int i=1;i<=n;i++){
        int id=T1.idfn[i],par=T1.fa[id];
        sum[id]=sum[par];
        int bl=bel[T2.dfn[id]];
        if(bl==idx) sum[id]++;
    }
    ull now=0;
    for(int i=1;i<=q;i++){
        ull val=sum[qx[i]]+sum[qy[i]]-sum[qw[i]]-sum[T1.fa[qw[i]]];
        now+=val*qv[i];if(qc[idx].test(i)) ans[i]+=now;
    }
}
int main(){
    //freopen("mist.in","r",stdin);
    //freopen("mist.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++) cin>>a[i];
    T1.read_edges(n);T2.read_edges(n);
    for(int i=1;i<=q;i++){
        cin>>qx[i]>>qy[i]>>qv[i];
    }
    for(int i=1;i<=n;i++) bel[i]=(i-1)/B+1;
    for(int i=1;i<=bel[n];i++) L[i]=(i-1)*B+1,R[i]=min(i*B,n);
    for(int i=1;i<=n;i++){
        int id=T2.idfn[i],par=T2.fa[id];
        sum[id]=sum[par]+a[id];
    }
    for(int i=1;i<=q;i++){
        int x,y;
        x=qx[i],y=qy[i];
        while(T1.top[x]!=T1.top[y]){
            if(T1.dep[T1.top[x]]<T1.dep[T1.top[y]]) swap(x,y);
            upd(T1.dfn[T1.top[x]],T1.dfn[x],qv[i]);x=T1.fa[T1.top[x]];
        }if(T1.dep[x]<T1.dep[y]) swap(x,y);
        upd(T1.dfn[y],T1.dfn[x],qv[i]);qw[i]=y;
        x=qx[i],y=qy[i];
        while(T2.top[x]!=T2.top[y]){
            if(T2.dep[T2.top[x]]<T2.dep[T2.top[y]]) swap(x,y);
            ans[i]+=qry(T2.dfn[T2.top[x]],T2.dfn[x],i);
            ans[i]+=sum[x]-sum[T2.fa[T2.top[x]]];x=T2.fa[T2.top[x]];
        }if(T2.dep[x]<T2.dep[y]) swap(x,y);
        ans[i]+=qry(T2.dfn[y],T2.dfn[x],i);ans[i]+=sum[x]-sum[T2.fa[y]];
    }
    for(int i=1;i<=bel[n];i++) solve(i);
    for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
    return 0;
}

```
