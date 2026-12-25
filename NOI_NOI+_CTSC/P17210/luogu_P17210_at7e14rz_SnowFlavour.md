决策单调性分治。
## 决策单调性
对于一类转移（这里以最小值为例，最大值需要反号）：

$$
f_i = \min_{j < i} w(j, i)
$$

设 $\operatorname{opt}(i)$ 表示 $f_i$ 的最优决策点，若满足 $\operatorname{opt}(i)$ 关于 $i$ 单调不降，则称这个转移满足决策单调性。

进一步地，如果满足 $\forall i<j<k<l$，如果 $w(j, k) < w(i, k)$，则有 $w(j, l) < w(i, l)$，则称转移满足完全单调性。

判定决策单调性的最常用的方法是**四边形不等式**。

> 四边形不等式：$\forall i \le j \le k \le l, w(i, k) + w(j, l) \le w(i, l) + w(j, k)$。

如果 $w$ 满足四边形不等式，则转移满足完全单调性。~~读者自证不难~~。

:::info[小提示]
当然，存在一些转移满足决策单调性，但是不满足四边形不等式的。比如说定义 $w(i, j) = f_{i} + [j = i + 1]$，其最优转移显然是每个向前一个点转移，因此满足决策单调性，并且 $f_i = 0$；但是如果取 $1,2,3,4$，会发现 $w(1,3)+w(2,4)=2$，但是 $w(1,4)+w(2,3)=1$，因此并不满足四边形不等式。
:::

对于这个题目，四边形不等式是成立的。证明如下：

:::info[证明]{open}

设 $cnt(l, r, x)$ 表示在区间 $[l, r]$ 之间 $x$ 元素的出现次数。则考察原问题中的一种元素 $x$，其对于 $w(l, r)$ 的贡献应当为 $\binom {cnt(l, r, x)}2$。因此，$w(l, r) = \sum\limits_{x=1}^n\binom {cnt(l, r, x)}2 + f(l - 1) + b(r)$。

对于 $\forall i \le j \le k \le l$，写出四边形不等式：

$$
 \begin{align*}
 &w(i, k) + w(j, l) - w(i, l) - w(j, k) \\
 =&\sum_{x=1}^n\binom {cnt(i, k, x)}2+\sum_{x=1}^n\binom {cnt(j, l, x)}2-\sum_{x=1}^n\binom {cnt(i, l, x)}2-\sum_{x=1}^n\binom {cnt(j, k, x)}2\\
 =&\sum_{x=1}^n\left[\binom {cnt(i, k, x)}2+\binom {cnt(j, l, x)}2-\binom {cnt(i, l, x)}2-\binom {cnt(j, k, x)}2\right]
 \end{align*}
 $$

分别令上式中四个 $cnt$ 为 $a,b,c,d$，拆开组合数进行化简：

 $$
 \begin{align*}
 &\sum_{x=1}^n\left[\binom a2+\binom b2-\binom c2-\binom d2\right]\\
 =&\sum_{x=1}^n\frac{a(a-1)+b(b-1)-c(c-1)-d(d-1)}2\\
 =&\sum_{x=1}^n\frac{a^2+b^2-a-b-c^2-d^2+c+d}2
 \end{align*}
 $$

 显然有 $a+b=c+d$，因此上式可以化为

 $$
 \begin{align*}
 &\sum_{x=1}^n\frac{a^2+b^2-c^2-d^2}2\\
 =&\sum_{x=1}^n\frac{(a+b)^2+(a-b)^2-(c+d)^2-(c-d)^2}4\\
 =&\sum_{x=1}^n\frac{(a+b+c+d)(a+b-c-d)+(a-b)^2-(c-d)^2}4\\
 =&\sum_{x=1}^n\frac{(a-b)^2-(c-d)^2}4
 \end{align*}
 $$

至此，问题转化为判断 $|a-b|$ 与 $|c-d|$ 的大小关系。找出 $a, b$ 中较大的一个区间，显然可以不断在其中添加元素将其调整为 $c$。因此，这个过程中，差的绝对值一定增大，故上式始终小于 $0$。
:::

## 离线
离线问题指 $w(i, j)$ 与 $f_i$ 无关的情况。

可以设计一个分治算法。设 `solve(l, r, L, R)` 表示在 $[1, l - 1]$ 中的最优答案和最优决策点已知的情况下，若 $l$ 位置的决策点在 $L$ 右侧，$r$ 位置的决策点在 $R$ 左侧，计算 $[l, r]$ 中的所有的 $f_i$ 和 $\operatorname{opt}(i)$。

首先算出 $mid$ 位置的最优决策点。显然只需要扫一遍 $[L, R]$ 内的点即可。设最优决策点为 $p$。

那么在分成左右两部分以后，左半部分已经符合条件，向左递归 `solve(l, mid, L, p)` 并且在计算完成后右半部分也符合条件，向右递归 `solve(mid + 1, r, p, R)`。由于每个决策点只会被扫描 $O(\log n)$ 次，时间复杂度为 $O(Tn \log n)$。其中 $T$ 表示单次计算 $w$ 的复杂度。

## 半在线
当 $w(i, j)$ 与 $f_i$ 有关的时候，上面的算法会产生问题：无法直接得到 $mid$ 位置的决策点。

下面两个算法各有优劣，但是共同的前提是必须满足完全决策单调性。

### 二分队列
考察每个点能够转移到的位置，一定构成了一个区间，而当新加入一个决策点 $i$ 的时候，它一定是转移到一个后缀（可能是空）。因此用一个队列维护所有的区间，从后往前依次考察每个区间，如果 $i$ 对于区间左端点而言比原先的决策点更优，就弹出这个区间。这样一直操作，在剩下的的最后一个区间中二分即可。

### 简化 LARSCH 算法
再看分治的做法。分治看上去好像无法解决，但是如果将条件放宽，设 `solve(l, r, L, R)` 表示在已知 $[1, l - 1]$ 的最优决策点和最优值的情况下，$l$ 位置的最优转移点是 $L$，$r$ 位置在 $[1, l - 1]$ 的最优转移点是 $R$，则可以通过如下的流程实现：

- 计算 $mid$ 在 $[1, l - 1]$ 中的最优决策点。这可以在 $[L, R]$ 中寻找。
- 此时，满足了向左侧递归的条件。向左侧递归求出左半部分的最优转移和最优值。
- 利用左半部分更新 $r$ 位置的最优决策。
- 此时满足了向右递归的条件，向右侧递归。

总的复杂度并不受到影响，仍然为 $O(Tn \log n)$。

## 不能快速单独计算贡献
如果 $w(i, j)$ 是一个无法快速计算，只能快速维护增量的东西，比如说区间逆序对之类的东西（或者这个题的东西），二分队列的做法就比较乏力。此时分治的做法相对来说更为优秀。

先考虑离线的情况。设在递归到 $[l, r]$ 区间的时候，游标处于 $[\operatorname{opt}(l), l]$ 位置，那么在计算的时候，显然移动的复杂度和扫的复杂度是一样的，那么当前层的复杂度是正确的。当递归的时候，对于左边相当于把游标再倒回去，复杂度显然也是对的，而右边的状态在当前层出现过，总的来说都是对的。

而半在线的情况要稍微复杂一些。考虑上面的过程，若仍然按照上面的方法计算，产生的问题是由于需要从 $[l, mid]$ 向 $r$ 位置计算贡献，这就导致游标的左端点要从 $\operatorname{opt}(l)$ 一路跑到 $l$。这并不能用刚才的方法分析，事实上这玩意显然是 $O(n^2)$ 的，复杂度退化了。

解决方案是用两个游标。发现上面的过程中，第一步和第三步的转移之间间隔很远，但是这两种转移本身的复杂度都是正确的，因此只需要对两种转移开两个莫队，当进入时保证一个处于 $[\operatorname{opt}(l), l]$，另一个处于 $[l, l]$，并且在离开的时候分别处于 $[\operatorname{opt}(r), r]$ 和 $[r, r]$ 即可。容易发现，利用和上面相似的分析方法，可以得出这两种游标的复杂度都是正确的。

于是这道题就解决了/hec

```cpp
#include <cstring>
#include <iostream>
using namespace std;
const int N = 5e5 + 10;
using ll    = long long;
int a[N], b[N];
ll f[N], opt[N];
struct Mo {
    ll cnt[N], nl, nr, nw;
    inline ll w(int l, int r) {
        while (nl < l) nw -= --cnt[a[nl++]];
        while (nl > l) nw += cnt[a[--nl]]++;
        while (nr < r) nw += cnt[a[++nr]]++;
        while (nr > r) nw -= --cnt[a[nr--]];
        return nw;
    }
    inline ll calc(int l, int r) { return f[l - 1] + w(l, r) + b[r]; }
    inline void upd(int j, int i) {
        if (calc(j, i) < f[i]) {
            f[i]   = calc(j, i);
            opt[i] = j;
        }
    }
} ma, mb;
inline void solve(int l, int r) {
    int mid = (l + r + 1) >> 1;
    for (int i = opt[l]; i <= opt[r]; i++) ma.upd(i, mid);
    if (mid != r) solve(l, mid);
    for (int i = l; i <= mid; i++) mb.upd(i, r);
    if (mid != l) solve(mid, r);
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    memset(f, 0x3f, sizeof(f));
    f[0]   = 0;
    ma.cnt[0] = mb.cnt[0] = 1;
    int n;
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= n; i++) cin >> b[i];
    f[1] = b[1];
    solve(1, n);
    for (int i = 1; i <= n; i++) cout << f[i] << " ";
}
```
