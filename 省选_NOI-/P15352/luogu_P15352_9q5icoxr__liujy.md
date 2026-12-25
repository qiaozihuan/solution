神仙题。

感谢 @[drancedric](https://www.luogu.com.cn/user/1012241) 教我怎么画图。

首先考虑暴力怎么写，对于每一次 $2$ 操作，直接暴力加边，时间复杂度为 $O(nq\alpha{(n)})$。
::::info[code]
```cpp
#include<bits/stdc++.h>
const int MAXN = 2e5 + 5;
int n, q;
struct DSU
{
    int fa[MAXN], mx[MAXN], mi[MAXN];
    inline void init(int n)
    {
        for(int i = 1; i <= n; i++)
            fa[i] = i, mx[i] = i, mi[i] = i;
    }
    inline int getf(int x)
    {
        if(fa[x] == x) return x;
        return fa[x] = getf(fa[x]);
    }
    inline void merge(int x, int y)
    {
        int xf = getf(x), yf = getf(y);
        if(xf == yf)
            return;
        fa[xf] = yf;
        mi[yf] = std::min(mi[yf], mi[xf]);
        mx[yf] = std::max(mx[yf], mx[xf]);
    }
    inline int q1(int x)
    {
        return mi[getf(x)];
    }
    inline int q2(int y)
    {
        return mx[getf(y)];
    }
}dsu;
int main()
{
    scanf("%d%d", &n, &q);
    dsu.init(n);
    for(int _ = 1, op, l, r, len, x; _ <= q; _++)
    {
        scanf("%d", &op);
        if(op == 1) scanf("%d", &x);
        else scanf("%d%d%d", &l, &r, &len);
        if(op == 1)
            printf("%d %d\n", dsu.q1(x), dsu.q2(x));
        else
        {
            for(int i = 0; i < len; i++)
                dsu.merge(l + i, r + i);
        }
    } return 0;
}
```
::::
瓶颈在于 $2$ 操作，考虑如何优化。

对于一次 $2$ 操作，可以看成若干次 $2$ 操作的结合体，具体可以看下面两张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/6iz4e64r.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

![](https://cdn.luogu.com.cn/upload/image_hosting/2mc2vg8v.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

红色的是原始序列，蓝色和紫色分别是可以被分割的区域，而灰色不行，因为红色序列中有一段区间没有被包含到。

分成两个区间比较方便，接下来考虑如何分成两个区间。

那分完这两个区间之后考虑这两个区间有什么性质比较好维护。区间长度是 $2$ 的整数次方是一个比较好的性质，可以很自然的想到 ST 表。

在下文中 $[l, r, s]$ 表示为满足 $2^s = r - l + 1$ 的区间 $[l, r]$。

接下来区间长度已经是 $2$ 的整数次幂了，就可以对于每一次要进行操作的区间 $[l, r, s]$，就可以每次分成 $[l, r, s - 1]$ 和 $[l + 2^{s - 1}, r + 2^{s - 1}, s - 1]$ 进行操作。

这么进行下来，操作 $2$ 的时间复杂度就成功降到了 $O(n\log{n})$ 了。
::::info[code]
```cpp
#include<bits/stdc++.h>
const int MAXN = 2e5 + 5, MAXM = 30;
int n, q;
int lg[MAXN], fa[MAXN][MAXM], mi[MAXN], mx[MAXN];
inline void init()
{
    lg[0] = -1;
    for(int i = 1; i <= n; i++)
        lg[i] = lg[i >> 1] + 1;
    for(int i = 1; i <= n; i++)
        fa[i][0] = i;
    for(int j = 1; j <= lg[n]; j++)
        for(int i = 1; i <= n; i++)
            fa[i][j] = i;
    for(int i = 1; i <= n; i++)
        mi[i] = mx[i] = i;
}
inline int getf(int x, int s)
{
    if(fa[x][s] == x) return x;
    return fa[x][s] = getf(fa[x][s], s);
}
inline void modify(int l, int r, int s)
{
    int xf = getf(l, s), yf = getf(r, s);
    if(xf == yf) return;
    fa[xf][s] = yf;
    if(!s)
    {
        mi[yf] = std::min(mi[yf], mi[xf]);
        mx[yf] = std::max(mx[yf], mx[xf]);
        return;
    }
    modify(l, r, s - 1), modify(l + (1 << (s - 1)), r + (1 << (s - 1)), s - 1);
}
int main()
{
    scanf("%d%d", &n, &q);
    init();
    for(int _ = 1, op, x, l, r, len; _ <= q; _++)
    {
        scanf("%d", &op);
        if(op == 1) scanf("%d", &x);
        else scanf("%d%d%d", &l, &r, &len);
        if(op == 1)
            printf("%d %d\n", mi[getf(x, 0)], mx[getf(x, 0)]);
        else
        {
            int s = lg[len];
            modify(l, r, s);
            modify(l + len - (1 << s), r + len - (1 << s), s);
        }
    } return 0;
}
```
::::
