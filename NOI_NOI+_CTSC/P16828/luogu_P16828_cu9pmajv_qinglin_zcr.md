$O(n^2\log n)$ 做法：

先固定出发点为根，考虑树形 dp。

令 $f_x$ 表示 $x$ 子树中行走的方案，$i$ 表示 $x$ 子节点。从 $x$ 出发，所有子树内部任意走，子树行走的顺序任意排列，称 $deg_x$ 表示 $x$ 子节点的个数，则有：

$$
f_x=deg_x!\times\prod_{i\in \operatorname{subtree}(x)} f_i
$$

令 $dp_x$ 表示 $x$ 子树内方案数，则选择点对的方案有 $3$ 类：

- 点对在同一子树内。
- 点对中一个点为 $x$。
- 点对分别在两个子树中。

点对在同一子树内时，对于每个子树，考虑其方案数 $dp_i$。把一种子树中的合法方案放在 $x$ 子树上，是把 $i$ 这个子节点与其他子树任意排列，这种情况的方案总数为：

$$
\sum dp_i\times \frac{f_x}{f_i}
$$

点对中一个点为 $x$ 时，第一个遍历到的点一定是 $x$，则要求第二个点小于 $x$。令 $g_x$ 表示 $x$ 子树中小于 $x$ 的点数，这种情况的方案总数为：

$$
g_x\times f_x
$$

求 $g$ 的方法是 [P3605 [USACO17JAN] Promotion Counting P](https://www.luogu.com.cn/problem/P3605)。维护一个权值树状数组表示当前经过哪些点，出节点时小于 $x$ 的个数减去进入时的个数即为子树中的个数。

点对分别在两个子树中时，令 $cnt_x$ 表示在 $x$ 两个不同子树中选两个点的方案数，有：

$$
cnt_x=\frac{(siz_x-1)(siz_x-2)-\sum siz_i(siz_i-1)}{2}
$$

要满足所选点对的顺序合法，发现合法的遍历顺序和不合法的数量相等。所以总方案除以 $2$ 即为合法方案。这部分方案数为：

$$
cnt_x\times \frac{f_x}{2}
$$

总 dp 转移式为：

$$
\begin{aligned}
dp_x &=\sum dp_i\times \frac{f_x}{f_i}+g_x\times f_x+cnt_x\times \frac{f_x}{2}\\
&=f_x\times(\sum \frac{dp_x}{f_i}+g_x+\frac{cnt_x}{2})
\end{aligned}
$$

---

再加一个换根即可得到 $O(n\log n)$ 做法。

考虑转移根时所需量的变化，需要维护 $dp,f,g,cnt$ 四个量。

对于 $g$，当根从 $x$ 变为 $i$ 时，$i$ 变成新的根，$i$ 子树中包含所有编号，$g_i=i-1$。$g_x$ 要减去 $i$ 子树中小于 $x$ 的数，令 $detg_i$ 表示 $i$ 子树中小于 $fa_i$ 的个数，则可以用与 $g$ 一样的方法差分求出。

其余量的换根是简单的。

于是可以得到下面这份极其丑陋的代码：

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#ifdef __unix__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define rep(i,b,e) for(int i=(b);i<=(e);i++)
#define repd(i,b,e) for(int i=(b);i>=(e);i--)
#define repi(x,it) for(auto it:x)
#define all(x) x.begin(),x.end()
inline int in(){
    int r=0;bool f=0;char c=gc();
    while(c<'0'||c>'9')f|=(c=='-'),c=gc();
    while(c>='0'&&c<='9')r=r*10+(c-'0'),c=gc();
    return f?-r:r;
}
inline void out(int x){
    if(x<0)pc('-'),x=-x;
    if(x<10)pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
const int N=5e5+5;
const int M=1e9+7;
int mpow(int x,int a){
    int r=1;
    while(a){
        if(a&1)r=r*x%M;
        x=x*x%M;a>>=1;
    }
    return r;
}
int inv(int x){return mpow(x,M-2);}
int fac[N];
int n;int a[N];
vector<int>G[N];
int fa[N];int ans;
const int INV2=500000004;
int deg[N],siz[N];
int f[N],dp[N],g[N];
//f:子树遍历顺序数
//dp：方案数
//g:x子树中>x的节点数
int h[N];//h=dp/f
int detg[N];//g子树中<fa[g]的个数
void dfs(int x){
    repi(G[x],it)if(it!=fa[x])
        fa[it]=x,dfs(it);
}
int cnt[N];
void solve(int x){
    f[x]=1;siz[x]=1;
    repi(G[x],it)if(it!=fa[x]){
        solve(it);
        f[x]=f[x]*f[it]%M;
        cnt[x]=(cnt[x]+siz[it]*(siz[x]-1))%M;
        siz[x]+=siz[it];
    }
    f[x]=f[x]*fac[deg[x]-(x!=1)]%M;
    //一个点是x
    h[x]=g[x];
    repi(G[x],it)if(it!=fa[x]){
        h[x]+=h[it];
        if(h[x]>=M)h[x]-=M;
        //点对在子树内
    }
    //点对跨子树
    h[x]+=cnt[x]*INV2%M;
    if(h[x]>=M)h[x]-=M;
}
inline void sub(int&x,int v){
    x=x-v+M;
    if(x>=M)x-=M;
}
void change(int x){
    ans=(ans+h[x]*f[x]%M)%M;
    repi(G[x],it)if(it!=fa[x]){
        int hx=h[x],gx=g[x],cntx=cnt[x],fx=f[x];
        int hi=h[it],gi=g[it],cnti=cnt[it],fi=f[it];
        sub(h[x],hi);
        int q=gx+cntx*INV2%M;if(q>=M)q-=M;
        sub(h[x],q);
        sub(cnt[x],siz[it]*(siz[x]-siz[it]-1)%M);
        f[x]=f[x]*inv(fi)%M*inv(deg[x])%M;
        q=gi+cnti*INV2%M;if(q>=M)q-=M;
        sub(h[it],q);
        f[it]=f[it]*f[x]%M*(deg[it])%M;
        siz[x]-=siz[it],siz[it]+=siz[x];
        cnt[it]+=siz[x]*(siz[it]-siz[x]-1)%M;
        if(cnt[it]>=M)cnt[it]-=M;
        g[it]=it-1;
        h[it]+=g[it];if(h[it]>=M)h[it]-=M;
        h[it]+=cnt[it]*INV2%M;if(h[it]>=M)h[it]-=M;
        g[x]-=detg[it];
        h[x]+=g[x];if(h[x]>=M)h[x]-=M;
        h[x]+=cnt[x]*INV2%M;if(h[x]>=M)h[x]-=M;
        h[it]+=h[x];if(h[it]>=M)h[it]-=M;
        change(it);
        h[x]=hx;g[x]=gx;cnt[x]=cntx;f[x]=fx;
        siz[it]-=siz[x],siz[x]+=siz[it];
        h[it]=hi,g[it]=gi,cnt[it]=cnti;f[it]=fi;
    }
}
inline int lb(int x){return x&(-x);}
int bit[N];
void add(int x,int v){while(x<=n)bit[x]+=v,x+=lb(x);}
int sum(int x){int r=0;while(x)r+=bit[x],x-=lb(x);return r;}
void getg(int x){
    g[x]-=sum(x-1);
    if(x!=1)detg[x]-=sum(fa[x]-1);
    add(x,1);
    repi(G[x],it)if(it!=fa[x])
        getg(it);
    g[x]+=sum(x-1);
    if(x!=1)detg[x]+=sum(fa[x]-1);
}
void mmm(){
    dfs(1);
    getg(1);
    rep(i,1,n)deg[i]=G[i].size();
    solve(1);
    change(1);
}
signed main(){
    n=in();fac[0]=1;
    rep(i,1,n)fac[i]=fac[i-1]*i%M;
    rep(i,2,n){
        int u=in(),v=in();
        G[u].push_back(v);
        G[v].push_back(u);
    }
    mmm();
    out(ans);
    return 0;
}
```

::::
