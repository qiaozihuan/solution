树套树板子。

（注：此题中的逆序对定义与 P1908 相同。我们记一个逆序对为 $(i,j)$，其中 $i < j$，$h_i > h_j$。）

我们考虑交换对逆序对数量有什么影响。我们可以把交换拆成四步：
- 删除 $a$ 位置上的数 $h_a$；
- 在 $a$ 位置上增加 $h_b$；
- 删除 $b$ 位置上的数 $h_b$；
- 在 $b$ 位置上增加 $h_a$。

我们考虑其中每一步对答案有什么影响。

考虑逆序对 $(a,x)$（$x$ 为修改前的数组中的一个下标）。如果 $h_a > h_x$，那么修改后就会增加/减少这一对逆序对。

考虑逆序对 $(x,a)$（$x$ 为修改前的数组中的一个下标）。如果 $h_a < h_x$，那么修改后就会增加/减少这一对逆序对。

因此每一次修改操作我们需要查询修改的位置 $a$ 前有多少个大于 $h_a$ 的数和修改的位置后有多少个小于 $h_a$ 的数。删除操作就减少，增加操作就加上。

用树套树实现这两个操作，常数较大，不吸氧过不了。代码有注释。
```cpp
#include <cstdio>
#include <algorithm>
const int N = 2e5 + 5;
struct {int ls, rs, val;} tree[N << 8]; //主席树
int high[N << 1], old[N << 1]; //用来离散化
int unisiz; //去重后数组的大小（可以认为是离散化后的最大值）
int root[N << 1], cnt, treel[N << 1], llen, treer[N << 1], rlen; //模板内容
int n; //如题面所说
template <int val> void upd(int &now, int bef, int pl, int pr, int x) { //模板
    if (!now) now = ++cnt;
    tree[now] = {tree[bef].ls, tree[bef].rs, tree[bef].val + val};
    if (pl != pr) {
        int mid = (pl + pr) >> 1;
        if (x <= mid) upd<val>(tree[now].ls, tree[now].ls, pl, mid, x);
        else upd<val>(tree[now].rs, tree[now].rs, mid + 1, pr, x);
    }
}
int lowbit(int x) {return x & -x;}
template <int val> void add(int x, int k) { //模板
    while (x <= n) upd<val>(root[x], root[x], 1, unisiz, k), x += lowbit(x);
}
void per(int l, int r) { //查询前的准备
    llen = rlen = 0;
    while (l) treel[++llen] = root[l], l ^= lowbit(l);
    while (r) treer[++rlen] = root[r], r ^= lowbit(r);
}
int qsmaot(int pl, int pr, int x) { //模板
    if (pl == pr) return 0;
    int mid = (pl + pr) >> 1;
    if (x <= mid) {
        for (int i = 1; i <= llen; ++i) treel[i] = tree[treel[i]].ls;
        for (int i = 1; i <= rlen; ++i) treer[i] = tree[treer[i]].ls;
        return qsmaot(pl, mid, x);
    } else {
        int sum = 0;
        for (int i = 1; i <= llen; ++i) sum -= tree[tree[treel[i]].ls].val, treel[i] = tree[treel[i]].rs;
        for (int i = 1; i <= rlen; ++i) sum += tree[tree[treer[i]].ls].val, treer[i] = tree[treer[i]].rs;
        return sum + qsmaot(mid + 1, pr, x);
    }
}
int quesma(int l, int r, int x) {
    if (!l || l > r) return 0;
    per(l - 1, r);
    return qsmaot(1, unisiz, x);
}
int quebig(int l, int r, int x) {
    if (!l || l > r || x == unisiz) return 0; //x == unisiz 是一个特判，因为不可能有数比这个数列中的最大值还大
    per(l - 1, r);
    int vals = 0; //获取区间内数字的数量（因为可能出现删除一个位置上的数导致区间内数字数量与长度不符的情况）
    for (int i = 1; i <= llen; ++i) vals -= tree[treel[i]].val;
    for (int i = 1; i <= rlen; ++i) vals += tree[treer[i]].val;
    //查询这里面比x+1小的数（也就是[1,x]内的数），再用数字数量减去，就得到了大于x的数的数量
    return vals - qsmaot(1, unisiz, x + 1);
}
long long ans; //考虑数组单调递减的情况，总共有1+2+...+n=n(n+1)/2≈1e10个逆序对，要用long long
template <int p> void updans(int pos, int va) {
    add<p>(pos, va); //先执行更改操作（容易发现先更改还是先查询对答案并无影响）
    ans += p * quebig(1, pos - 1, va); //开始查询（p表示这一次是增加还是减少，用p乘就可以实现加减的功能），下面同理
    ans += p * quesma(pos + 1, n, va);
}
int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; ++i) scanf("%d", high + i), old[i] = high[i];
    std::sort(high + 1, high + 1 + n), unisiz = std::unique(high + 1, high + 1 + n) - high - 1,
        add<1>(n, std::lower_bound(high + 1, high + 1 + unisiz, old[n]) - high);
    for (int i = n - 1; i; --i) { //倒序插入，跟P1908类似
        int tmp = std::lower_bound(high + 1, high + 1 + unisiz, old[i]) - high;
        ans += quesma(1, n, tmp), add<1>(i, tmp);
    }
    printf("%lld", ans);
    int m;
    for (scanf("%d", &m); m--;) {
        int a, b;
        scanf("%d%d", &a, &b);
        if (old[a] == old[b]) {printf("\n%lld", ans); continue;} //两个数相同不会给答案带来任何影响
        if (a > b) std::swap(a, b); //保证小的数在前面
        int als = std::lower_bound(high + 1, high + 1 + unisiz, old[a]) - high,
            bls = std::lower_bound(high + 1, high + 1 + unisiz, old[b]) - high;
        updans<-1>(a, als), updans<1>(b, als), updans<-1>(b, bls), updans<1>(a, bls), std::swap(old[a], old[b]);
        printf("\n%lld", ans);
    }
}
```
于是这个题就解决了，如果有疑问和建议欢迎在下面说出。
