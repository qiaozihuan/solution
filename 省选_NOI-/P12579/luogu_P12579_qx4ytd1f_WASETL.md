首先需要知道如何判断询问是否能确定整个数组。记 $s_i = \sum_{j = 1}^ia_j$，则每次知道 $\sum_{i = l}^ra_i$ 可以转化为知道 $s_r - s_{l - 1}$。最后的目标就是知道全部的 $s$ 的值。

$s_0 = 0$ 是已知的，所以询问区间 $[1, x]$ 就可以知道 $s_x$ 的值。进一步，询问 $[x + 1, y]$ 或 $[y, x]$ 可以知道 $s_y$ 的值。由此启发我们建立图论模型。每次询问将 $l - 1$ 和 $r$ 连边。若图连通则可以知道整个数组。

在这个题里面，每次询问的代价是 $\gcd_{i = l}^ra_i$。则可以把边 $(l - 1, r)$ 的权值赋为上面的式子。问题就转化为最小生成树问题，使 $0$ 至 $n$ 连通。

进一步思考，发现该图的最小生成树所需要选择的边是有特性的。根据 Kruskal 算法，最小生成树一定包含一个边权最小的边，则首先可以连 $(0, n)$。

然后发现点 $1$ 至 $n - 1$ 只会连向 $0$ 或 $n$ 中的一个。反证假设会连 $(x, y)$ 满足 $0 < x < y < n$。由于 $\gcd_{x + 1}^y a_i \geq \gcd_{x + 1}^n a_i$ 且 $\gcd_{x + 1}^y a_i \geq \gcd_{0}^{y}a_i$，所以在连 $(x, y)$ 可以连 $(0, y)$ 或 $(x, n)$。但在连了之后，会导致 $x$ 和 $y$ 已经连通，所以没必要连 $(x, y)$。

还可以知道，$f(x) = \gcd_{i = 1}^xa_i$ 单调不递增，$g(x) = \gcd_{i = x}^n$ 单调不递减。即一定可以找到一个 $x \in [0, n)$ 满足 $\forall y \in [0, x], f(x) \geq g(x)$ 且 $\forall y \in (x, n),f(x) \leq g(x)$。转化到题目上来，我们把数组断成两段，前面一段连向 $n$，后面一段连向 $1$。

即问题转化为找出 $x$，并求出 $f(x) + g(x + 1)$。首先，找出 $x$ 可以使用线段树维护区间 $
\gcd$ 并在线段树上二分。至于求出前缀 $\gcd$ 的前缀和，根据欧几里得算法复杂度的证明可推广为前缀 $\gcd$ 只有 $O(\log V)$ 种，其中 $V$ 为值域。

所以在线段树上递归时，分该节点的左儿子内的点的前缀 $\gcd$ 是否完全相等，如果是则只递归右儿子，否则需要递归两个儿子。即每次询问时递归到的叶节点代表的点的前缀 $\gcd$ 都不相同，只有 $\log V$ 个，即每次询问的复杂度为 $O(\log n \log V)$。计算后缀时同理。

时间复杂度为 $O(qn\log n \log V)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
int gcd(int a, int b) {
	return b == 0 ? a : gcd(b, a % b);
}
typedef long long ll;
const int N = 1e5 + 7;
int n, q, val[N << 2];
void build(int p, int l, int r) {
	if(l == r) { cin >> val[p]; return; }
	int mid = l + r >> 1;
    build(p << 1, l, mid), build(p << 1 | 1, mid + 1, r);
    val[p] = gcd(val[p << 1], val[p << 1 | 1]);
}
void update(int p, int l, int r, int pos, int x) {
    if(l == r) { val[p] = x; return; }
    int mid = l + r >> 1;
    if(pos <= mid) update(p << 1, l, mid, pos, x);
    else update(p << 1 | 1, mid + 1, r, pos, x);
    val[p] = gcd(val[p << 1], val[p << 1 | 1]);
}
int find(int p, int l, int r, int a, int b) {
    if(l == r) return l;
    int mid = l + r >> 1;
    int x = gcd(a, val[p << 1]), y = gcd(b, val[p << 1 | 1]);
    return x <= y ? find(p << 1, l, mid, a, y) : find(p << 1 | 1, mid + 1, r, x, b);
}
ll calc1(int p, int l, int r, int pos, int a) {
    if(l == r) return gcd(val[p], a);
    int mid = l + r >> 1;
    int x = gcd(val[p << 1 | 1], a), y = gcd(val[p << 1], x);
    return pos <= mid ? calc1(p << 1, l, mid, pos, x)
    : (x == y ? 1ll * (mid - l + 1) * x : calc1(p << 1, l, mid, pos, x)) + calc1(p << 1 | 1, mid + 1, r, pos, a);
}
ll calc2(int p, int l, int r, int pos, int a) {
    if(l == r) return gcd(val[p], a);
    int mid = l + r >> 1;
    int x = gcd(a, val[p << 1]), y = gcd(x, val[p << 1 | 1]);
    return pos > mid ? calc2(p << 1 | 1, mid + 1, r, pos, x)
    : (x == y ? 1ll * (r - mid) * x : calc2(p << 1 | 1, mid + 1, r, pos, x)) + calc2(p << 1, l, mid, pos, a);
}
void get() {
    int p = find(1, 1, n, 0, 0);
    cout << calc1(1, 1, n, p, 0) + calc2(1, 1, n, p, 0) - val[1] << '\n';
}
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> q;
	build(1, 1, n);
    get();
    while(q --) {
        int a, b; cin >> a >> b;
        update(1, 1, n, a, b);
        get();
    }
	return 0;
}
```
:::
