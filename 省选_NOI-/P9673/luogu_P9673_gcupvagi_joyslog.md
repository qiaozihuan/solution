这里提供一种不需要线段树上二分的启发式合并做法。

考虑一次 `PARTITION` 操作对数组的影响。设此时递归的区间为 $[l\dots r]$，这时候的 pivot 的值为 $x$，它的位置为 $m$。那么直观来看，这次操作会把数组左边 $\geq x$ 的大元素放到右边，把数组右边 $\leq x$ 的小元素放到左边。

那么一次操作后，$x$ 本身最后会去哪呢？玩一些样例会发现，它并不一定会跑到正确的位置。那我们就会去想，它会到数组的左边还是右边呢？容易想到，如果左指针已经跑到 $x$，但是右指针还找到了右边 $<x$ 的一个小元素，那 $x$ 就会被交换到右边；反之，如果左边还有剩余的 $>x$ 的大元素，那 $x$ 就会被交换到左边。

所以，我们可以试试去比较“$m$ 左边的 $>x$ 的大元素”的数量 $X$ 与“$m$ 右边的 $<x$ 的小元素”的数量 $Y$。

注意，当前区间 $[l\dots r]$ 中的元素恰好是 $l,\dots,r$。于是有这样的数量关系：

$$
\underbrace{(m-l-X)}_{[l,m-1]\text{ 中 }<x\text{ 的元素个数}}
+
\underbrace{Y}_{[m+1,r]\text{ 中 }<x\text{ 的元素个数}}
=
\underbrace{x-l}_{\text{当前区间中 }<x\text{ 的元素个数}}
$$

于是有：

$$
Y-X=x-m
$$

这里 $x$ 和 $m$ 都可以直接知道！那么可以直接分三种情况：

- $x<m$。这种情况下 $Y<X$，也就是左边剩下了大元素，$x$ 就会被交换到左边。

- $x>m$。这种情况下 $Y>X$，也就是右边剩下了小元素，$x$ 就会被交换到右边。

- $x=m$。这种情况下 $Y=X$，那么 $x$ 不动，它也正好到了正确的位置上。

假设返回的位置为 $p$，那么数组会分为两部分：$[l\dots p]$ 和 $[p+1\dots r]$。

上面的分析就派上用场了：

- 若 $x$ 在左边，$[l\dots p]$ 的最大元素就是 $x$，又由于当前区间的元素恰好是 $l,\dots,r$，那么就应该有 $p=x$。

- 若 $x$ 在右边，$[l\dots p]$ 的最大元素就是 $x-1$，又由于当前区间的元素恰好是 $l,\dots,r$，那么就应该有 $p=x-1$。

- 若 $x$ 不动，也有 $p=x$。

所以我们也可以直接得到这个分界线 $p$：

$$
p=
\begin{cases}
x & x\leq m\\
x-1 & x>m
\end{cases}
$$

提前知道了这个分界线 $p$ 在哪，每次 `PARTITION` 操作就可以改为只扫描长度较小的那一侧！

以 $p-l+1\leq r-p$，也就是左边的长度较小为例。用 $pos[v]$ 表示元素 $v$ 所在的位置下标。扫描区间 $[l\dots p]$ 的时候，我们维护两个集合 $I$ 和 $J$，分别记录左边和右边要交换的元素下标。每次扫描到 $i$ 时，若 $a[i]>p$，就把 $i$ 加入 $I$ 中；若 $pos[i]>p$，也就是说 $i$ 这个值在右区间内，那我们把 $pos[i]$ 加入 $J$。最后自然有 $\lvert I\rvert=\lvert J\rvert$。我们把 $J$ 按下标降序排序，就可以匹配到交换的顺序，再枚举 $I,J$ 中的元素并交换对应的数组元素，并更新 $pos$ 数组与答案计数即可。

右边的长度较小也类似。

时间复杂度是这样的递归式：

$$
T(n)=T(k)+T(n-k)+O(s\log s)
$$

这里 $s=\min(k,n-k)$ 是较小的区间长度。

可以证明 $T(n)=O(n\log^2n)$。上式与启发式合并的递归式类似。

若把排序换成基数排序，还可以将理论时间复杂度优化到 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAX_N = 5e5 + 10;
int T, n, ans;
int a[MAX_N], pos[MAX_N];

void cal(int l, int r, int p) {
    vector<int> I, J;
    int len1 = p - l + 1, len2 = r - p;
    if (len1 <= len2) {
        for (int i = l; i <= p; i++) {
            if (a[i] > p) {
                I.push_back(i);
            }
            if (pos[i] > p) {
                J.push_back(pos[i]);
            }
        }
        sort(J.begin(), J.end(), greater<int>());
    }
    else {
        for (int i = r; i >= p + 1; i--) {
            if (a[i] <= p) {
                J.push_back(i);
            }
            if (pos[i] <= p) {
                I.push_back(pos[i]);
            }
        }
        sort(I.begin(), I.end());
    }
    int count = I.size();
    ans += count;
    for (int i = 0; i < count; i++) {
        swap(a[I[i]], a[J[i]]);
        swap(pos[a[I[i]]], pos[a[J[i]]]);
    }
}

void solve(int l, int r) {
    if (l >= r) {
        return;
    }
    int mid = (l + r) / 2, p;
    int x = a[mid];
    if (x <= mid) {
        p = x;
    }
    else {
        p = x - 1;
    }
    cal(l, r, p);
    solve(l, p);
    solve(p + 1, r);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> T;
    while (T--) {
        cin >> n;
        for (int i = 1; i <= n; i++) {
            cin >> a[i];
            pos[a[i]] = i;
        }
        ans = 0;
        solve(1, n);
        cout << ans << '\n';
    }

    return 0;
}
```
