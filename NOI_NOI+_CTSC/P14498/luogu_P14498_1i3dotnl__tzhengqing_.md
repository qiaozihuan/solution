这里有两种做法：正常做法和爆标做法。

**正常做法**

首先推一下性质。

由题目不等式可知 $\max(dis(q_1,q_i),dis(q_i,q_{i + 1})) < dis(q_1,q_{i + 1})$，于是可知 $q_i$ 到 $q_1$ 的距离单调递增，所以我们只需要求出 $q_1$ 即可。

又可知 $dis(q_1,q_n) > dis(q_x,q_n) > dis(q_x,q_y)$，所以对于任意 $1 < x < y < n$，$dis(q_x,q_y)$ 的大小都没有 $dis(q_1,q_n)$ 大，所以 $q_1,q_n$ 是平面内最远的两个点。

于是此题就变成了【模板】最远点对，在这个点对中选一个点当做 $q_1$，然后其余点按照到 $q_1$ 的距离升序排序，这道题就做完了。复杂度 $\mathcal{O}(n \log n)$。


:::info[代码]
```cpp
#include <iostream>
#include <cmath>
#include <algorithm>
#define int long long
using namespace std;
int n,top;
double ans;
struct node
{
	int x,y,id;
}a[200005],stk[200005],q1;
bool cmp(node e,node f)
{
	if(e.x != f.x)return e.x < f.x;
	return e.y < f.y;
}
node jian(node b,node c)
{
	b.x -= c.x;b.y -= c.y;
	return b;
}
int chazhi(node b,node c,node d)
{
	c = jian(c,b);
	d = jian(d,b);
	return c.x * d.y - c.y * d.x;
}
int dis(node x,node y)
{
    return (x.x - y.x) * (x.x - y.x) + (x.y - y.y) * (x.y - y.y);
}
bool cmp2(node e,node f)
{
    return dis(e,q1) < dis(f,q1);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin >> n;ans = 0;
    for(int i = 1;i <= n;i ++)cin >> a[i].x >> a[i].y,a[i].id = i;
    sort(a + 1,a + n + 1,cmp);
    top = 0;
    for(int i = 1;i <= n;i ++)
    {
        while(top > 1 && chazhi(stk[top - 1],stk[top],a[i]) <= 0)top --;
        stk[++top] = a[i];
    }
    int kat = top;
    for(int i = n - 1;i >= 1;i --)
    {
        while(top > kat && chazhi(stk[top - 1],stk[top],a[i]) <= 0)top --;
        stk[++top] = a[i];
    }
    top --;
    for(int i = 1,J = 2;i <= top;i ++)
    {
        while(chazhi(stk[i],stk[i % top + 1],stk[J % top + 1]) > chazhi(stk[i],stk[i % top + 1],stk[J]))J = J % top + 1;
        if(dis(stk[i],stk[J]) > ans)ans = dis(stk[i],stk[J]),q1 = stk[J];
        if(dis(stk[i % top + 1],stk[J]) > ans)ans = dis(stk[i % top + 1],stk[J]),q1 = stk[J];
    }
    sort(a + 1,a + n + 1,cmp2);ans = 0;
    for(int i = 2;i <= n;i ++)
        ans += sqrtl(dis(a[i],a[i - 1]));
    printf("%.9lf",ans);
}
```
:::

**爆标做法**

观察到题解区没有的做法，不需要旋转卡壳，代码特别好写。

我们思考一个问题：$q_1$ 真的必须要用旋转卡壳来求出吗？

这里给一个容易忽视的性质：对于任意一个点 $x$，距离它最远的点一定是 $q_1$ 或 $q_n$！

考虑证明这一件事，就是我们设 $x$ 这个点在 $q$ 中的位置是 $q_{pos}$，那么假设与它最远的点 $q_p$ 满足 $p \neq 1$ 且 $p \neq n$：

- 若 $pos < p$，则 $dis(q_{pos},q_p) > dis(q_1,q_p)$，与题目矛盾。

- 若 $pos > p$，则 $dis(q_p,q_{pos}) > dis(q_p,q_n)$，也与题目矛盾。

于是我们随便选一个点，记录与它距离最远的点当作 $q_1$，其余点按照到 $q_1$ 的距离升序排序，于是就做完了。

:::info[代码]
```cpp
#include <iostream>
#include <cmath>
#include <algorithm>
#define int long long
using namespace std;
int n,top;
double ans;
struct node
{
	int x,y;
}a[200005],q1;
int dis(node x,node y)
{
    return (x.x - y.x) * (x.x - y.x) + (x.y - y.y) * (x.y - y.y);
}
bool cmp2(node e,node f)
{
    return dis(e,q1) < dis(f,q1);
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin >> n;ans = 0;
    for(int i = 1;i <= n;i ++)cin >> a[i].x >> a[i].y;
    for(int i = 2;i <= n;i ++)
        if(ans < dis(a[1],a[i]))ans = dis(a[1],a[i]),q1 = a[i];
    sort(a + 1,a + n + 1,cmp2);ans = 0;
    for(int i = 2;i <= n;i ++)
        ans += sqrtl(dis(a[i],a[i - 1]));
    printf("%.9lf",ans);
}
```
:::
