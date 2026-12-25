完全图 MST，不难想到使用 Boruvka 算法。

那么每轮合并连通块时，需要对每个点找到连通块外的最近点，我们存在每轮复杂度 $O(n\log{n})$ 的数点做法，但是考虑使用 kdt 乱搞草过去。

但是 kdt 邻域查询的复杂度没有保证，单次最坏是 $O(n)$ 的，因此加上若干优化或卡常：

- 使用结构体封装节点信息。

- 使用 oi-wiki 上提供的 [kdt 邻域查询](https://oi-wiki.org/ds/kdt/#%E9%82%BB%E5%9F%9F%E6%9F%A5%E8%AF%A2) 剪枝。

- 每个节点维护子树是否在同一个连通块中，查询时若查询点与整棵子树处于同一连通块则返回，回溯时顺便维护即可。

- 每轮先 `find(x)` 出每个点并查集的根，查询时直接调用 `fa[x]` 而不是 `find(x)`。

- 使用方差建树而不是轮换建树。

总复杂度应该最优 $O(n\log^2{n})$ 最劣 $O(n^2\log{n})$？毕竟 kdt 邻域查询复杂度很玄学……

[提交记录](https://www.luogu.com.cn/record/225591382)

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace staring
{
    using LL = long long;
    using ULL = unsigned long long;
    #define fir first
    #define sec second

    #define FOR(i,a,b) for(int i = (a), i##E = (b); i <= i##E; i ++)
    #define ROF(i,a,b) for(int i = (a), i##E = (b); i >= i##E; i --)

    template <typename TYPE>
    int gmax(TYPE &x, const TYPE& y) {return x < y ? x = y, 1 : 0;}
    template <typename TYPE>
    int gmin(TYPE &x, const TYPE& y) {return y < x ? x = y, 1 : 0;}

    static constexpr int SIZE = 1 << 20;
    static char buffin[SIZE]{}, *pin1{}, *pin2{};
    static char buffout[SIZE]{}, *pout{buffout};
    #define GETC() (pin1 == pin2 && (pin2 = (pin1 = buffin) + fread(buffin, 1, SIZE, stdin), pin1 == pin2)? EOF : *pin1++)
    #define PUTC(c) (pout - buffout == SIZE && (fwrite(buffout, 1, SIZE, stdout), pout = buffout), (*pout++ = c))
    
    template <typename TYPE>
    void read(TYPE &x)
    {
        static int signf{0}, chin{0};
        x = signf = 0, chin = GETC();
        while(chin < '0' || chin > '9') signf |= chin == '-', chin = GETC();
        while(chin >= '0' && chin <= '9') x = (x << 3) + (x << 1) + (chin ^ 48), chin = GETC();
        if(signf) x = -x;
    }
    template <typename TYPE, typename... TYPEs>
    void read(TYPE &x, TYPEs &...xs)
    {
        read(x), read(xs...);
    }

    template <typename TYPE>
    void write(TYPE x, char ch = '\n')
    {
        static int stack[64]{}, top{0};
        !x && PUTC('0'), x < 0 && (x = -x, PUTC('-'));
        while(x) stack[top++] = x % 10, x /= 10;
        while(top) PUTC(stack[--top] | 48);
        if(ch) PUTC(ch);
    }
    template <typename TYPE, typename... TYPEs>
    void write(TYPE x, TYPEs ...xs)
    {
        write(x, ' '), write(xs...);
    }

}using namespace staring;

constexpr int N = 2e5 + 5;

array <int, 3> pnt[N];
array <int, 7> tr[N];
int fa[N], sz[N];
array <int, 3> cur[N];

int find(int x)
{
    while(x != fa[x])
        x = fa[x] = fa[fa[x]];
    return x;
}

void merge(int x, int y)
{
    x = find(x), y = find(y);
    if(x == y) return;
    if(sz[x] < sz[y]) swap(x, y);
    fa[y] = x, sz[x] += sz[y];
}

int build(int l, int r)
{
    if(l > r) return 0;
    int m = (l + r) >> 1;

    double sumx = 0, avgx = 0, sumy = 0, avgy = 0;
    FOR(i, l, r)
    {
        sumx += 1ll * pnt[i][0] * pnt[i][0];
        avgx += pnt[i][0];
        sumy += 1ll * pnt[i][1] * pnt[i][1];
        avgy += pnt[i][1];
    }
    sumx /= r - l + 1, sumy /= r - l + 1;
    avgx /= r - l + 1, avgy /= r - l + 1;
    int u = sumx - avgx * avgx < sumy - avgy * avgy;
    nth_element(pnt + l, pnt + m, pnt + r + 1,
        [&u](auto a, auto b){return a[u] < b[u];});
    
    tr[m][0] = tr[m][1] = pnt[m][0];
    tr[m][2] = tr[m][3] = pnt[m][1];
    if(l == r) return l;
    tr[m][4] = build(l, m - 1);
    tr[m][5] = build(m + 1, r);
    if(tr[m][4])
    {
        gmin(tr[m][0], tr[tr[m][4]][0]);
        gmax(tr[m][1], tr[tr[m][4]][1]);
        gmin(tr[m][2], tr[tr[m][4]][2]);
        gmax(tr[m][3], tr[tr[m][4]][3]);
    }
    if(tr[m][5])
    {
        gmin(tr[m][0], tr[tr[m][5]][0]);
        gmax(tr[m][1], tr[tr[m][5]][1]);
        gmin(tr[m][2], tr[tr[m][5]][2]);
        gmax(tr[m][3], tr[tr[m][5]][3]);
    }
    return m;
}

int dist(int p, int k)
{
    int d = 0;
    d += max(tr[p][0] - pnt[k][0], 0);
    d += max(pnt[k][0] - tr[p][1], 0);
    d += max(tr[p][2] - pnt[k][1], 0);
    d += max(pnt[k][1] - tr[p][3], 0);
    return d;
}

void query(int p, int k, int &c, int &f, int &t)
{
    if(!p) return;
    if(fa[p] != fa[k])
    {
        if(gmin(c, abs(pnt[p][0] - pnt[k][0]) + abs(pnt[p][1] - pnt[k][1])))
            f = k, t = p;
    }
    else if(tr[p][6]) return;
    int dl = dist(tr[p][4], k), dr = dist(tr[p][5], k);
    if(dl < c && dr < c)
    {
        if(dl < dr)
        {
            query(tr[p][4], k, c, f, t);
            if(dr < c) query(tr[p][5], k, c, f, t);
        }
        else
        {
            query(tr[p][5], k, c, f, t);
            if(dl < c) query(tr[p][4], k, c, f, t);
        }
    }
    else
    {
        if(dl < c) query(tr[p][4], k, c, f, t);
        if(dr < c) query(tr[p][5], k, c, f, t);
    }
    tr[p][6] = 1;
    if(tr[p][4]) tr[p][6] &= tr[tr[p][4]][6] && fa[p] == fa[tr[p][4]];
    if(tr[p][5]) tr[p][6] &= tr[tr[p][5]][6] && fa[p] == fa[tr[p][5]];
}

void mainSolve()
{
    int n;
    read(n);
    FOR(i, 1, n)
    {
        auto &[x, y, id] = pnt[i];
        read(x, y), id = i;
    }
    
    LL res = 0;
    vector <pair <int, int>> edge;
    FOR(i, 1, n) fa[i] = i, sz[i] = 1;
    int rt = build(1, n);
    while(sz[find(1)] < n)
    {
        FOR(i, 1, n)
            find(i), cur[i][0] = 2e9;
        FOR(i, 1, n)
        {
            auto &[c, f, t] = cur[fa[i]];
            query(rt, i, c, f, t);
        }
        FOR(i, 1, n)
        {
            if(find(i) != i) continue;
            auto [c, f, t] = cur[i];
            if(find(t) == i) continue;
            merge(i, find(t)), res += c;
            edge.emplace_back(pnt[f][2], pnt[t][2]);
        }
    }
    write(res);
    for(auto [a, b] : edge)
        write(a, b);
}

int main()
{
    auto fileIO = [](string file)
    {
        string In = file + ".in";
        string Out = file + ".out";
        freopen(In.c_str(), "r", stdin);
        freopen(Out.c_str(), "w", stdout);
    };
    // fileIO("");

    int testCount = 1;
    // read(testCount);
    while(testCount--)
        mainSolve();

    fwrite(buffout, 1, pout - buffout, stdout);
    return 0;
}
```
