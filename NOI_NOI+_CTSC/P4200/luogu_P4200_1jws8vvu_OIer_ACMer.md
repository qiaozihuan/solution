~~早起的鸟儿有虫吃，早上山的人类被鸟揍。~~

------------
## 警钟敲烂：
这道题不要以为十分简单就轻视因为，鸟儿不是好惹的（在计算威力值时会炸空间）！！！

------------
## 大致思路：
首先，这道题由于涉及到了两种值：威力值和团结值，所以我们要开个 pair 类型的 map 数组 $mp$，第一个表示这个点的坐标，第二个则表示目前这个点的编号。

之后，我们要在输入的同时计算这个坐标有多少只鸟在这里守候，如果没有，则新建一个点，否则比较最大的威力值并统计团结值（也就是这个点鸟的数量）。接着，我们就要考虑一下**怎么构建平衡树**？由于我们已经知道每只鸟的坐标时时刻刻都在发生变化，所以我们不如就把每只鸟所在的坐标维护一颗 splay 树就好了。因此，我们就可以在统计完各只鸟坐标的情况后就直接进行插入操作，将这个点的情况插入到 splay 树中，并进行相应的翻转操作。

至于 $\operatorname{rotate}$ 函数和 $\operatorname{get},\operatorname{get}$ 之类的模板函数我就不再讲，至于 $\operatorname{pushdown}$ 函数，懂得都懂，就跟线段树一个方法，将 $ans1$ 数组和 $ans2$ 数组中的值直接通过 $lazy$ 懒标记下传或上传上去就可以了。

最终，经过不断的翻转、删除、新建等操作，我们会得到每只鸟的威力值与团结值，之后的操作就很简单，循环输出 $ans1$ 与 $ans2$ 数组各个位置的乘积就可以了，不过要注注，在输出之前我们还要再翻转一次，因为有时到了最后平
衡树并不平衡，所以多多翻转百利而无一害。还有一处小细节，就是 $\operatorname{rotate}$ 的时候最后更新 $x,y$ 节点信息的时候**一定要先更新** $y$！！！因为此时 $y$ 已经变成 $x$ 的儿子（因为翻转了嘛），显然要先更新儿子。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
const int maxn = 3e5 + 5;
int siz[maxn], f[maxn], son[maxn][2], val[maxn], tot_size, root[maxn], a[maxn];
int laz1[maxn], laz2[maxn], ans1[maxn], ans2[maxn], q[maxn], num, w[maxn];
map<pair<int, int>, int> mp;
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
int get(int x)
{
    return x == son[f[x]][1];
}
void clear(int x)
{
    son[x][1] = son[x][0] = siz[x] = f[x] = val[x] = laz1[x] = laz2[x] = 0;
}
void update(int x)
{
    siz[x] = siz[son[x][1]] + siz[son[x][0]] + 1;
    val[x] = max(max(val[son[x][1]], val[son[x][0]]), w[x]);
}
void rotate(int x)
{
    int y = f[x], z = f[y], type = get(x);
    son[y][type] = son[x][type ^ 1];
    f[son[x][type ^ 1]] = y;
    son[x][type ^ 1] = y;
    f[y] = x, f[x] = z;
    if (z)
    {
        son[z][y == son[z][1]] = x;
    }
    update(y);
    update(x);
}
void pushdown(int x)
{
    int k1 = laz1[x], k2 = laz2[x];
    for (int i = 0; i <= 1; i++)
    {
        if (son[x][i])
        {
            int j = son[x][i];
            ans1[j] = max(ans1[j], k1);
            ans2[j] = max(ans2[j], k2);
            laz1[j] = max(laz1[j], k1);
            laz2[j] = max(laz2[j], k2);
        }
    }
    laz1[x] = laz2[x] = 0;
}
void splay(int x, int &root)
{
    int top = 0;
    for (int fa = x; fa; fa = f[fa])
    {
        q[++top] = fa;
    }
    while (top)
    {
        pushdown(q[top--]);
    }
    for (int fa; fa = f[x]; rotate(x))
    {
        if (f[fa])
        {
            rotate(get(fa) == get(x) ? fa : x);
        }
    }
    root = x;
}
int find_pre(int p)
{
    int now = son[root[p]][0];
    while (son[now][1])
    {
        now = son[now][1];
    }
    return now;
}
void del(int p, int x)
{
    splay(x, root[p]);
    int now = root[p];
    if (!son[now][0] && !son[now][1])
    {
        clear(now);
        root[p] = 0;
        return;
    }
    for (int i = 0; i <= 1; i++)
    {
        if (!son[now][i])
        {
            root[p] = son[now][i ^ 1];
            f[root[p]] = 0;
            clear(now);
            return;
        }
    }
    x = find_pre(p);
    splay(x, root[p]);
    f[son[now][1]] = x;
    son[x][1] = son[now][1];
    clear(now);
    update(root[p]);
}
void insert(int &p, int x, int fa)
{
    if (!p)
    {
        p = x, f[p] = fa, val[p] = w[p], siz[p] = 1;
        return;
    }
    pushdown(p);
    if (!son[p][0])
    {
        insert(son[p][0], x, p);
    }
    else
    {
        insert(son[p][1], x, p);
    }
}
int main()
{
    int n = read();
    for (int i = 1; i <= n; i++)
    {
        w[i] = read();
        int x = read(), y = read();
        if (!mp.count(make_pair(x, y)))
        {
            mp[make_pair(x, y)] = ++num;
        }
        int k = mp[make_pair(x, y)];
        a[i] = k;
        ans1[i] = max(ans1[i], val[root[k]]);
        ans2[i] = max(ans2[i], siz[root[k]]);
        insert(root[k], i, 0);
        splay(i, root[k]);
        laz1[root[k]] = max(laz1[root[k]], w[i]);
        laz2[root[k]] = max(laz2[root[k]], siz[root[k]] - 1);
    }
    int q;
    q = read();
    while (q--)
    {
        int i = read(), x = read(), y = read();
        if (!mp.count(make_pair(x, y)))
        {
            mp[make_pair(x, y)] = ++num;
        }
        int k = mp[make_pair(x, y)], pre = a[i];
        a[i] = k;
        del(pre, i);
        ans1[i] = max(ans1[i], val[root[k]]);
        ans2[i] = max(ans2[i], siz[root[k]]);
        insert(root[k], i, 0);
        splay(i, root[k]);
        laz1[root[k]] = max(laz1[root[k]], w[i]);
        laz2[root[k]] = max(laz2[root[k]], siz[root[k]] - 1);
    }
    for (int i = 1; i <= n; i++)
    {
        splay(i, root[a[i]]);
        cout << 1ll * ans1[i] * ans2[i] << endl;
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/121916435)
