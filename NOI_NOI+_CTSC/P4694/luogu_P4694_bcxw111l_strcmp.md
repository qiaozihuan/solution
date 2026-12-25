**题目大意：** 给定每天将一个光盘送去工厂 A 或者工厂 B 的花费，每个光盘必须先经过工厂 A 再到工厂 B 才算是生产出一个光盘，一家工厂一天只能加工一个光盘，且同一张光盘在一天内生产出来是允许的。求生产 $k$ 张光盘的最小花费。

------------

有一个很显然的费用流模型，定义超级源汇 $s,t$，将 $s$ 拆为 $s$ 和 $s'$。则连边：

- $s \to s'$，容量为 $k$，费用为 $0$。

- $\forall i,\,s' \to i$，容量为 $1$，费用为 $a_i$。

- $\forall i,\,i \to t$，容量为 $1$，费用为 $b_i$。

- $i < n,\, i \to i + 1$，容量为 $+\infty$，费用为 $0$。

很显然因为一般的 MCMF 算法是 $\Theta(nmf)$ 的，数据范围不支持我们直接跑费用流，实测您如果使用了费用流，会获得 52pts 的高分。

我们猜测下它的性质。对于样例来说，当 $k \in [1,\,8]$ 时，结果如下：

```
4 10 20 32 46 60 77 95
```

对它差分一下。

```
4 6 10 12 14 14 17 18
```

我们注意到它的差分单调不减，正好是一个凸函数。

实际上，依据 MCMF 算法的过程，每次增广之后增广路的费用和必然不减少，由此得到费用流的凸性。所以，设 $f(x)$ 为生产出 $x$ 张光盘所需要的花费，则花费关于 $x$ 是一个凸函数。

凸函数有什么好维护的方法呢？凸函数，恰好选 $k$ 个，正好是 wqs 二分适用的范围。

极为通俗的讲，wqs 二分就是对 $k$ 的选择作一个整体的惩罚，让我们尽量在惩罚后全局最优的情况下多选点或少选点，直到正好选到 $k$ 个。这本质是二分斜率用一条直线去切这个凸函数。

对于这题来讲，如果我们只是要求费用最小，那么肯定不生产任何光盘费用最小。但如果我们每次生产出一个光盘，就能有一个 $c$ 的奖励（这题中 $c$ 显然为负），那么我们的算法就会倾向于去生产一些光盘，直到这个惩罚/奖励 $c$ 恰到好处，让我们的算法正好生产出了 $k$ 个光盘，那么答案减去 $k \times c$ 就是正确的答案。

现在的问题是怎么让我们的算法能够求出在减去奖励的情况下，所花费的最小费用。

继续返回到那个被毙掉的费用流模型。（注意，由于 wqs 二分的处理，我们不需要再将 $s$ 连向 $s'$，且 $s \to i$ 的费用增加 $c$）

我们考虑倒序处理，枚举 $n$ 到 $1$ 并插入点。

![](https://cdn.luogu.com.cn/upload/image_hosting/8csvrc5z.png)

如图所示，橙点即为新插入的点，注意到，如果不需要走反向边，我们每次必然增广到满足 $b_i$ 最小的且还没有流满的边。于是我们可以用一个堆维护 $b_i$，设 $i$ 流向 $j$。记录 $i$ 有一个反向边（也是用堆维护），将 $b_j$ 弹出，减去奖励即可。

考虑走反向边的情况，我们可能有如下两种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/60dtx5zy.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/edxsajew.png)

第一种是可能存在的，但我们可以证明第二种情况并不存在。因为看到 $t$ 到 $s$ 这条路径，也就是黄色细线标注起来的地方，它路径上的费用必然加起来是一个非负数，否则在匹配从左往右第四个结点时，我们必然不会增广它的反向路径。这时候我们还不如直接从 $s$ 走到 $t$。

现在我们可以维护第一种情况，这也可以装进堆里维护，每次从 $n$ 到 $1$ 让 $b_i$ 进堆，若匹配到的 $a_i$ 能使得总费用加上去不亏，则加上贡献，给堆里面装 $-a_i - c$，代表负权边即可。

参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
const int maxn = 6e5 + 10;
struct node {
    ll v; int t;
    inline int operator<(node a) const { return v != a.v ? v > a.v : t < a.t; }
}c[maxn];
int n, k; ll a[maxn], b[maxn]; ll ans = 0;
inline int check(ll c) {
    priority_queue<node>q;
    ll cnt = 0; ans = 0;
    for (int i = n; i >= 1; i--) {
        q.push({ b[i] , 1 });
        if (a[i] + q.top().v + c <= 0) {
            ans += a[i] + q.top().v + c;
            if (q.top().t) ++cnt; q.pop();
            q.push({ -a[i] - c, 0 });
        }
    }
    return cnt >= k;
}
int main() {
    scanf("%d%d", &n, &k);
    for (int i = 1; i <= n; i++) scanf("%lld", &a[i]);
    for (int i = 1; i <= n; i++) scanf("%lld", &b[i]);
    ll l = -1e16, r = 0, mid, real = 0;
    while (l <= r) {
        mid = l + r >> 1;
        if (check(mid)) real = mid, l = mid + 1;
        else r = mid - 1;
    }
    check(real);
    printf("%lld\n", ans - (ll)k * real);
    return 0;
}
```
