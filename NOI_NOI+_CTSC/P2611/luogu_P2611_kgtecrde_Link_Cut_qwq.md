首先答案等于所有矩形的个数减去里面没有资源点的矩形的个数，前者较为简单，考虑求出后者。

我们考虑求出以每条线 $y ∈ [1, c]$ 为顶边的合法矩形的数量，于是维护一条扫描线从下往上扫。扫描过程中维护一棵线段树，每个节点 $[L,R]$，设 $mid$ 为其断点，保存左侧边界位于 $[L, mid]$，右侧边界位于 $[mid + 1, R]$，顶边为当前扫描线的合法矩形的数量。

我们对 $x$ 坐标在 $[L, mid]$ 侧的资源点按照其 $x$ 坐标维护递减的单调栈，$[mid + 1, R]$ 侧的资源点按照其 $x$ 坐标维护递增的单调栈。

我们遇到一个资源点时，就在线段树中加入它，即按照 $x$ 坐标加入到每层节点对应的单调栈中。删除或加入一个点时，需将其对答案的贡献减掉或加上。以加入节点为例，设其 $y$ 坐标为 $y1$，栈顶节点 $y$ 坐标为 $y2$，贡献为**当前节点保存的点中**底边 $y$ 坐标在 $(y2, y1]$ 之间的合法矩形数量。我们可以对单调栈维护前缀求解，具体地（以右侧单调栈为例），对于每个点 $(x1, y1)$，其单调栈前侧的点 $(x2, y2)$，维护 $(x1 - mid) \times (y1 - y2)$ 的前缀和。当左侧加入点时，对于加入的点和栈顶结点在右侧栈中二分并前缀和做差即可得到贡献，删除也差不多。

当扫描线高度由 $y - 1$ 增加为 $y$ 时，需要将每个节点 $[L, R]$ 的答案加上 $(mid - L + 1) \times (R - mid)$ 并在左侧栈中加入一个点 $(L - 1, y)$ 和在右侧加入 $(R + 1, y)$。但我们不能每个节点一一操作，可以当我们访问到该节点时再加，可以记录该节点上次被访问是什么时候，再把这些次的一并操作。同时我们还需得到线段树上每个节点的答案的和，我们可以在根处维护一个子树的总和，然后从下向上完成转移即可。

每个点只会在每层的单调栈中入栈一次，所以总共入栈次数为 $O(n\log R)$，每次出入栈都需要二分，因此总复杂度 $O(n\log^2 R)$。因为每个节点的栈中节点的 $x$ 坐标不会重复，因此空间复杂度 $O(R \log R)$。该做法不需要数据随机。

code:

```cpp
#include <bits/stdc++.h>
#define ls (u << 1)
#define rs (u << 1 | 1)
using namespace std;

typedef long long LL;

const int N = 100010;
const int M = 40040;

struct Node {int x, y;} a[N];

struct node {LL x, y, sum;};

struct Tree {
    node *vl, *vr;
    LL x, sum, lst, tl, tr;

    LL qryr(int d, LL m) {
        if (d > lst) return 0;
        int l = 1, r = tr;
        while (l <= r) {
            int mid = l + r >> 1;
            if (vr[mid].y >= d) r = mid - 1;
            else l = mid + 1;
        }
        return vr[tr].sum - vr[l].sum + 
        (vr[l].y - d + 1) * (vr[l].x - 1 - m);
    }

    LL qryl(int d, LL m) {
        if (d > lst) return 0;
        int l = 1, r = tl;
        while (l <= r) {
            int mid = l + r >> 1;
            if (vl[mid].y >= d) r = mid - 1;
            else l = mid + 1;
        }
        return vl[tl].sum - vl[l].sum + 
        (vl[l].y - d + 1) * (m - vl[l].x);
    }
} t[M << 2];

int n;
LL R, C, ans;

bool cmp(Node x, Node y) {return x.y < y.y;}

void build(int u, int L, int R) {
    if (L == R) {
        t[u].vl = new node[5]();
        t[u].vr = new node[5]();
        return;
    }
    int mid = L + R >> 1;
    build(ls, L, mid); build(rs, mid + 1, R);
    t[u].vl = new node[mid - L + 1 + 5]();
    t[u].vr = new node[R - mid + 5]();
    t[u].vl[++t[u].tl] = {mid, 0, 0};
    t[u].vr[++t[u].tr] = {mid + 1, 0, 0};
}

void update(int u, LL L, LL R, LL x, LL y) {
    if (L == R) {
        if (L != x) t[u].x += y - t[u].lst, t[u].sum += y - t[u].lst;
        else t[u].x = 0, t[u].sum = 0;
        t[u].lst = y; return;
    }
    LL mid = L + R >> 1;
    t[u].x += (y - t[u].lst) * (mid - L + 1) * (R - mid);
    t[u].sum += (R - L + 2) * (R - L + 1) / 2 * (y - t[u].lst);
    t[u].lst = y;
    if (L > x || R < x) return;
    update(ls, L, mid, x, y);
    update(rs, mid + 1, R, x, y);
    int lst = t[u].sum, lstx = t[u].x;
    if (t[u].vr[t[u].tr].y != y) {
        while (t[u].vr[t[u].tr].x == R + 1) t[u].tr--;
        t[u].vr[t[u].tr + 1] = {R + 1, y, t[u].vr[t[u].tr].sum + (R - mid) * (y - t[u].vr[t[u].tr].y)},
        t[u].tr++;
    }
    if (t[u].vl[t[u].tl].y != y) {
        while (t[u].vl[t[u].tl].x == L - 1) t[u].tl--;
        t[u].vl[t[u].tl + 1] = {L - 1, y, t[u].vl[t[u].tl].sum + (mid - L + 1) * (y - t[u].vl[t[u].tl].y)},
        t[u].tl++;
    }
    if (x <= mid) {
        if (t[u].vl[t[u].tl].y == y && t[u].vl[t[u].tl].x >= x) {
            t[u].sum = t[ls].sum + t[rs].sum + t[u].x;
            return;
        }
        while (t[u].tl >= 2 && t[u].vl[t[u].tl].x <= x) {
            t[u].x -= (t[u].qryr(t[u].vl[t[u].tl - 1].y + 1, mid) - t[u].qryr(t[u].vl[t[u].tl].y + 1, mid)) * (mid - t[u].vl[t[u].tl].x);
            t[u].tl--;
        }
        t[u].x += t[u].qryr(t[u].vl[t[u].tl].y + 1, mid) * (mid - x);
        t[u].vl[t[u].tl + 1] = {x, y, t[u].vl[t[u].tl].sum + (mid - x) * (y - t[u].vl[t[u].tl].y)};
        t[u].tl++;
    } else {
        if (t[u].vr[t[u].tr].y == y && t[u].vr[t[u].tr].x <= x) {
            t[u].sum = t[ls].sum + t[rs].sum + t[u].x;
            return;
        }
        while (t[u].tr >= 2 && t[u].vr[t[u].tr].x >= x) {
            t[u].x -= (t[u].qryl(t[u].vr[t[u].tr - 1].y + 1, mid) - t[u].qryl(t[u].vr[t[u].tr].y + 1, mid)) * (t[u].vr[t[u].tr].x - 1 - mid);
            t[u].tr--;
        }
        t[u].x += t[u].qryl(t[u].vr[t[u].tr].y + 1, mid) * (x - 1 - mid);
        t[u].vr[t[u].tr + 1] = {x, y, t[u].vr[t[u].tr].sum + (x - 1 - mid) * (y - t[u].vr[t[u].tr].y)};
        t[u].tr++;
    }
    t[u].sum = t[ls].sum + t[rs].sum + t[u].x;
}

int main() {
    cin >> R >> C >> n;
    for (int i = 1; i <= n; i++)
        scanf("%d%d", &a[i].x, &a[i].y);
    sort(a + 1, a + n + 1, cmp);
    build(1, 1, R);
    int now = 1;
    for (int i = 1; i <= C; i++) {
        while (a[now].y == i) update(1, 1, R, a[now].x, a[now].y), now++;
        ans += t[1].sum + (R + 1) * R / 2 * (i - t[1].lst);
    }
    cout << (R + 1) * R / 2 * (C + 1) * C / 2 - ans << endl;
    return 0;
}
```
