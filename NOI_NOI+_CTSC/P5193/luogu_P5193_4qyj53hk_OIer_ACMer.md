~~爆炸就是艺术~~


------------
这道题对于我这种蒟蒻来说难度稍大~~说白了就是废了~~。但是，遇到困难，就要微笑着面对它。:)

## 前置知识
切比雪夫距离、熟练运用指针、连通块，还有并查集


## 大致思路
在建图的时候，所有**可能爆炸的边**连起来那么就转换成求无向图的**连通块**个数，这个用**并查集**实现，困难度减一。紧接着，就是建边的细节。我们可以发现，如果用欧几里得距离或者曼哈顿距离做，太过于复杂（因为只用于**半径**有关系），所以就用稍微简单一点的切比雪夫距离作为建边标准。但是建边可能有 $O(n  ^ {2})$ 条，考虑优化建边，将所有点按 $x$ 坐标排序，那么对于每个点只要考虑对**纵坐标的前驱后继点**相连那么连通块的点都能够相连用 map 数组维护即可。

## 说明
由于本人实力有限，部分思路参考[大佬博客](https://www.cnblogs.com/Spare-No-Effort/p/14980848.html) 。

具体代码：

```c++

#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100011;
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
struct node
{
    int x, y;
} a[N];
int n, R, fa[N], ans;
map<int, int> weizhi1;
map<int, int>::iterator it;//参考大佬写的指针
bool cmp(node x, node y)
{
    return x.x < y.x || (x.x == y.x && x.y < y.y);
}
int find(int x)
{
    if (x == fa[x])
    {
        return x;
    }
    return fa[x] = find(fa[x]);
}
void united(int x, int y)
{
    int father = find(x), fab = find(y);
    if (father != fab)
    {
        fa[father] = fab, ans--;
    }
}
signed main()
{
    n = read(), R = read();
    ans = n;
    for (int i = 1; i <= n; i++)
    {
        fa[i] = i;
    }
    for (int i = 1; i <= n; i++)
    {
        int x = read(), y = read();
        a[i] = (node){x + y, x - y};
    }
    sort(a + 1, a + 1 + n, cmp);
    for (int i = 1, j = 1; i <= n; i++)
    {
        for (; a[j].x + R < a[i].x; j++)
        {
            if (weizhi1[a[j].y] == j)
            {
                weizhi1.erase(a[j].y);
            }
        }
        it = weizhi1.lower_bound(a[i].y);//找出第一个小于纵坐标的坐标数对
        if (it != weizhi1.end())
        {
            if (a[i].y + R >= it->first)
            {
                united(it->second, i);
            }
        }
        if (it != weizhi1.begin())
        {
            it--;
            if (it->first + R >= a[i].y)
            {
                united(it->second, i);
            }
        }
        weizhi1[a[i].y] = i;
        //保存答案，以便下次查找
    }
    cout << ans;
    return 0;
}

```
