## 前言
剖剖剖！

感觉克罗地亚出题人好强啊。

广告：[『从入门到入土』树链剖分学习笔记](https://www.luogu.com.cn/article/56o68hfu)。
## 思路分析
判断是否为 BST，貌似不是很常见。

不常见的东西肯定还是常见的做法，先建模转化。

BST 的判定无非也就是对于点 $u$ 而言：
1. 要**不小于**左子树里的点权。
2. 要**不大于**右子树里的点权。

把点 $u$ 和子树里的点对比显然是愚蠢的，我们考虑合并了子树信息再和 $u$ 对比。

具体的其实就是很显然的转化为：
1. **不小于**左子树里的**最大**点权。
2. **不大于**右子树里的**最小**点权。

动态改点权维护子树最值还是太 hard 了，找找性质。

注意到如果点 $u$ 是 BST，那么他的左右子树也都是 BST。

同理可以递归出任意一个子树都是 BST。

那么这里也就很显然了，左子树里的**最大**点权就是左儿子的右链底的叶子点权，右子树则同理了。

那么对于点 $u$ 的判定就转移到了两个叶子上去。

那么我们的修改对于单点的影响就是 O(1) 的了。

然后考虑推广到整个树上去。

我们不妨对每个点维护出其子树内不合法点个数，那么就是全局数 $0$ 个数。

修改就是很简单的 3 个链改，直接线段树即可。
## 代码

```cpp
#include <bits/stdc++.h>
#define ls (p<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=3e5+10,V=131072,mod=1e9+7,INF=0x3f3f3f3f3f3f3f3f,lim=19;
int n,m,cnt,l[N],r[N],a[N];vector<int>e[N],c[N];
int si[N],son[N],fa[N],dep[N];
int dfn[N],id[N],top[N];
int t[N<<2],g[N<<2],lz[N<<2];
namespace Fast_IO
{
    static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
    #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
    inline int read()
    {
        int x(0),t(1);char fc(getchar());
        while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
        while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
        return x*t;
    }
    inline void flush(){fwrite(out,1,length,stdout);length=0;}
    inline void put(char c){if(length==9999999) flush();out[length++]=c;}
    inline void put(string s){for(char c:s) put(c);}
    inline void print(int x)
    {
        if(x<0) put('-'),x=-x;
        if(x>9) print(x/10);
        put(x%10+'0');
    }
    inline bool chk(char c) { return !(c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
    inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
    inline void rd(char s[],int&n)
    {
        s[++n]=getchar();
        while(chk(s[n])) s[n]=getchar();
        while(ck(s[n])) s[++n]=getchar();
        n--;
    }
}
using namespace Fast_IO;
inline void dfs1(int u,int ff)
{
    if(!u) return ;si[u]=1;fa[u]=ff;dep[u]=dep[ff]+1;
    for(auto v:e[u]) if(v!=ff)
    {
        dfs1(v,u);si[u]+=si[v];
        if(si[v]>si[son[u]]) son[u]=v;
    }
}
inline void dfs2(int u,int topf)
{
    if(!u) return ;top[u]=topf;dfn[u]=++cnt;id[cnt]=u;
    if(son[u]) dfs2(son[u],topf);
    for(auto v:e[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
}
inline void pushup(int p)
{
    t[p]=t[ls];g[p]=g[ls];
    if(t[p]>t[rs]) t[p]=t[rs],g[p]=g[rs];
    else if(t[p]==t[rs]) g[p]+=g[rs];
}
inline void build(int p,int l,int r)
{
    if(l==r) return t[p]=si[id[l]],g[p]=1,void();
    build(ls,l,mid);build(rs,mid+1,r);pushup(p);
}
inline void pushson(int p,int w){t[p]+=w;lz[p]+=w;}
inline void pushdown(int p){pushson(ls,lz[p]);pushson(rs,lz[p]);lz[p]=0;}
inline void modify(int p,int l,int r,int s,int e,int w)
{
    if(s>e) return;
    if(l>=s&&r<=e) return pushson(p,w);pushdown(p);
    if(mid>=s) modify(ls,l,mid,s,e,w);
    if(mid<e) modify(rs,mid+1,r,s,e,w);pushup(p);
}
inline void modify(int u,int w){while(top[u]) modify(1,1,n,dfn[top[u]],dfn[u],w),u=fa[top[u]];}
inline bool check(int u){return a[u]>=a[l[u]]&&a[u]<=a[r[u]];}
inline void solve()
{
    n=read(),m=read();for(int i=1;i<=n;i++) e[i].emplace_back(read()),e[i].emplace_back(read());
    dfs1(1,0);dfs2(1,1);build(1,1,n);a[n+1]=INF;e[0].emplace_back(0),e[0].emplace_back(0);
    for(int i=1,x;i<=n;i++)
    {
        x=e[i][0];while(e[x][1]) x=e[x][1];l[i]=x;
        c[x].emplace_back(i);x=e[i][1];while(e[x][0]) x=e[x][0];r[i]=x;
        c[x].emplace_back(i);if(!r[i]) r[i]=n+1;a[i]=read();
    }for(int i=1;i<=n;i++) if(check(i)) modify(i,-1);
    for(int i=1,x;i<=m;i++)
    {
        x=read();if(check(x)) modify(x,1);
        for(auto f:c[x]) if(check(f)) modify(f,1);a[x]=read();
        if(check(x)) modify(x,-1);
        for(auto f:c[x]) if(check(f)) modify(f,-1);
        print(t[1]!=0?0:g[1]);put('\n');
    }
}
signed main()
{
    int T=1;
    // T=read();
    while(T--) solve();
    flush();return 0;
}
```
