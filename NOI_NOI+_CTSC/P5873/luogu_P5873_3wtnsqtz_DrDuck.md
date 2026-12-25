**前置芝士：CDQ 分治**

~~难得的独立紫，写篇题解庆祝一下。~~

这道题和离线二维数点的区别，就是点和矩形是混杂着加进来的，要考虑先后顺序。

考虑加入一维时间轴，将所有点按加入时间为第一关键字排序，横坐标为第二关键字排序，纵坐标为第三关键字排序。这样就变成了经典的三维偏序问题。

为了下文方便，先下个定义。

询问点：在 CDQ 分治的过程中，仅仅用来查询偏序结果的点。

实点：在 CDQ 分治的过程中，被询问点所计入结果的点。

点的权值：实点对询问点的贡献。

三维偏序对数：对于询问点 $(t, x, y)$，计算实点 $(t_i, x_i, y_i)$ 满足 $t_i \le t$，$x_i \le x$，$y_i \le y$ 的 $i$ 的数量。

对于点 $(x, y)$ 而言，假设其插入时间为 $t$，插入权值为 $1$ 的实点 $(t, x, y)$ 即可。

对于矩形而言，设询问矩形时间为 $t$，左下角坐标为 $(x_1,y_1)$，右上角坐标为 $(x_2,y_2)$，做以下操作：

* 把矩形拆成 $4$ 个询问点 $(t, x_1 - 1, y_1 - 1)$，$(t, x_1 - 1, y_2)$，$(t, x_2, y_1 - 1)$，$(t, x_2, y_2)$。

* 对于拆出的每个询问点 $(t, x, y)$，计算其三维偏序对数，然后做一个二维差分即可。即该矩形的查询结果为点 $(t, x_1 - 1, y_1 - 1)$ 的结果加上 $(t, x_2, y_2)$ 的结果减去 $(t, x_1 - 1, y_2)$ 的结果减去 $(t, x_2, y_1 - 1)$ 的结果。这个就是三维偏序的板子了。

然后你发现你连第二个样例都过不去。

注意了，这道题**加点后也要输出当前结果**！

那咋整啊？

~~跑两遍 CDQ 分治~~。

一次计算加入点对矩形的贡献，一次计算加入矩形对点的贡献。跑第二次 CDQ 分治的过程和上面大同小异，~~相信你们看了第一次的推导过程一定也能自己推出来第二次怎么做~~。

具体来说，对于插入时间为 $t$，左下角坐标为 $(x_1,y_1)$，右上角坐标为 $(x_2,y_2)$ 的矩形而言，做下面操作：

* 插入权值为 $1$ 的实点 $(x_1,y_1)$。
* 插入权值为 $-1$ 的实点 $(x_1,y_2 + 1)$。
* 插入权值为 $-1$ 的实点 $(x_2 + 1,y_1)$。
* 插入权值为 $1$ 的实点 $(x_2 + 1,y_2 + 1)$。

这样如果询问点点落在矩形里，矩形对询问点的贡献就刚好是 $1$ 了。不懂的可以画个图。

对于插入时间为 $t$ 的点 $(x, y)$ 而言，查询其三维偏序对数即可。

记得这样求得的答案要求前缀和，因为这样你求出来的是单个矩形或点对答案的贡献，而答案要求全局贡献。

时间复杂度 $O(n \log^2 n)$。
# CODE
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 4e+5 + 5;
int n, N, qtot;
bool flag;
int a[maxn], ans[maxn], b[maxn];
inline int lowbit(int x)
{
    return x & -x;
}
void add(int x, int y)
{
    for (int i = x; i <= N; i += lowbit(i))
    {
        a[i] += y;
    }
}
inline int sum(int x)
{
    int ret = 0;
    for (int i = x; i; i -= lowbit(i))
    {
        ret += a[i];
    }
    return ret;
}
struct node
{
    int x, y, id, op, val, tp;
    inline friend bool operator < (const node &x, const node &y)
    {
        return x.x < y.x;
    }
}q[maxn];
bool cmp(node x, node y)
{
    return x.id < y.id;
}
void CDQ(int l, int r)
{
    if (l == r)
    {
        return;
    }
    int mid = (l + r) / 2;
    CDQ(l, mid);
    CDQ(mid + 1, r);
    sort(q + l, q + mid + 1);
    sort(q + mid + 1, q + r + 1);
    int L = l;
    for (int R = mid + 1; R <= r; R++)
    {
        for (; L <= mid && q[L].x <= q[R].x; L++)
        {
            if ((!q[L].tp) ^ flag)
            {            
                add(q[L].y, q[L].val);
            }
        }
        if (q[R].tp ^ flag)
        {
            ans[q[R].id] += q[R].op * sum(q[R].y);
        }
    }
    for (int i = l; i < L; i++)
    {
        if ((!q[i].tp) ^ flag)
        {
            add(q[i].y, -q[i].val);
        }
    }
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        int op, xa, ya, xb, yb;
        cin >> op >> xa >> ya;
        if (op == 1)
        {
            b[++N] = xa;
            b[++N] = ya;
            q[++qtot] = {xa, ya, i, 1, 1, 0};
        }
        else
        {
            cin >> xb >> yb;
            b[++N] = xb;
            b[++N] = yb;
            b[++N] = ya - 1;
            b[++N] = xa - 1;
            q[++qtot] = {xb, yb, i, 1, 1, 1};
            q[++qtot] = {xb, ya - 1, i, -1, -1, 1};
            q[++qtot] = {xa - 1, yb, i, -1, -1, 1};
            q[++qtot] = {xa - 1, ya - 1, i, 1, 1, 1};
        }
    }
    sort(b + 1, b + N + 1);
    N = unique(b + 1, b + N + 1) - b - 1;
    for (int i = 1; i <= qtot; i++)
    {
        q[i].x = lower_bound(b + 1, b + N + 1, q[i].x) - b;
        q[i].y = lower_bound(b + 1, b + N + 1, q[i].y) - b;
    }
    flag = 0;
    CDQ(1, qtot);
    sort(q + 1, q + qtot + 1, cmp);
    for (int i = 1; i <= qtot; i++)
    {
        if (q[i].tp)
        {
            q[i].x++;
            q[i].y++;
        }
    }
    flag = 1;
    CDQ(1, qtot);
    for (int i = 1; i <= n; i++)
    {
        ans[i] += ans[i - 1];
        cout << ans[i] << '\n';
    }
    return 0;
} 
```
