首先看到数数想到容斥。

定义事件 $A_i$ 表示对于一个限制 $(u,s)$，$u$ 的祖先刚好构成 $s$ 那么答案为：
$$
10^n-\sum_{S\subseteq \{1\dots M\}} (-1)^{|S|}|\bigcap_{i\in S}A_i|
$$

直接做显然是 $\mathcal{O}(2^m n)$ 的。有点爆炸。

所以我们换个思路，令 $f_{u,S}$ 表示 $u$ 的子树满足限制 $S$ 的容斥系数之和。

那么对于一个当前状态 $S$ 如果子树内有限制 $T$ 可以合并当且仅当，$S$ 是 $T$ 的前缀，或者 $T$ 是 $S$ 的前缀。

比如对于 $u$ 这个节点有 $S=12$ 然后在子树内合并出一个状态限制为 $T=123$ 那么合并后就是 $123$（这里的 $S,T$ 都是对于 $u$ 来说的）

很烦的是，这样我们需要枚举 $S,T$ 因为必须合法，不妨钦定 $T$ 为 $S$ 的前缀，那么单次更新时间复杂度是 $\mathcal{O}(10^5\times 5)$。总时间复杂度就是 $\mathcal{O}(n10^5+m)$。

不过这里很重要的就是注意到存在一个状态 $S,T$ 可以转移当且仅当他们在 $\texttt{Trie}$ 上存在子孙后代关系。

考虑对于每个节点维护一颗 $\texttt{Trie}$ 现在考虑合并两个 $\texttt{Trie}$ 上表示相同字符串的节点 $x,y$，我们令 $s_u$ 表示在 $\texttt{Trie}$ 上 $u$ 的严格祖先的容斥系数之和。那么分两种情况：
- 若 $x,y$ 都存在，显然对于 $x$，$y$ 和它的所有前缀都可以转移，对于 $y$ 同理，那么 $f_x\gets f_xf_y +f_xs_y+s_xf_y$。
- 否则假设 $x$ 不存在，那么对于 $y$ 来说，所有 $x$ 的前缀都可以转移，而且对于 $y$ 的后代来说，$x$ 的所有前缀也可以转移，也就是 $f_y\gets f_ys_x$ 而且这个是作用于整个 $y$ 的子树的，我们打个懒标记就可以了。

然后在 dfs 的时候注意到我们处理完一个节点将其与父节点合并的时候需要将这颗字典树的第一位去掉，令更新完的 $f$ 为 $f'$ 那么对于非空串 $S$：
$$
f'_s=\sum_{d=0}^9 f_{d+S}
$$

对于空串：
$$
f'_{\varnothing} =10f_{\varnothing}+\sum_{d=0}^9 f_{d+S}
$$

因为对于空串可以任意填 $0\dots 9$。

最后其实是有点像线段树合并的，时间复杂度 $\mathcal{O}(n+m)$ 常数有点大。

:::success[[Ac Code](https://www.luogu.com.cn/record/302833556)]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define _ read<int>()
#define rint register int
inline bool blank(const char &x)
{
    return !(x^13)||!(x^9)||!(x^32)||!(x^10);
}
template<class T>inline T read()
{
    T r=0,f=1;char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(rint x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();(x^-1)&&blank(x);x=gc());
}
const int N=5e4+5,mod=1234567;
vector<int>g[N];
struct Trie
{
    int nxt[N*6][10],cnt;
    struct node
    {
        int f,mul;
    }tr[N*6];
    inline int neo()
    {
        tr[++cnt].mul=1;
        return cnt;
    }
    inline void ins(rint u,const string &s)
    {
        rint p=u;
        for(auto c:s)
        {
            c-='0';
            if(!nxt[p][c]) nxt[p][c]=neo();
            p=nxt[p][c];
        }
        tr[p].f=mod-1;
    }
    inline void apl(rint u,rint v)
    {
        if(!u) return;
        tr[u].f=(tr[u].f*v)%mod;
        tr[u].mul=(tr[u].mul*v)%mod;
    }
    inline void pushdown(rint u)
    {
        if(tr[u].mul!=1)
        {
            for(rint i=0;i<=9;++i) apl(nxt[u][i],tr[u].mul);
            tr[u].mul=1;
        }
    }
    inline int merge(rint u,rint v,rint su,rint sv)
    {
        if(!u&&v) swap(u,v),swap(su,sv);
        if(!u&&!v) return 0;
        pushdown(u);
        pushdown(v);
        rint a=(su+tr[u].f)%mod,b=(sv+tr[v].f)%mod;
        if(u&&v) tr[u].f=(tr[u].f*sv%mod+tr[u].f*tr[v].f%mod+tr[v].f*su%mod)%mod;
        if(!v) {apl(u,sv);return u;}
        for(rint i=0;i<=9;++i)
        {   
            nxt[u][i]=merge(nxt[u][i],nxt[v][i],a,b);
        }
        return u;
    }
    inline int mg(rint u,rint v)
    {
        if(!u||!v) return u|v;
        pushdown(u);
        pushdown(v);
        tr[u].f=(tr[u].f+tr[v].f)%mod;
        for(rint i=0;i<=9;++i)
        {
            nxt[u][i]=mg(nxt[u][i],nxt[v][i]);
        }
        return u;
    }
    inline void shift(rint &u)
    {
        pushdown(u);
        rint y=0;
        for(rint i=0;i<=9;++i)
        {
            y=mg(y,nxt[u][i]);
        }
        if(!y) y=neo();
        tr[y].f=(tr[y].f+tr[u].f*10)%mod;
        u=y;
    }
}tr;
int fa[N],rt[N];
inline void dfs(rint u,rint fa)
{
    for(int v:g[u])
    {
        if(v==fa) continue;
        dfs(v,u);
        rt[u]=tr.merge(rt[u],rt[v],0,0);
    }
    tr.shift(rt[u]);
}
signed main()
{   
    rint n=_,m=_,ans=1;
    for(rint i=1;i<n;++i)
    {
        fa[i]=_;
        g[fa[i]].push_back(i);
        g[i].push_back(fa[i]);
    }
    for(rint u=0;u<n;++u)
    {
        ans=(ans*10)%mod;
        rt[u]=tr.neo(),tr.tr[rt[u]].f=1;
    }   
    for(rint i=1;i<=m;++i)
    {
        rint u=_;
        string s;
        cin>>s;
        tr.ins(rt[u],s);
    }
    
    dfs(0,0);
    ans=((ans-tr.tr[rt[0]].f)%mod+mod)%mod;
    out(ans);
    return 0;
}//穗穗平安~
```
:::
