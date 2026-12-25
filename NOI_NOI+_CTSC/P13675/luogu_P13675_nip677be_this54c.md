拿到题目第一眼先盯真一下数据范围，发现 $w$ 很小，思考一下能不能乱搞。

先想想中间的横杠能造成什么影响，不难发现一个横杠能且仅能使得两条路径的下半部分交换。对于这个东西我们不难想到直接维护每条横杠的起始点会到哪条横杠的结束点，原因是这样一条横杠的作用就仅限于交换这个排列中的两个元素，非常清新。

然后再思考如果不带修的情况，如果直接给了一个这样的排列怎么做。很显然，如果将其转化为图，由于一个点入度出度都是 $1$，那么整个图都是由若干简单环组成。不难想到两个不联通的环之间对其尝试删横杠没有任何意义，所以我们想一下一个大小为 $n$ 的环至少要删几条边。尝试归纳。

首先由于横杠的添加只能在相邻两个之间，所以任何一个环内部的所有元素在数组中必然形成一个子段。

对于一个大小为 $1$ 的环，即自环，不用进行任何操作就合法了。

对于一个大小为 $2$ 的环，其必然由两个自环在某一条横杠加入后重组形成的，删去这条横杠即可。

对于一个大小为 $3$ 的环，其必然由两个大小相加为 $3$ 的环在某一条横杠加入后重组形成的，删去这条横杠后对剩下的两个环分别做之前的操作即可。

以此类推，一次删横杠后必然使得这个环分裂一次，而一个大小为 $n$ 的环需要分裂 $n - 1$ 次，所以任意一个环对答案的贡献就是他的大小减 $1$。所以，一张图的答案就是柱子数量减去连通块个数。

剩下的就是套路了。考虑如何加入修改，发现对于任意两个横杠，他们的排列是可以直接映射访问的，并且这个性质也不局限于对于两个横杠。对于两个排列，只要满足第一个内部的所有横杠都高于第二个，他们合并的结果就是第二个排列映射到第一个。考虑这个东西可以做到 $O(w)$ 合并，我们又需要单点修改全局查询合并后结果，不难想到线段树。于是这题就做完了。

```cpp
#include<bits/stdc++.h>
#define N 200010
#define ls nw << 1
#define rs nw << 1 | 1
using namespace std;
int n, h, q;
bool vis[21];
int ans, j;
int seg[21][N * 4];
inline int rd()
{
    static int x; static unsigned char c; x = 0;
a:  c = getc(stdin); if (c < '0' || c > '9') goto a;
b:  x = x * 10 + (c & 0xf), c = getc(stdin); if (c >= '0' && c <= '9') goto b;
    return x;
}
void build(int l, int r, int nw)
{
    for (int i = 1; i <= n; i++) seg[i][nw] = i;
    if (l == r) return;
    int mid = (l + r) / 2;
    build(l, mid, ls);
    build(mid + 1, r, rs);
}
void modify(int l, int r, int nw, int p, int u, int v)
{
    if (l == r) return swap(seg[u][nw], seg[v][nw]);
    int mid = (l + r) / 2;
    if (p <= mid) modify(l, mid, ls, p, u, v);
    else modify(mid + 1, r, rs, p, u, v);
    for (int i = 1; i <= n; i++) seg[i][nw] = seg[seg[i][ls]][rs];
}
int main()
{
    n = rd(); h = rd(); q = rd();
    build(1, h, 1);
    while (q--)
    {
        int y, u, v;
        y = rd(); u = rd(); v = rd();
        modify(1, h, 1, y, u, v);
        memset(vis, 0, sizeof vis);
        ans = 0;
        for (int i = 1; i <= n; i++)
            if (!vis[i])
                for (ans++, j = i; !vis[j]; j = seg[j][1])
                    vis[j] = 1;
        cout << n - ans << '\n';
    }
    return 0;
}
```
