### 前言

看大佬们都用的是我看不懂的代码过的，我就写了一份个人认为比较易懂的代码。

### 分析


对于这种有限制的操作，考虑 wqs 二分，其实这题也挺板的。

这题与 P2619 挺像的，方式是互通的。

简化问题，如果没有 $k$ 这个限制，就仅仅是跑一遍最小生成树了。但现在我们需要 $s$ 点**正好**连上 $k$ 条边。

回想一下，在一般的 `kruskal` 算法中，我们贪心将边权小的边放在前面进行处理，我们是否可以干预一下这个操作，使得与 $s$ 相连的边在前面呢？

答案是可以的，我们二分出一个偏移量 $mid$，使得若干有限制的边加上 $mid$ 排到无限制的边前面，通过改变 $mid$，可以控制出这些有限制的边的分布，我们每次跑 `kruskal`，同时统计与 $s$ 相连的边的个数 $num$，根据 $num$ 与 $k$ 的大小二分。

具体来说，我们使与 $s$ 相连的边加上 $mid$ 后跑 `kruskal`，跑 `kruskal` 的时候记录与 $s$ 相连的边的个数 $num$。当 $num\ge k$ 时，记录答案 $ans$，可以尝试使偏移量增大，使左端点 $l=mid+1$，当 $num<k$ 时，数量不够，尝试使偏移量变小来让与 $s$ 相连的边更前，即使右端点 $r=mid-1$。

一开始将与 $s$ 相连的边置为无限大，跑一下最小生成树，如果 $num>k$ 就直接输出 `Impossible` 即可。否则会被 hack 一个点。

另外注意一下二分的值域，以及排序时应使与 $s$ 相连的边放在前面，具体也可以看代码。

### 代码

应该比较好理解吧。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n, m, s, k;
const int N = 8e5 + 10;
struct node
{
    int x, y, w, id;
}p[N];
int fa[N];
int find(int x)
{
    return (x == fa[x] ? x : fa[x] = find(fa[x]));
}
int cnt, sum , num;
void init()
{
    cnt = sum = num = 0;
    for(int i = 1; i <= n; i++) fa[i] = i;
    //记得初始化
}
bool cmp(node a, node b)
{
    if(a.w == b.w) return a.id > b.id;//把与s相邻的边放前面，更容易取到
    return a.w < b.w;
}
int ans = -1;
void kruskal()
{
    //正常的kruskal
    sort(p + 1, p + m + 1, cmp);
    for(int i = 1; i <= m; i++)
    {
        int fx = find(p[i].x), fy = find(p[i].y);
        if(fx == fy) continue;
        fa[fx] = fy;
        cnt++;
        sum += p[i].w;
        num += p[i].id;
        if(cnt >= n - 1) return ;
    }
}
bool check()
{
    //设为无限大
    for(int i = 1; i <= m; i++) if(p[i].id) p[i].w += 1e9;
    init();
    kruskal();
    if(num > k) return 1;
    for(int i = 1; i <= m; i++) if(p[i].id) p[i].w -= 1e9;
    return 0;
}
signed main()
{
    scanf("%lld%lld%lld%lld", &n, &m, &s, &k);
    int br = 0;
    for(int i = 1; i <= m; i++)
    {
        int x, y, w;
        scanf("%lld%lld%lld", &x, &y, &w);
        p[i].x = x, p[i].y = y;
        p[i].w = w;
        p[i].id = (p[i].x == s || p[i].y == s);//记录一下
    }
    if(check())//一开始跑一遍
    {
        printf("Impossible\n");
        exit(0);
    }
    int l = -30010, r = 30010;
    while(l <= r)
    {
        int mid = (l + r) >> 1;
        for(int i = 1; i <= m; i++) if(p[i].id) p[i].w += mid;//改变与s相邻的边
        init();
        kruskal();
        if(num >= k)
        {
            l = mid + 1;
            ans = sum - k * mid;//修改放回来，还原出原来的答案
        }
        else r = mid - 1;
        for(int i = 1; i <= m; i++) if(p[i].id) p[i].w -= mid;//记得改回来
    }
    if(ans == -1) printf("Impossible");
    else printf("%lld\n", ans);
    return 0;
}
```
