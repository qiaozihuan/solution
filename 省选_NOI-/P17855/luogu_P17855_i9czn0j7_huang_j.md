# 分析
- 考虑朴素做法：对于每次操作一，沿着 `x` 到其所在树的根节点逐个向上跳，将经过的节点加入大根堆；操作二则直接取出堆顶元素。
- 进一步的优化，可以使用树链剖分，将树上路径拆分为若干连续区间，再使用线段树维护区间最大值。
- 但是这样子仍然是 $O(qq(\log^2 n+\log qq))$ 的，在本题中大概率会被卡。
- 因此考虑优化。
- 事实上，我们并不需要将所有元素都放到大根堆里面去，只需要将整段区间塞入，同时记录最大值的位置以及区间端点即可。
- 大根堆中的每个节点就维护 $(p, u, v)$ 表示从 $u$ 到 $v$ 的一条路径上，最大值位置为 $p$。
- 每次操作一加入的路径独立维护，不同路径之间即使存在重叠，也不能合并，因为它们代表不同的待处理元素。
- 此时，若要弹出一个最大值：
  - 假设最大值的位置为 `p`，左端点为 `u`，右端点为 `v`，`p` 的前驱位置为 `fa[p]`，后继位置为 `s`。
  - 将原区间分为两段路径 $[u,fa[p]]$ 和 $[s,v]$，分别查询两段路径上的最大值位置，并将对应的非空区间重新加入大根堆即可。
- 这样子的话，就表示仅仅删除了 `p`，而原路径剩余的节点恰好被分成了以 `fa[p]` 为右端点的前半段和以 `s` 为左端点的后半段，两个区间互不相交。
- 因此，每个堆节点始终代表一段尚未取出的路径区间，并记录其最大值。弹出堆顶后分裂区间，便能继续维护所有待取元素的最大值。

# 做法
- 通过两遍迭代遍历完成轻重链剖分。
- 维护一个 `ST` 表，来查询区间最值。
- 因为重链上的 `dfn` 连续，故一条树上路径可以被拆分成为 $O(\log n)$ 个区间，因此可以用 `ST` 表维护区间最值。
- 对于操作一：
  - 直接通过树剖，求出根节点到 `x` 区间内的最大值位置。 
  - 由于保证祖先关系，所以 `queryRange` 中的写法可以稍微简单一些，并不需要 `swap` 操作。
  - 然后将这个区间的信息塞到大根堆里去。
- 对于操作二：
  - 查询最值就是大根堆的堆顶元素。
  - 再将包含最值的这个区间分成两个区间，重新塞入大根堆中。
- 关于如何查找 `p` 的后继节点 `s`：
  - 一种情况就是 `s` 与 `p` 在同一条链上，此时 `dfn[s]` 与 `dfn[p]` 是连续的，直接返回 `nfd[dfn[p] + 1]` 即可。
  - 另一种情况就是 `s` 在另一条链上，此时 `s` 一定是链顶，那么就可以从 `v` 向上跳，直到 `fa[top[v]] == p`，此时的 `top[v]` 就是 `s`。
- 由于本题的数据规模较大，树可能退化为一条链，使递归 `dfs` 的深度达到 $O(n)$，因此采用非递归方式完成树链剖分，以避免爆栈。
  - 第一遍就是用栈遍历整个森林，记录父节点先于子节点的遍历序列。
  - 根据第一遍得到的遍历序列，逆序遍历计算 `siz` 和 `son`。
  - 第二遍优先沿着重儿子向下遍历，遇到轻儿子就先放到栈中。
  - 同时，为了节省空间，代码中的 `siz` 数组充当了栈的作用。
- 时间复杂度就是 $O(n \log n + qq(\log n + \log qq))$。

::::success[代码]
```cpp
#include <bits/stdc++.h>
#define ll int
using namespace std;
namespace fast_IO {
#define IOSIZE 100000
    unsigned int precision = 6, POW[10] = {1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000};
    char obuf[IOSIZE], *p3 = obuf;
    char ibuf[IOSIZE], *p1 = ibuf, *p2 = ibuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
    template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !(ch>47 and ch<58) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while ((ch>47 and ch<58)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
    template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
    inline bool read(char &s) { while (s = getchar(), isspace(s) and s != EOF); return s != EOF; }
    inline void print(char x) { putchar(x); }
    inline bool read(char *s) { char ch; while (ch = getchar(), (ch<33) && ch != EOF); if (ch == EOF) return false; while (!(ch<33) and (ch != EOF)) *s++ = ch, ch = getchar(); *s = '\0'; return true; }
    inline void print(char *x) { while (*x) putchar(*x++); }
    inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
    inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), (ch<33) and ch != EOF); if (ch == EOF) return false; while (!(ch<33)) s += ch, ch = getchar(); return true; }
    inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
    inline bool read(bool &b) { char ch; while(ch=getchar(), (ch<33) and ch != EOF); return ch == EOF ?false :(b=ch^48, true); }
    inline void print(bool b) { putchar(b+48); }
    inline bool read(double &x) { char ch = getchar(); int f = 1; for(x=0; (ch<48 or 57<ch) and (ch != EOF); ch=getchar()) if(ch == '-')    f = -1; if(ch == EOF)   return false; for(x=0; 47<ch and ch<58; ch=getchar())   x = x*10 + (ch^48); if(ch != '.')   return x *= f, true; double y = 0.1; for(ch=getchar(); 47<ch and ch<58; ch=getchar())   x += y*(ch^48), y /= 10; return x *= f, true; }
    inline void print(double x) { if(x < 0) putchar('-'), x = -x; if(!precision) print((unsigned long long)(x-(unsigned long long)(x)>=0.5 ?x+1 :x)); else { unsigned long long xx = x; double y = ((x-xx)*POW[precision]); unsigned long long yy = (y-(unsigned long long)(y)>=0.5 ?y+1 :y); if(yy == POW[precision])  xx++, yy = 0; print(xx), putchar('.'); for(int j=precision-1; ~j; j--)  putchar(48+yy/POW[j]%10); } }
    template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
    template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
    template<typename T> inline T read() { T a; return read(a), a; }
    struct Fast_IO {
        bool flag = 1;
        inline ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); }
        inline void SetPrecision(int x) { if(x > 9) throw std::runtime_error("Precision too high!"); else if(x < 0) throw std::runtime_error("Precision too low!"); else precision = x; }
        inline operator bool() { return flag; }
    } io;
    Fast_IO& operator >> (Fast_IO &io, char *b) { return io.flag &= read(b), io; }
    template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return io.flag &= read(b), io; }
    template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
ll tt;
ll n, qq;
ll tot, ecnt;
ll a[1000010];
ll fa[1000010];
ll rt[1000010];
ll siz[1000010];
ll son[1000010];
ll top[1000010];
ll fmx[20][1000010];
ll dfn[1000010], nfd[1000010];
ll head[1000010], to[1000010], nxt[1000010];
struct node
{
    ll p, u, v;
    bool operator < (const node &t) const
    {
        return a[p] < a[t.p];
    }
};
priority_queue<node> q;

void add(ll u, ll v)
{
    to[++ecnt] = v;
    nxt[ecnt] = head[u];
    head[u] = ecnt;
}

void build()
{
    tot = 0;
    for (int r = 1; r <= n; r++)
        if (!fa[r])
        {
            ll sp = 0;
            siz[++sp] = r;
            while (sp)
            {
                ll u = siz[sp--];
                rt[u] = r;
                dfn[++tot] = u;
                for (ll e = head[u]; e; e = nxt[e])
                {
                    ll v = to[e];
                    siz[++sp] = v;
                }
            }
        }
    for (int i = tot; i >= 1; i--)
    {
        ll u = dfn[i];
        siz[u] = 1; son[u] = 0;
        for (ll e = head[u]; e; e = nxt[e])
        {
            ll v = to[e];
            siz[u] += siz[v];
            if (siz[v] > siz[son[u]])
                son[u] = v;
        }
    }
    tot = 0;
    ll sp = 0;
    for (int r = 1; r <= n; r++)
        if (!fa[r])
            siz[++sp] = r;
    while (sp)
    {
        ll r = siz[sp--];
        for (ll u = r; u; u = son[u])
        {
            top[u] = r;
            dfn[u] = ++tot; nfd[tot] = u;
            for (ll e = head[u]; e; e = nxt[e])
            {
                ll v = to[e];
                if (v == son[u] || v == fa[u])
                    continue;
                siz[++sp] = v;
            }
        }
    }
}

ll query(ll l, ll r)
{
    ll k = __lg(r - l + 1);
    return (a[fmx[k][l]] >= a[fmx[k][r - (1ll << k) + 1]] ? fmx[k][l] : fmx[k][r - (1ll << k) + 1]);
}

ll queryRange(ll u, ll v)
{
    ll res = 0;
    while (top[u] != top[v])
    {
        ll pos = query(dfn[top[v]], dfn[v]);
        if (a[pos] > a[res])
            res = pos;
        v = fa[top[v]];
    }
    ll pos = query(dfn[u], dfn[v]);
    if (a[pos] > a[res])
        res = pos;
    return res;
}

ll querySon(ll u, ll v)
{
    while (top[u] != top[v])
    {
        if (fa[top[v]] == u)
            return top[v];
        v = fa[top[v]];
    }
    return nfd[dfn[u] + 1];
}

ll query()
{
    if (q.size() == 0)
        return 0;
    node cur = q.top(); q.pop();
    ll p = cur.p, u = cur.u, v = cur.v;
    if (u != p)
    {
        ll pos = queryRange(u, fa[p]);
        q.push(node{pos, u, fa[p]});
    }
    if (v != p)
    {
        ll s = querySon(p, v);
        ll pos = queryRange(s, v);
        q.push(node{pos, s, v});
    }
    return a[cur.p];
}

void solve()
{
    cin >> n >> qq;
    for (int u = 1; u <= n; u++)
    {
        ll v;
        cin >> v;
        fa[u] = v;
        if (v)
            add(v, u);
    }
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    build();
    for (int i = 1; i <= tot; i++)
        fmx[0][i] = nfd[i];
    for (int j = 1; j < 20; j++)
        for (int i = 1; i + (1ll << j) - 1 <= tot; i++)
            fmx[j][i] = (a[fmx[j - 1][i]] >= a[fmx[j - 1][i + (1ll << j - 1)]] ? fmx[j - 1][i] : fmx[j - 1][i + (1ll << j - 1)]);
    long long ans = 0, cnt = 0;
    while (qq--)
    {
        ll op, u;
        cin >> op;
        if (op == 1)
        {
            cin >> u;
            ll p = queryRange(rt[u], u);
            q.push(node{p, rt[u], u});
        }
        else
        {
            cnt++;
            ans = ans ^ (1ll * query() * cnt);
        }
    }
    cout << ans << '\n';
}

int main()
{
    // ios ::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#ifdef HJ
    freopen("in.txt", "r", stdin);
#endif
#ifdef LOG
    freopen("out.txt", "w", stdout);
#endif
    for (tt = 1; tt--;)
        solve();
    return 0;
}
```
::::
::::info[AI 使用说明]
  本文使用 ChatGPT 辅助检查、润色文字表达，并协助检查复杂度分析与正确性说明。

  代码中的非递归式树链剖分构建函数 `build()` 由 ChatGPT 生成。
::::
