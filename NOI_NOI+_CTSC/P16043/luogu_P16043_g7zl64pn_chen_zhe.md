### 思路

设当前准备编码的位置为 $i$，下标从 $0$ 开始。如果选择回溯距离 $a$，那么来源位置为 $j=i-a$，其中 $j<i$。长度为 $b$ 的反向引用合法，当且仅当

$$
s[i\ldots i+b)=s[j\ldots j+b).
$$

即使两个区间发生重叠，这个条件也没有变化。例如字符串全为 `a` 时，位置 $1$ 可以引用位置 $0$，并一直复制到字符串末尾。因此，引用长度不需要被截断到回溯距离 $a$。

于是，定义 $L_i$ 为从位置 $i$ 开始能够通过一次反向引用编码的最大长度，有

$$
L_i=\max_{0\le j<i}\operatorname{LCP}(s[i\ldots],s[j\ldots]).
$$

只要求出所有 $L_i$，那么从位置 $i$ 出发，可以花费 $3$ 跳到任意位置 $i+1,i+2,\ldots,i+L_i$。

先考虑如何求 $L_i$。建立字符串的后缀数组、排名数组和相邻后缀的 LCP 数组，再用 ST 表支持任意两个后缀的 LCP 查询。两个排名分别为 $x<y$ 的后缀，其 LCP 等于 LCP 数组区间 $[x+1,y]$ 的最小值，因此一次查询可以在 $O(1)$ 时间内完成。

按照起始位置 $i=0,1,\ldots,n-1$ 的顺序处理后缀，并在有序集合中保存所有起始位置小于 $i$ 的后缀排名。对于当前后缀，只需查询它在这个集合中的字典序前驱和后继。

这是因为，对于当前后缀左侧的任意两个已加入后缀，设排名较近的是 $p$，较远的是 $q$。计算当前后缀与 $q$ 的 LCP 时，需要在更长的 LCP 数组区间上取最小值，因此结果不会超过当前后缀与 $p$ 的 LCP。右侧同理。所以，与任意更早后缀的最大 LCP，一定由集合中的前驱或后继取得。

求出所有 $L_i$ 后进行 DP。设 $dp_i$ 表示编码前 $i$ 个字符的最小花费，初始值为 $dp_0=0$。直接写入字符会产生转移 $dp_{i+1}\gets dp_i+1$。从位置 $i$ 使用反向引用，则对所有 $i<j\le i+L_i$ 都有转移 $dp_j\gets dp_i+3$。

不能逐个枚举这些终点，否则复杂度最坏会达到 $O(n^2)$。注意到位置 $i$ 的反向引用对整个区间 $[i+1,i+L_i]$ 提供相同的候选值 $dp_i+3$，因此可以将它记录为一个二元组：

$$
(dp_i+3,\ i+L_i),
$$

分别表示候选花费和最远能够覆盖的位置。

从左到右扫描位置 $p$，用小根堆维护所有已经开始且仍能覆盖 $p$ 的反向引用。删除最远位置小于 $p$ 的堆顶元素后，堆顶就是通过反向引用到达 $p$ 的最小花费。因此

$$
dp_p=\min\left(dp_{p-1}+1,\ \min_{\substack{i<p\\p\le i+L_i}}(dp_i+3)\right).
$$

这两类转移分别对应最后一个编码单位是普通字符和反向引用，覆盖了所有可能的编码方案；反过来，每个转移也都对应一种合法编码，所以最终的 $dp_n$ 就是答案。

题目特别说明输入使用 CRLF。若评测环境不会自动转换行尾，`getline` 读入后字符串末尾会残留一个 `\r`，代码中需要将它删除。

### 复杂度分析

后缀数组、ST 表和动态维护更早后缀的过程均为 $O(n\log n)$ 时间。DP 中每个反向引用至多入堆、出堆各一次，时间复杂度为 $O(n\log n)$。

因此总时间复杂度为 $O(n\log n)$。

ST 表占用 $O(n\log n)$ 空间，其余数组和数据结构占用 $O(n)$ 空间，所以总空间复杂度为 $O(n\log n)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> get_sa(const string &s) {
    int n = s.size(), m = 0;
    vector<int> sa(n), rk(n), nr(n), id(n), cnt(max(n, 256));

    for (unsigned char c : s) ++cnt[c];
    partial_sum(cnt.begin(), cnt.begin() + 256, cnt.begin());
    for (int i = n - 1; i >= 0; --i) {
        sa[--cnt[(unsigned char)s[i]]] = i;
    }
    for (int i = 0; i < n; ++i) {
        if (!i || s[sa[i]] != s[sa[i - 1]]) ++m;
        rk[sa[i]] = m - 1;
    }

    for (int w = 1; w < n && m < n; w <<= 1) {
        int p = 0;
        for (int i = n - w; i < n; ++i) id[p++] = i;
        for (int x : sa) {
            if (x >= w) id[p++] = x - w;
        }

        fill(cnt.begin(), cnt.begin() + m, 0);
        for (int x : id) ++cnt[rk[x]];
        partial_sum(cnt.begin(), cnt.begin() + m, cnt.begin());
        for (int i = n - 1; i >= 0; --i) {
            sa[--cnt[rk[id[i]]]] = id[i];
        }

        nr[sa[0]] = 0;
        int nm = 1;
        for (int i = 1; i < n; ++i) {
            int x = sa[i - 1], y = sa[i];
            int x2 = x + w < n ? rk[x + w] : -1;
            int y2 = y + w < n ? rk[y + w] : -1;
            if (rk[x] != rk[y] || x2 != y2) ++nm;
            nr[y] = nm - 1;
        }
        rk.swap(nr);
        m = nm;
    }
    return sa;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    string s;
    getline(cin, s);
    if (!s.empty() && s.back() == '\r') s.pop_back();
    int n = s.size();

    vector<int> sa = get_sa(s), rk(n), lcp(n);
    for (int i = 0; i < n; ++i) rk[sa[i]] = i;

    // lcp[r] 表示排名 r 与 r-1 的两个后缀的 LCP。
    for (int i = 0, h = 0; i < n; ++i) {
        int r = rk[i];
        if (!r) {
            h = 0;
            continue;
        }
        int j = sa[r - 1];
        while (i + h < n && j + h < n && s[i + h] == s[j + h]) ++h;
        lcp[r] = h;
        if (h) --h;
    }

    int siz = 1;
    while (siz < n) siz <<= 1;
    vector<int> seg(siz << 1, n);
    for (int i = 0; i < n; ++i) seg[siz + i] = lcp[i];
    for (int i = siz - 1; i; --i) {
        seg[i] = min(seg[i << 1], seg[i << 1 | 1]);
    }

    auto get_lcp = [&](int x, int y) {
        if (x == y) return n - sa[x];
        if (x > y) swap(x, y);

        int res = n;
        for (int l = siz + x + 1, r = siz + y + 1; l < r;
             l >>= 1, r >>= 1) {
            if (l & 1) res = min(res, seg[l++]);
            if (r & 1) res = min(res, seg[--r]);
        }
        return res;
    };

    vector<int> lpf(n);
    set<int> st;
    for (int i = 0; i < n; ++i) {
        int r = rk[i];
        auto it = st.lower_bound(r);
        if (it != st.end()) lpf[i] = get_lcp(r, *it);
        if (it != st.begin()) {
            lpf[i] = max(lpf[i], get_lcp(r, *prev(it)));
        }
        st.insert(r);
    }

    using PII = pair<int, int>;
    priority_queue<PII, vector<PII>, greater<PII>> pq;
    vector<int> dp(n + 1);

    for (int i = 0; i < n; ++i) {
        if (lpf[i]) pq.push({dp[i] + 3, i + lpf[i]});

        int p = i + 1;
        while (!pq.empty() && pq.top().second < p) pq.pop();

        dp[p] = dp[i] + 1;
        if (!pq.empty()) dp[p] = min(dp[p], pq.top().first);
    }

    cout << dp[n] << '\n';
    return 0;
}
```
