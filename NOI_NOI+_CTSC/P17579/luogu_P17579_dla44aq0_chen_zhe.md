直接枚举区间太多，但可以按区间跨越哪个分治中点来分类。对当前长度为 $n$ 的数组，使用从零开始的局部下标，令 $c=\lfloor n/2\rfloor$。左右两边内部的答案递归统计，本层只处理 $l<c\le l+2m-1$ 的区间 $[l,l+2m)$。下面说明如何对每个半长 $m$ 用常数时间数出全部合法起点。

先看一个通用的匹配条件：固定相距 $m$ 的两个位置 $i,i+m$，从它们开始向右连续有 $R$ 对元素互为相反数，从它们之前开始向左连续有 $L$ 对满足同样条件。若第一半段包含位置 $i$，那么它整体满足条件，当且仅当起点 $l$ 落在 $[i-L,i+R-m]$ 内。左界保证没有越过向左匹配的范围，右界保证长度为 $m$ 的第一半段能在向右匹配结束前放完。

跨界区间分成两类。若它自身的中点 $l+m\le c$，取 $i=c-m$，第二个对齐位置就是 $c$。此时 $l$ 还应满足 $c-2m+1\le l\le c-m$。若 $l+m>c$，则取 $i=c-1$，对应条件变成 $c-m+1\le l\le c-1$。每一类都将这个范围、数组边界 $[0,n-2m]$ 和匹配范围 $[i-L,i+R-m]$ 求交，交集长度就是答案贡献。两类由自身中点的位置区分，恰好覆盖跨界区间且不会重复。

为了批量得到这些匹配长度，使用 Z 算法。记 `match(P,S)` 返回模式数组 $P$ 与文本数组 $S$ 的每个后缀的最长公共前缀，它可以通过对 $P+[0]+S$ 求 Z 数组实现；因为输入元素均非零，零可以安全充当分隔符。取反负责把“互为相反数”变成普通相等，反转则负责把向左匹配改成向右匹配。

具体地，令 `left=a[0..c)`、`right=a[c..n)`。第一类的 $R$ 是 `match(-right,a)` 在 $c-m$ 处的值，$L$ 是 `match(-reverse(left),reverse(left))` 在 $m$ 处的值；当 $m=c$ 时没有左侧可匹配元素，取 $L=0$。第二类令 `tail=a[c-1..n)`、`before=a[0..c-1)`，其 $R$ 来自 `match(tail,-tail)` 在 $m$ 处的值，$L$ 来自 `match(reverse(before),-reverse(a))` 在 $n-c+1-m$ 处的值。这个最后的下标对应原数组中的位置 $c-2+m$，也就是第二个对齐位置的前一项。

四次 Z 算法处理的数组总长度为 $O(n)$，枚举半长也只需 $O(n)$。本层统计跨界区间、递归统计两侧区间，一个区间会在首次跨越分治边界时被计数一次，从而保证总答案没有遗漏和重复。代码直接对求交后的左右端点计数，空交集贡献零。

### 复杂度分析

每层分治总工作量为 $O(N)$，共 $O(\log N)$ 层，时间复杂度为 $O(N\log N)$。同一条递归路径上保留的数组长度按比例递减，空间复杂度为 $O(N)$。答案用 `long long` 保存。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

// 返回模式串与文本每个后缀的最长公共前缀。
vector<int> match(vector<int> p, const vector<int> &s) {
    int off = p.size() + 1;
    p.push_back(0);
    p.insert(p.end(), s.begin(), s.end());
    vector<int> z(p.size());
    for (int i = 1, l = 0, r = 0; i < (int)p.size(); ++i) {
        if (i < r) z[i] = min(r - i, z[i - l]);
        while (i + z[i] < (int)p.size() && p[z[i]] == p[i + z[i]]) ++z[i];
        if (i + z[i] > r) l = i, r = i + z[i];
    }
    return vector<int>(z.begin() + off, z.end());
}
vector<int> neg(vector<int> a) {
    for (int &x : a) x = -x;
    return a;
}
vector<int> rev(vector<int> a) {
    reverse(a.begin(), a.end());
    return a;
}

ll solve(const vector<int> &a) {
    int n = a.size(), mid = n / 2;
    if (n < 2) return 0;
    vector<int> left(a.begin(), a.begin() + mid), right(a.begin() + mid, a.end());
    ll ans = solve(left) + solve(right);
    auto r1 = match(neg(right), a);
    auto l1 = match(neg(rev(left)), rev(left));
    vector<int> tail(a.begin() + mid - 1, a.end());
    vector<int> before(a.begin(), a.begin() + mid - 1);
    auto r2 = match(tail, neg(tail));
    auto l2 = match(rev(before), neg(rev(a)));
    for (int m = 1; 2 * m <= n; ++m) {
        // 中点在第二半段：对齐位置为 mid-m 与 mid。
        if (mid >= m) {
            int i = mid - m;
            int L = m < mid ? l1[m] : 0;
            int R = r1[i];
            int lo = max({0, mid - 2 * m + 1, i - L});
            int hi = min({i, n - 2 * m, i + R - m});
            ans += max(0, hi - lo + 1);
        }
        // 中点在第一半段：对齐位置为 mid-1 与 mid-1+m。
        if (mid - 1 + m < n) {
            int i = mid - 1;
            int L = l2[n - mid + 1 - m];
            int R = r2[m];
            int lo = max({0, mid - m + 1, i - L});
            int hi = min({i, n - 2 * m, i + R - m});
            ans += max(0, hi - lo + 1);
        }
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    cin >> n;
    vector<int> a(n);
    for (int &x : a) cin >> x;
    cout << solve(a) << '\n';
}
```
