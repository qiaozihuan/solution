# P17855 [LBA-OI R6 C] 哥德巴赫猜想 题解

[题目传送门](https://www.luogu.com.cn/problem/P17855)。

提供单 $\log$ 验题人题解，需要卡常，但放出来是因为感觉有学习意义。

~~如果你写得优秀肯定是无需卡常的，出题人用 AI 写的单 $\sout\log$ 就不用卡常。~~

~~我说强制在线就把出题人卡掉了有没有懂的。~~

## 题意

给定有根森林，你要维护一个堆。

1. 把 $x$ 及其所有祖先加进堆里面。
2. 输出堆的最大值并删除。

## 思路

~~用一些科技做到单 $\sout\log$ 是可以的但是不讲。~~

考虑弱化版：

> 对区间全部数字加入可重集，查询可重集最大值，删除一个最大值。

::::info[弱化版做法]

考虑直接用线段树维护，需要支持：区间加 $1$，单点减 $1$，查询全局活跃（大于 $0$）最大值及其位置。

直接说做法，后面再考虑复杂度证明。

1. 考虑区间加 $1$：
    - 如果区间所有位置本身就活跃，加后依然活跃，结束。
    - 如果区间所有位置都不活跃，加后活跃，也结束。
    - 否则区间是混合的，需要递归两边。
2. 考虑单点减 $1$：直接递归到单点然后 pushup 即可。
3. 考虑找到最大值及其位置：获取全局最大值是简单的，然后线段树二分随便找一个最大值的位置。

因此线段树节点维护：

- $mincnt$：区间内 $cnt$ 的最小值（这一项用于检验是否全部活跃）；
- $maxcnt$：区间内 $cnt$ 的最大值（这一项用于检验是否全部不活跃）；
- $maxa$：区间内所有位置的 $a_i$ 最大值（静态，可预处理）；
- $maxaa$：区间内所有 $cnt>0$ 的位置中，$a_i$ 的最大值；
- $tag$：区间加的懒标记；

---

考虑证明为什么复杂度正确：

考虑直观证明：

区间加的时候只有 $cnt=0$ 的位置需要从 $0$ 变成 $1$。\
一个位置从 $0$ 变 $1$ 之后，除非被删除回 $0$ 否则不会引发深入。\
删除操作只能让一个位置从 $1$ 变成 $0$。\
因此，所有位置从 $0$ 变成 $1$ 的次数不会超过 $n$ 加上删除次数，即 $n+m$。\
考虑单点贡献，每次从 $0$ 变 $1$ 引发 $O(\log n)$ 的线段树路径操作的代价，总复杂度就对了。

::::

这个做会之后直接考虑树剖就是双 $\log$ 了，考虑如何优化。

::::info[优化]
瓶颈在于操作 $1$。优化的直观上理解就是树剖大部分都是相同的区间，因此可以写一个类似“记忆化”，或者说“懒标记”的东西，下面讲怎么“懒标记”。

我们可以注意到线段树其实只需要知道每个点是否被激活即可，而具体激活多少次是不关心的，因此我们可以延迟维护。

- 具体地，操作 $1$ 的时候记录每个“代表点”（代表这个点到其链顶）被激活了多少次，只有从 $0$ 到 $1$ 的时候才需要真的去线段树里面激活它，否则拿个数组先记着。

此时就要考虑删除怎么弄了。如果存在某些还欠着的激活次数覆盖这个点，我们可以先兑换掉它，然后再让这个点单点减 $1$。否则就只能直接单点减 $1$。

---

这一部分算是做完了，但还要考虑怎么判是否还欠着激活次数覆盖这个点。

- 考虑激活区间的左端点都是链顶，直接在每个链顶开一个数据结构维护还有哪些“代表点”是欠着的。维护这个是简单的。考虑查询是否存在覆盖某个点的欠着的区间，直接在这个点的链顶的数据结构里面找有没有它的后代即可，可以记录 $dfn$ 找数据结构里是否存在 $dfn$ 大于等于自己的就行。因此数据结构用大根堆即可。

---

正确性肯定没问题，判是否有欠着的区间覆盖这个点是单 $\log$ 的，如果剩下的操作复杂度是对的那就做完了。考虑复杂度分析。

每个“代表点”的次数从 $0$ 变成 $1$ 初始最多只有 $1$ 次。\
再次从 $0$ 变成 $1$ 当且仅当删除给他删没了。\
所以总次数不超过 $n$ 加上删除次数，即 $n+m$。\
那么操作 $1$ 的总时间复杂度总共是 $O((n+m)\log n)$ 的。
而操作 $2$ 的所有操作都是单 $\log$ 的，因此就对了。
::::

所以做完了，总复杂度就是 $O((n+m)\log n)$，空间是大常数线性的。

## 不保证通过的代码

先给一个正常写的代码，这个时空都会超。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int in()
{
    int k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
void out(long long x)
{
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else out(x/10),putchar(x%10+'0');
}
const int N=1e6+5;
int a[N],rnk[N],n;
struct Seg
{
    struct node{int mincnt,maxcnt,maxa,maxaa,tag;}tr[N<<2];
    #define lc (x<<1)
    #define rc (x<<1|1)
    void pushup(int x)
    {
        tr[x].mincnt=min(tr[lc].mincnt,tr[rc].mincnt);
        tr[x].maxcnt=max(tr[lc].maxcnt,tr[rc].maxcnt);
        tr[x].maxa=max(tr[lc].maxa,tr[rc].maxa);
        tr[x].maxaa=max(tr[lc].maxaa,tr[rc].maxaa);
    }
    void build(int x,int l,int r)
    {
        tr[x].tag=0;
        if(l==r)
        {
            tr[x].mincnt=tr[x].maxcnt=0;
            tr[x].maxa=a[rnk[l]],tr[x].maxaa=0;
            return;
        }
        int mid=(l+r)>>1;
        build(lc,l,mid),build(rc,mid+1,r),pushup(x);
    }
    void set(int x,int v)
    {
        tr[x].mincnt+=v,tr[x].maxcnt+=v,tr[x].tag+=v;
        tr[x].maxaa=tr[x].maxa;
    }
    void pushdown(int x)
    {
        if(!tr[x].tag)return;
        set(lc,tr[x].tag),set(rc,tr[x].tag),tr[x].tag=0;
    }
    void modify(int x,int l,int r,int L=1,int R=n)
    {
        if(l<=L&&R<=r)
            if(tr[x].mincnt>0||tr[x].maxcnt==0)return set(x,1);
        pushdown(x);int mid=(L+R)>>1;
        if(l<=mid)modify(lc,l,r,L,mid);
        if(r>mid)modify(rc,l,r,mid+1,R);
        pushup(x);
    }
    void erase(int x,int p,int L=1,int R=n)
    {
        if(L==R)
        {
            tr[x].mincnt--,tr[x].maxcnt--;
            if(tr[x].mincnt>0)tr[x].maxaa=tr[x].maxa;
            else tr[x].maxaa=0;
            return;
        }
        pushdown(x);int mid=(L+R)>>1;
        if(p<=mid)erase(lc,p,L,mid);
        else erase(rc,p,mid+1,R);
        pushup(x);
    }
    int findpos(int x,int v,int l=1,int r=n)
    {
        if(l==r)return l;
        pushdown(x);int mid=(l+r)>>1;
        if(tr[lc].maxaa==v)return findpos(lc,v,l,mid);
        else return findpos(rc,v,mid+1,r);
    }
    int querymax(){return tr[1].maxaa;}
}T;
basic_string<int>e[N];
int son[N],fa[N],siz[N];
void build(int u)
{
	siz[u]=1;
	for(int v:e[u])
	{
		build(v),siz[u]+=siz[v];
		if(!son[u]||siz[v]>siz[son[u]])son[u]=v;
	}
}
int dfn[N],cnt=0,top[N];
void cut(int u,int fr)
{
	cnt++,dfn[u]=cnt,rnk[cnt]=u,top[u]=fr;
	if(son[u])cut(son[u],fr);
	for(int v:e[u])if(v!=fa[u]&&v!=son[u])cut(v,v);
}
int tot[N];
priority_queue<int>s[N];
void modify(int x,int v)
{
    while(x)
    {
        if(++tot[x]==1)s[top[x]].push(dfn[x]),T.modify(1,dfn[top[x]],dfn[x]);
        x=fa[top[x]];
    }
}
int main()
{
    n=in();int m=in();
    for(int i=1;i<=n;i++)
    {
        fa[i]=in();
        if(fa[i])e[fa[i]].push_back(i);
    }
    for(int i=1;i<=n;i++)a[i]=in();
    for(int i=1;i<=n;i++)if(!fa[i])build(i),cut(i,i);
    T.build(1,1,n);
    long long ans=0,res=0;
    while(m--)
    {
        int op=in();
        if(op==1){int x=in();modify(x,1);}
        else
        {
            int v=T.querymax();
            res++,ans^=res*v;
            // cerr<<"v = "<<v<<'\n';
            if(v==0)continue;
            int p=rnk[T.findpos(1,v)];
            if(!s[top[p]].empty()&&s[top[p]].top()>=dfn[p])
            {
                int x=rnk[s[top[p]].top()];
                if(--tot[x]==0)s[top[p]].pop();
                else T.modify(1,dfn[top[x]],dfn[x]);
            }
            T.erase(1,dfn[p]);
        }
    }
    out(ans);
    return 0;
}
```
:::

但是我人傻常数大，怎么办呢？

::::warning[是啊，怎么办呢]

先调教 DeepSeek 卡常，它使用了 fread/fwrite 缓冲 IO、链式前向星存边、手写堆、线段树 $findpos$ 和 $erase$ 合并递归、去掉静态 $maxa$ 维护、always_inline 强制内联关键函数、缓存 $dfn$ 和 $top$ 消除冗余随机访问的方法。

然后你发现 DeepSeek 在卡常的同时做到了卡空间，于是空间就过了。

然后手动把 DeepSeek 写的 vector 改成 basic_string，然后语言调到 C++14 (GCC 9)，然后多提交几次依据评测机波动卡过去。[AC 记录](https://www.luogu.com.cn/record/301224868)。

::::

以下是有通过记录的代码，但不保证稳定通过。

:::success[code]
```cpp
// 使用 DeepSeek 进行卡常
#include <bits/stdc++.h>
using namespace std;

namespace IO {
    const int S = 1 << 20;
    char ibuf[S], *ip1 = ibuf, *ip2 = ibuf;
    inline char gc() {
        if (ip1 == ip2) {
            ip2 = (ip1 = ibuf) + fread(ibuf, 1, S, stdin);
            if (ip1 == ip2) return EOF;
        }
        return *ip1++;
    }
    inline int in() {
        int k = 0, f = 1; char c = gc();
        while (c < '0' || c > '9') { if (c == '-') f = -1; c = gc(); }
        while ((unsigned)(c - '0') <= 9) k = k * 10 + c - '0', c = gc();
        return k * f;
    }
    char obuf[S], *op = obuf;
    inline void out(long long x) {
        if (x < 0) *op++ = '-', x = -x;
        char st[25]; int top = 0;
        do { st[top++] = x % 10 + '0'; x /= 10; } while (x);
        while (top) *op++ = st[--top];
    }
    inline void flush() { fwrite(obuf, 1, op - obuf, stdout); }
}

const int N = 1e6 + 5;
int a[N], rnk[N], n;

#define ATTR __attribute__((always_inline)) inline

struct Seg {
    struct node { int mincnt, maxcnt, maxa, maxaa, tag; } tr[N << 2];
    #define lc (x << 1)
    #define rc (x << 1 | 1)

    // 运行时 pushup：maxa 从不变化，去掉它的计算
    ATTR void pushup(int x) {
        int l = lc, r = rc;
        tr[x].mincnt = tr[l].mincnt < tr[r].mincnt ? tr[l].mincnt : tr[r].mincnt;
        tr[x].maxcnt = tr[l].maxcnt > tr[r].maxcnt ? tr[l].maxcnt : tr[r].maxcnt;
        tr[x].maxaa  = tr[l].maxaa  > tr[r].maxaa  ? tr[l].maxaa  : tr[r].maxaa;
    }
    // 建树专用 pushup（需要算 maxa）
    void build_pushup(int x) {
        int l = lc, r = rc;
        tr[x].mincnt = tr[l].mincnt < tr[r].mincnt ? tr[l].mincnt : tr[r].mincnt;
        tr[x].maxcnt = tr[l].maxcnt > tr[r].maxcnt ? tr[l].maxcnt : tr[r].maxcnt;
        tr[x].maxa   = tr[l].maxa   > tr[r].maxa   ? tr[l].maxa   : tr[r].maxa;
        tr[x].maxaa  = tr[l].maxaa  > tr[r].maxaa  ? tr[l].maxaa  : tr[r].maxaa;
    }
    ATTR void set(int x, int v) {
        tr[x].mincnt += v; tr[x].maxcnt += v; tr[x].tag += v;
        tr[x].maxaa = tr[x].maxa;
    }
    ATTR void pushdown(int x) {
        int t = tr[x].tag;
        if (t) { set(lc, t); set(rc, t); tr[x].tag = 0; }
    }
    void build(int x, int l, int r) {
        tr[x].tag = 0;
        if (l == r) {
            tr[x].mincnt = tr[x].maxcnt = 0;
            tr[x].maxa = a[rnk[l]]; tr[x].maxaa = 0;
            return;
        }
        int mid = (l + r) >> 1;
        build(lc, l, mid); build(rc, mid + 1, r);
        build_pushup(x);
    }
    void modify(int x, int l, int r, int L, int R) {
        if (l <= L && R <= r && (tr[x].mincnt > 0 || tr[x].maxcnt == 0)) {
            set(x, 1); return;
        }
        pushdown(x);
        int mid = (L + R) >> 1;
        if (l <= mid) modify(lc, l, r, L, mid);
        if (r > mid) modify(rc, l, r, mid + 1, R);
        pushup(x);
    }
    int find_and_erase(int x, int v) {
        int l = 1, r = n;
        while (l < r) {
            pushdown(x);
            int mid = (l + r) >> 1;
            if (tr[lc].maxaa == v) { x = lc; r = mid; }
            else { x = rc; l = mid + 1; }
        }
        tr[x].mincnt--; tr[x].maxcnt--;
        tr[x].maxaa = (tr[x].mincnt > 0) ? tr[x].maxa : 0;
        for (x >>= 1; x; x >>= 1) pushup(x);
        return l;
    }
} T;

int head[N], to[N], nxt[N], ecnt;
inline void add(int u, int v) { to[++ecnt] = v; nxt[ecnt] = head[u]; head[u] = ecnt; }

int son[N], fa[N], siz[N];

void dfs1(int u) {
    siz[u] = 1; int best = 0;
    for (int i = head[u]; i; i = nxt[i]) {
        int v = to[i];
        dfs1(v); siz[u] += siz[v];
        if (siz[v] > best) { best = siz[v]; son[u] = v; }
    }
}

int dfn[N], cnt = 0, top[N];

void dfs2(int u, int fr) {
    dfn[u] = ++cnt; rnk[cnt] = u; top[u] = fr;
    if (son[u]) dfs2(son[u], fr);
    for (int i = head[u]; i; i = nxt[i]) {
        int v = to[i];
        if (v != son[u]) dfs2(v, v);
    }
}

basic_string<int> hp[N];

inline void hp_push(int t, int v) {
    basic_string<int> &h = hp[t];
    h.push_back(v);
    int i = (int)h.size() - 1;
    while (i) {
        int p = (i - 1) >> 1;
        if (h[p] >= h[i]) break;
        int tmp = h[i]; h[i] = h[p]; h[p] = tmp;
        i = p;
    }
}
inline void hp_pop(int t) {
    basic_string<int> &h = hp[t];
    int sz = (int)h.size();
    h[0] = h[sz - 1];
    h.pop_back();
    sz--;
    int i = 0;
    while (true) {
        int l = (i << 1) | 1;
        if (l >= sz) break;
        int r = l + 1;
        int c = (r < sz && h[r] > h[l]) ? r : l;
        if (h[i] >= h[c]) break;
        int tmp = h[i]; h[i] = h[c]; h[c] = tmp;
        i = c;
    }
}

int tot[N];

inline void activate(int x) {
    while (x) {
        int tp = top[x];
        if (++tot[x] == 1) {
            int dx = dfn[x];
            hp_push(tp, dx);
            T.modify(1, dfn[tp], dx, 1, n);
        }
        x = fa[tp];
    }
}

int main() {
    n = IO::in(); int m = IO::in();
    for (int i = 1; i <= n; i++) {
        fa[i] = IO::in();
        if (fa[i]) add(fa[i], i);
    }
    for (int i = 1; i <= n; i++) a[i] = IO::in();
    for (int i = 1; i <= n; i++)
        if (!fa[i]) dfs1(i), dfs2(i, i);
    T.build(1, 1, n);

    long long ans = 0, res = 0;
    while (m--) {
        int op = IO::in();
        if (op == 1) {
            int x = IO::in();
            activate(x);
        } else {
            int v = T.tr[1].maxaa;
            res++; ans ^= res * v;
            if (!v) continue;
            int pos = T.find_and_erase(1, v);
            int p = rnk[pos];
            int tp = top[p];
            basic_string<int> &H = hp[tp];
            if (!H.empty()) {
                int topdfn = H[0];
                if (topdfn >= pos) {
                    int x = rnk[topdfn];
                    if (--tot[x] == 0) hp_pop(tp);
                    else T.modify(1, dfn[tp], topdfn, 1, n);
                }
            }
        }
    }
    IO::out(ans);
    IO::flush();
    return 0;
}
```
:::

---

:::info[生成式 AI 使用说明]
代码是 DeepSeek 辅助卡常的。
:::
