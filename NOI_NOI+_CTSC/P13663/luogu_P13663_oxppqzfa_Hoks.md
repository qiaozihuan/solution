## 前言
废话比较多见谅，或许最后一段会更容易理解一点？

题目背景和题目名称可能想写点什么吧，不过猫猫不会表达是真的，然后就思来想去写下又删掉最后也是没写下啥，像极了私聊发消息。

题目来源：[CF1740H MEX Tree Manipulation](https://www.luogu.com.cn/problem/CF1740H)，看错题面了把儿子看成子树了，然后就造出来这题了（此事在猫猫这题题解里也提到过，算是埋伏笔了）。

这里是重剖部分分+长剖做法，只基于 LCA 去做的做法猫猫当时没想到（），可以去看看其他人的题解？
## 思路分析
首先你可以发现这个 MEX 显然是假的。

~~下面一段主要是较严谨的证明这个不重要的部分，能懂的读者可以考虑直接跳过到粗体位置。~~

因为对于一个点 $u$ 假设其一个儿子为 $v$，且 $v$ 的权值为 $f_v$。

那么在 $v$ 的子树中就有 $0,1,2,\dots,f_v-1$。

显然的是 $v$ 的子树肯定是 $u$ 的子树，所以 $u$ 的子树里就肯定有 $0,1,\dots,f_v$。

所以 $u$ 的权值 $w_u$ 肯定满足 $f_u\ge f_v+1$。

那既然对于每个儿子都要满足，我们就有 $f_u=\max\limits_{v\in T_u} (f_v+1)$。

接着再转化一步，我们不妨把这个一步一步往上传贡献直接变成，一个点 $u$ 通过他子树内的叶子集合 $S_u$ 进行计算。

若定义 $dep_u$ 表示 $u$ 点的深度，那么 $f_u=\max\limits_{v\in S_u}dep_v-dep_u$。

那我们不妨来考虑加入一个叶子后对上面的点的影响。

加入一个点后最多只是在最深的叶子下多挂了一个叶子，那么也就是 $\max\limits_{v\in S_u}dep_v$ 自增 $1$，也就是 $f_u$ 自增一。

而且这个 $f_u$ 肯定是不能变的更小的，所以只能自增和不变两种可能性。

然后就很容易的可以注意到这里是有一个单调性的。

具体的，设新增的点为 $x$，如果对于点 $u$，$x$ 的加入使得 $f_u\leftarrow f_u+1$，那么对于 $v$（$v$ 在 $u\rightarrow x$）上，我们就有 $v$ 一定会因为 $x$ 的加入而更新。

因为 $S_v\subseteq S_u$，所以 $\max\limits_{i\in S_v}dep_v\le\max\limits_{i\in S_u}dep_i$。

然后我们又有 $x\in S_u,x\in S_v$，且 $dep_x$ 是 $S_u$ 中的 $dep$ 最大值，所以 $dep_x$ 肯定就是 $S_v$ 中的最大值了，自然也就可以更新 $f_v$。

**至此也就说明了 $f$ 的单调性。**

那这样我们就把加叶子 $x$ 操作变成了两个操作：
1. 找到最上面的 $u$ 满足 $dep_x>\max\limits_{i\in S_u}dep_i$。
2. 给 $x$ 到 $u$ 整体链加一。

链加单调查询，想到树剖，那么直接树剖（也是终于出上树剖题了）。

剖完之后 $2$ 是平凡的，这里只考虑 $1$。

对于 $1$，我们先判断重链链顶，如果链顶合法显然下面也都是合法的直接跳就行了，如果不合法那么再考虑在链中判。

链中判我们考虑线段树二分，就相当于是在一个给定区间里找一个最左的符合条件的点，线段树维护权值最小值二分一下就可以做到 $O(\log q)$。

那么这个 $1$ 操作整体的复杂度就是 $O(\log q)+O(\log q)=O(\log n)$，是单 $\log$ 的。

所以瓶颈在 $2$ 操作，树剖修改只能 $O(\log^2q)$了。

总体复杂度 $O(q\log^2q)$，把 $q$ 开到 $10^6$ 是完全没有问题的。

但猫猫没想到下发种子生成数据的方式，所以数据造太大了交不上来就只开 $10^5$ 了。

如果用全局平衡二叉树或者 LCT 等一系列东西应该可以做到单 $\log$ 甚至在线，不过对于这题来讲有点不合适了就不讲了。
## std
[这里是原 std。](https://www.luogu.com.cn/paste/1gj819tb)
## 后续
没想到赛前两天被成功加强了，拜谢 [Gold14526](https://www.luogu.com.cn/user/345930)。

~~也是很成功的经历了第一次出题就被爆标了，某种意义上来讲是不是也算经历丰富（）~~

当时两天比较忙~~在凹幽境危战~~所以 std 是 [Register_int](https://www.luogu.com.cn/user/406941) 老师写的，现在补一份猫猫自己的。

回归正题来继续优化做法。

用数据结构去维护那个链加就不可避免的要用~~毛毛虫加火箭~~**高级数据结构**去硬做了，但这样也只会止步于大常（？）单 $\log$ 做法。

事实上我们可以发现这个权值 $f$ 他非常契合长剖的性质（$f$ 的值其实就是长链长度嘛），所以不妨考虑一下长剖做法。

然后关于长剖我们知道的是经典性质：继承长儿子暴力合并短儿子可以做到线性复杂度。

因为 $f$ 是单调增的，所以我们不妨来考虑没加入一个点后对于答案的变化。

对于一个点 $u$，我们枚举他的所有短儿子 $v$，再枚举短儿子所在的长链点 $x$，同时枚举 $u$ 长链中的同深度的点 $y$。

如果编号上 $x<y$，那么说明 $x$ 先于 $y$ 插入，也就是 $u$ 这个点的长链本来在 $x$ 处后来变到了 $y$ 处，那么就将当前的标记结算并继承短儿子的标记。

对于长儿子，直接上传自己的权值和加法标记就行。

最后回到链顶之后再结算下整条链的标记就行了。

这样讲还是太抽象了，这里结合代码讲一下具体的实现方式。

这里并没有必要像 [Register_int](https://www.luogu.com.cn/user/406941) 一样写链表，可以写的很精简也很快（）。
```cpp
inline void dfs2(int u,int top)
{
    dfn[u]=++cnt;id[cnt]=u;
    if(son[u]) dfs2(son[u],top);
    else ed[top]=cnt;
    for(int k=head[u];k;k=nxt[k])
    {
        int v=to[k];
        if(v==son[u]) continue;dfs2(v,v);
        for(int i=dfn[v],j=dfn[u]+1;i<=ed[v];i++,j++) if(id[j]>id[i])
            ans[id[j]]+=tag[top]+g[j],g[j]=mod-tag[top],id[j]=id[i];
    }tag[top]=(tag[top]+a[u])%mod;g[dfn[u]]=mod-tag[top];
    if(u==top) for(int i=dfn[u];i<=ed[u];i++) ans[id[i]]+=tag[u]+g[i];
}
```
其中我们可以直接把当前长链的权值和存在链顶 $top$ 中，也即为 `tag[top]`，因为我们是自底而上的一个过程，所以每时每刻这个 `tag[top]` 实际上表示的都是当前点 $u$ 所在长链的权值和。

$g$ 则是一个偏移量的记录，因为我们将属于 $u$ 的这一段长链权值和记录进 $g_u$ 用来减去（因为你加入点 $u$ 的时候显然 $u$ 下面没点了不可能改变权值有贡献嘛）。

对于短儿子对于长链的贡献，我们结算了当前长链的贡献之后，因为 $j$ 这个对应的点的贡献已经给到 $u$ 了，所以我们应该让他去掉 $u$ 以下这段长链整个的权值，然后直接继承短儿子标记即可。

因为我们加的这段长链贡献实际上已经算清楚了就是 `tag[top]`，每次所需要做的只是去掉下面多算的不存在的一段即可，所以直接继承就可以解决了。

整体复杂度而言同长链剖分优化 dp 的复杂度分析，不再赘述，是 $O(n)$。

非常抱歉空间没能给到 $2$G 有点卡空间，只要答案数组开 `long long` 就可以了。

以及猫猫个人忘记在比赛前放一个快读板子到题目上了，见谅。

如果用 `vector` 的话会比较慢空间也比较大，换链式前向星会有显著提高。

最后是猫猫写的完整代码。
```cpp
#include<bits/stdc++.h>
// #define int long long
using namespace std;
const int N=5e6+10,M=5e3+10,V=1e6,mod=1e9+7;
int n,g[N],cnt,a[N],f[N],dep[N],id[N],dfn[N],ed[N],son[N],tag[N];
long long ans[N];int tot,head[N],to[N],nxt[N];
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
    inline void print(long long x)
    {
        if(x<0) put('-'),x=-x;
        if(x>9) print(x/10);
        put(x%10+'0');
    }
    inline bool chk(char c) { return !(c=='('||c==')'||c==':'||c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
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
inline void dfs1(int u)
{
    for(int i=head[u];i;i=nxt[i])
    {
        dfs1(to[i]);
        if(dep[to[i]]>dep[son[u]]) son[u]=to[i];
    }dep[u]=dep[son[u]]+1;
}
inline void dfs2(int u,int top)
{
    dfn[u]=++cnt;id[cnt]=u;
    if(son[u]) dfs2(son[u],top);
    else ed[top]=cnt;
    for(int k=head[u];k;k=nxt[k])
    {
        int v=to[k];
        if(v==son[u]) continue;dfs2(v,v);
        for(int i=dfn[v],j=dfn[u]+1;i<=ed[v];i++,j++) if(id[j]>id[i])
            ans[id[j]]+=tag[top]+g[j],g[j]=mod-tag[top],id[j]=id[i];
    }tag[top]=(tag[top]+a[u])%mod;g[dfn[u]]=mod-tag[top];
    if(u==top) for(int i=dfn[u];i<=ed[u];i++) ans[id[i]]+=tag[u]+g[i];
}
inline void solve()
{
    n=read()+1;a[1]=read();
    for(int i=2;i<=n;i++) f[i]=read(),a[i]=read(),to[++tot]=i,nxt[tot]=head[f[i]],head[f[i]]=tot;
    dfs1(1);dfs2(1,1);
    for(int i=2;i<=n;i++) ans[i]=(ans[i]+ans[i-1])%mod,print(ans[i]),put('\n');
}
signed main()
{
    int T=1;
    // T=read();
    while(T--) solve();
    genshin:;flush();return 0;
}
```
