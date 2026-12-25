**[~~无耻地推销个人博客 qwq~~](https://www.luogu.com.cn/blog/ling-XAIqwq/solution-p7508)**

**[题目传送门](https://www.luogu.com.cn/problem/P7508)**

------------

## 题意

给定一个有向图，其中若干个点上有人，每个人每个单位时间可以沿着一条边移动，且每个点最多只能容纳一人，求所有人全部移动到节点 $t$ 的最短用时，带修。

## 解法

和 Golden_Cat 神仙在机房里讨论这道题，结果两个人分别口胡出了官方题解的两种做法，这边选我想出来的的比较简单的 ~~（也许吧）~~ 一种思路来讲。（stO Golden_Cat Orz）

我们发现这个多起点多出发时间往终点靠拢的过程正向可能比较难以处理，结合之前多校联合集训时的一些抽象题的经验 ~~（说的就是你，往NOIP模拟赛中赛P5163这种重工业题的华师一）~~，可以想到去尝试把整个过程逆向处理。

所以这个问题就变成了若干个人依次从起点出发走向各自的终点，由于所有人速度都是一样的，那么先出发的人一定在后出发的人之前，所以就有这样一个非常好的性质：

一个人停下来，当且仅当他要去的结点上有人也停了下来。

而这个堵车链条想要启动，只可能是有人已经停在了其对应的终点，所以我们只要把所有人按照路程长度排序，让要走的路程更远的人先走，就可以在整个过程中规避堵车。

所以令第 $i$ 个人要走的路程长度为 $dis_i$，他按路程从大到小排在第 $rnk_i$，那么他算上排队时间从起点走到终点所需的时间就为 $dis_i+rnk_i-1$，将所有的结果取最大值即可。

但是这道题带修，所以我们需要一个可以维护 $rnk$ 的数据结构，那么很显然，值域线段树，启动！

然后这道题就做完了。

最后代码如下：

```cpp
#include <bits/stdc++.h>
#define maxn 1000010
#define maxm 2000010
#define writeln(X) write(X), putchar('\n')
#define lson(X) (X << 1)
#define rson(X) ((X << 1) | 1)
#define mid ((l + r) >> 1)
#define segroot 1
using namespace std;
static char buf[1 << 23], *p1 = buf, *p2 = buf, obuf[1 << 23], *O = obuf;
#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 22, stdin), p1 == p2) ? EOF : *p1++)
#define putchar(X) *O++ = (X)
template < typename T > 
inline void read(T &X)
{
    X = 0; bool f = false; char ch = getchar();
    while (!isdigit(ch)) {f |= ch == '-'; ch = getchar();}
    while (isdigit(ch)) {X = (X * 10) + (ch ^ 48); ch = getchar();}
    X = f ? -X : X;
}
template < typename T >
inline void write(T X)
{
    if (X == 0) {putchar('0'); return;}
    if (X < 0) {putchar('-'); X = -X;}
    static char cnt = 0, num[20];
    while (X) {*(num + cnt++) = (X % 10) ^ 48; X /= 10;}
    while (cnt) putchar(*(num + --cnt));
}
struct side {int to, next;} sidelist[maxm];
int sidecnt, sidehead[maxn];
inline void buildside(const int &u, const int &v) {sidelist[++sidecnt] = {v, sidehead[u]}; sidehead[u] = sidecnt;}
int seg[maxm << 2], lazytag[maxn << 2];
inline void pushtag(const int &x) {lazytag[lson(x)] += lazytag[x]; lazytag[rson(x)] += lazytag[x]; seg[x] += lazytag[x]; lazytag[x] = 0;}
inline void update(const int &x) {seg[x] = max(seg[lson(x)] + lazytag[lson(x)], seg[rson(x)] + lazytag[rson(x)]);}
int inseg[maxm];
bool have_man[maxn];
void change(const int &x, const int &l, const int &r, const int &lx, const int &rx, const int &val)
{
    if (l > r || lx > rx) return;
    if (l >= lx && r <= rx) {lazytag[x] += val; return;}
    pushtag(x);
    if (mid >= lx) change(lson(x), l, mid, lx, rx, val);
    if (mid < rx) change(rson(x), mid + 1, r, lx, rx, val);
    update(x);
    return;
}
int n, m, k, t;
queue < int > q;
int dis[maxn];
int main()
{
#ifndef ONLINE_JUDGE
    freopen("P7508.in", "r", stdin);
    freopen("P7508.out", "w", stdout);
#endif
    read(n); read(m); read(k); read(t);
    for (int i = 1; i <= m; ++i)
    {
        int u, v;
        read(u); read(v);
        buildside(v, u);
    }
    memset(dis, 0x3f, sizeof(dis));
    dis[t] = 1; q.emplace(t);
    while (!q.empty())
    {
        int u = q.front(); q.pop();
        for (int i = sidehead[u]; i; i = sidelist[i].next)
        {
            int v = sidelist[i].to;
            if (dis[u] + 1 < dis[v]) {dis[v] = dis[u] + 1; q.emplace(v);}
        }
    }
    for (int i = 1; i <= k; ++i)
    {
        int x;
        read(x);
        if (!have_man[x])
        {
            have_man[x] = true;
            x = dis[x];
            if (!inseg[x]) change(segroot, 1, m, x, x, x);
            ++inseg[x];
            change(segroot, 1, m, 1, x, 1);
            writeln(seg[segroot] + lazytag[segroot] - 1);
        }
        else
        {
            have_man[x] = false;
            x = dis[x];
            --inseg[x];
            if (!inseg[x]) change(segroot, 1, m, x, x, -x);
            change(segroot, 1, m, 1, x, -1);
            writeln(seg[segroot] + lazytag[segroot] - 1);
        }
    }
    fwrite(obuf, O - obuf, 1, stdout);
    fclose(stdin); fclose(stdin);
    return 0;
}
```

至此，愉快 AC，完结撒花
