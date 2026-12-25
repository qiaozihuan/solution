## 题意回顾

数轴上有一些格子，其中有 $ n $ 个棋子放在给定的格子上，要求将每个棋子都移动到对应给出的格子上，每个棋子都有一个时间限制。移动棋子时不能让棋子重合。判断满足要求的可行性。

保证棋子的初始位置和目标位置均单增给出，棋子最多有 $ 2 \times 10^5 $ 个。

## 分析

* 如果棋子之间不会互相阻挡，考虑贪心策略：对于截止时间靠前的棋子优先满足。证明：首先不同棋子的移动不会互相影响，所以这个棋子必须在时间限制内被移动一定的次数。而对于其他棋子的移动，截止时间都更靠后，所以这个棋子移动的所有操作一定只能在任何其他棋子的截止时间之前，又因为不同棋子的操作之间互相独立，所以安排在靠前一定不劣。
* 考虑棋子之间阻挡的情况，如果截止时间靠前的棋子无法被满足，则肯定不可能存在合理的移动方案。而考虑为了让当前棋子移动到目标位置而移动的其他棋子，具有性质是这些因为“避让”进行的移动操作必然和为了到达目标位置的操作是顺路的。证明：考虑当前棋子和因避让而移动的棋子，若当前棋子向右移动，则因避让而移动的棋子在移动前就在这个棋子右面，因为棋子不可互相跨越，所以相对位置左右关系一定不变，因此因避让而移动的棋子的目标位置一定比当前操作的棋子的目标位置更靠右，向左移动同理。
* 同理，因为棋子之间相对位置左右关系不变的道理和题目给出的性质，可以得出一个棋子到达终点后必然不会被因为避让再行移动。
* 因此我们得到贪心策略：
  * 找到截止时间最早且未被完成的棋子 $ u $。
  * 若 $ u $ 已经到达目标位置，则视为被完成。
  * 将 $ u $ 的当前位置和目标位置之间的棋子避让到目标位置之后，且避让距离最短（即这些因避让而移动的棋子顺次排列在当前操作棋子的目标位置后面连续的一些格子）。
  * 将 $ u $ 移动到目标位置。
  * 根据此策略不难设计一个 $ O(n^2) $ 的实现。
* 考虑将棋子之间互不重合的条件弱化为棋子之间互不跨越，将每个棋子坐标减去编号即可（小于号化小于等于号标准操作），此时避让即为统一移动到当前操作目标位置，避让距离不难转化式子为区间求和问题，寻找避让范围由棋子互不跨越即位置单调不降的性质转化为找出数列中某个数的前驱/后继，此时可以由一棵支持线段树上二分、区间求和、区间覆盖的懒标记线段树以 $ O(n \log n) $ 的复杂度实现。

## 参考实现

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <utility>
#define ll long long
using namespace std;
int c, T;
namespace BoatDevil {
    const int N = 2e5 + 5;
    int n;
    int a[N], b[N];
    ll tm[N];
    pair<ll, int> pr[N];
    struct node {
        ll sum;//all sum
        int rt;//right value
        node(ll sum_range = 0, int rt_range = 0) {
            sum = sum_range, rt = rt_range;
        }
    } d[N * 4];
    int c[N * 4];//cover (0=no cover)
    node operator+(node p1, node p2) {
        p2.sum += p1.sum;
        return p2;
    }
    inline void pushdown(int s, int t, int p) {
        int mid = (s + t) >> 1;
        if(!c[p]) return;
        if(c[p]) c[p * 2] = c[p * 2 + 1] = c[p];
        d[p * 2] = node((ll)(mid - s + 1) * c[p], c[p]);
        d[p * 2 + 1] = node((ll)(t - mid) * c[p], c[p]);
        c[p] = 0;
    }
    void build(int s, int t, int p) {
        c[p] = 0;
        if(s == t) {
            d[p] = node(a[s], a[s]);
            return;
        }
        int mid = (s + t) >> 1;
        build(s, mid, p * 2);
        build(mid + 1, t, p * 2 + 1);
        d[p] = d[p * 2] + d[p * 2 + 1];
    }
    int Find(int v, int s, int t, int p) {
        if(s == t) return s;
        int mid = (s + t) >> 1;
        pushdown(s, t, p);
        if(d[p * 2].rt >= v) return Find(v, s, mid, p * 2);
        return Find(v, mid + 1, t, p * 2 + 1);
    }
    ll getsum(int l, int r, int s, int t, int p) {
        if(l <= s && t <= r) return d[p].sum;
        int mid = (s + t) >> 1;
        pushdown(s, t, p);
        ll jsx = 0;
        if(l <= mid) jsx += getsum(l, r, s, mid, p * 2);
        if(mid < r) jsx += getsum(l, r, mid + 1, t, p * 2 + 1);
        return jsx;
    }
    void cover(int l, int r, int v, int s, int t, int p) {
        if(l <= s && t <= r) {
            d[p] = node((ll)v * (t - s + 1), v);
            c[p] = v;
            return;
        }
        int mid = (s + t) >> 1;
        pushdown(s, t, p);
        if(l <= mid) cover(l, r, v, s, mid, p * 2);
        if(mid < r) cover(l, r, v, mid + 1, t, p * 2 + 1);
        d[p] = d[p * 2] + d[p * 2 + 1];
    }
    bool lwhzkj() {
        scanf("%d", &n);
        for(int i = 1; i <= n; i++) scanf("%d%d%lld", &a[i], &b[i], &tm[i]), pr[i] = (pair<ll, int>){tm[i], i};
        sort(pr + 1, pr + n + 1);
        for(int i = 1; i <= n; i++) a[i] -= i - 1, b[i] -= i - 1;
        build(1, n, 1);
        ll tim = 0;
        for(int i = 1; i <= n; i++) {
            int u = pr[i].second;
            if(getsum(u, u, 1, n, 1) < b[u]) {
                int r = (b[u] > d[1].rt) ? n : (Find(b[u], 1, n, 1) - 1);
                tim += (ll)b[u] * (r - u + 1) - getsum(u, r, 1, n, 1);
                cover(u, r, b[u], 1, n, 1);
            } else if(getsum(u, u, 1, n, 1) > b[u]) {
                int l = Find(b[u] + 1, 1, n, 1);
                tim += getsum(l, u, 1, n, 1) - (ll)b[u] * (u - l + 1);
                cover(l, u, b[u], 1, n, 1);
            }
            if(tim > tm[u]) {
                return false;
            }
        }
        return true;
    }
};
int main() {
    //freopen("move.in", "r", stdin);
    //freopen("move.out", "w", stdout);
    scanf("%d%d", &c, &T);
    for(int ti = 1; ti <= T; ti++) {
        if(BoatDevil::lwhzkj()) puts("Yes");
        else puts("No");
        //wlzhjk
    }
    return 0;
}
```
