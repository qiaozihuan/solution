# 题目描述
定义一个括号的匹配发生变更当且仅当它所匹配的括号变更。

你有一个括号序列 $S$。初始 $S$ 为空，**下标从 $1$ 开始**。

你要进行 $n$ 次操作，**操作之间不独立**。

每次操作给你两个数 $l,r(0\le l\le r\le |S|)$，表示**同时**往 $S$ 的 $l\sim l+1$ 之间插入左括号、往 $S$ 的 $r\sim r+1$ 之间插入右括号（$l$ 或 $r$ 为 $0$ 表示在开头插入，为 $|S|$ 表示在末尾插入，**$l=r$ 时左括号插在右括号前面**）。

可以证明，每次操作完后这个括号序列都是合法的。每次操作完后你需要求这次操作导致匹配发生变更的括号数（不包括新增加的两个括号）。
# Solution
不妨先做出最后的括号序列，给每一个括号一个位置，即为 $l_i,r_i$（P.S. 后面会默认叫 $l, r$）（具体如何实现会在后文说）

考虑每次操作完导致匹配发生变更的括号数

## Lemma1
设左括号，有括号的位置在 $[l, r]$，每次求**原来**有多少匹配括号 $i,j$ 满足 $i\in [l,r],j\not \in [l, r]$ 或者 $i\not \in[l,r],j\in [l,r]$ 

## Prove1
为更好的理解这个过程，可以回忆**括号匹配**的代码

```cpp
// 仅做示意
  stack<int> sk;
  for (int i = 0; i < s.size(); ++i) {
    char c = s[i];
    if (c == '(') sk.push(c);
    else // Pair: (sk.top(), i)
  }
}
```
所以，有一种感觉是：我们并不关心你具体的括号方案，而只是 sk

于是我们对加入一个 `(` 和一个 `)`，我们会发现

- 对于原本括号 $(i,j)$ 满足 $i<l<r<j$，在 `for` 循环到 $r$ 的时候都不会拿出左括号 $i$，所以加入这一对括号对 $(i,j)$ 不起到作用
- 对于原本括号 $(i,j)$ 满足 $l<i<j<r$，由于 `stack` 后进先出，所以优先匹配新的括号，所以加入这对括号对 $(i,j)$ 不起到作用
- 对于原本括号 $(i,j)$ 满足 $i<l<j<r$，那么在 $j$ 括号插入时，那么本应该弹出的 $i$ 就会因为 $l$ 的加入所以弹出另一个括号，会发生改变
- 对于原本括号 $(i,j)$ 满足 $l<i<r<j$，那么在 $j$ 之前会有一个人因为 $r$ 的加入所以多弹出了一个括号，所以会发生改变

证明完毕...

## Lemma2(without prove)

定义 $val(l,r)$ 表示 $[l,r]$ 中右括号数量 - 左括号数量

$i<l<j<r$ 的情况相当于 $$-min_{k\in [l,r]}~val(l,k)$$

就是需要在前面补多少个左括号才可以使 $sk.size()$ 恒非负，这些括号就是在 $l,r$ 中所涉及的左括号，证明就不写了

那么我们可以通过整理得到答案 $2 * (S(r[i], r[i]) + S(l[i], l[i]) - 2 * S(l[i], r[i]))$ 

其中$S(x,y)$ 表示 $min\{val(1,l[i]),val(1,l[i]+1),...,val(1,r[i])\}$ 可以用线段树实施维护 $val(1,i)$ 的值并动态维护 $min$

最后问题是如何操作得到最终序列

考虑倒序枚举“填空”，每次在 $i$ 位置插入即为找到第 $i$ 个没有数字的位置，因为有数字代表后来加入

可以使用树状数组+二分完成，也可以单 log 完成

难度有一些，代码难度有一点，需要一点细节

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 4e5 + 7;
int n, l[N], r[N], idl[N], idr[N];
struct BIT {
    int t[N], _N;
    void add(int x, int k) {
        for (int i = x; i <= _N; i += i & -i)
            t[i] += k;
    }
    void init() {
        _N = n + n;
        for (int i = 1; i <= _N; ++i)
            add(i, 1);
    }
    int sum(int x) {
        int res = 0;
        for (int i = x; i; i &= i - 1)
            res += t[i];
        return res;
    }
    int kth(int k) {
        int idx = 0, b = 1;
        while (b * 2 <= _N) b <<= 1;
        while (b) {
            int nid = idx + b;
            if (nid <= _N && t[nid] < k) {
                k -= t[nid];
                idx = nid;
            }
            b >>= 1;
        }
        add(idx + 1, -1);
        return idx + 1;
    }
} B;
struct Segment_Tree {
    int tr[N << 2], tag[N << 2];
    void push_up(int p) {
        tr[p] = min(tr[p << 1], tr[p << 1 | 1]);
    }
    void down(int p, int k) {
        tr[p] += k;
        tag[p] += k;
    }
    void push_down(int p) {
        if (tag[p]) {
            down(p << 1, tag[p]);
            down(p << 1 | 1, tag[p]);
            tag[p] = 0;
        }
    }
    void update(int p, int l, int r, int rl, int rr, int k) {
        if (rl <= l && r <= rr) {
            down(p, k);
            return ;
        }
        if (rl > r || rr < l) return ;
        int mid = l + r >> 1;
        push_down(p);
        update(p << 1, l, mid, rl, rr, k);
        update(p << 1 | 1, mid + 1, r, rl, rr, k);
        push_up(p);
    }
    int query(int p, int l, int r, int rl, int rr) {
        if (rl <= l && r <= rr) return tr[p];
        if (rl > r || rr < l) return 1e9;
        int mid = l + r >> 1;
        push_down(p);
        return min(query(p << 1, l, mid, rl, rr), query(p << 1 | 1, mid + 1, r, rl, rr));
    }
} S;
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    B.init();
    for (int i = 1; i <= n; ++i)
        cin >> l[i] >> r[i], l[i]++, r[i]++;
    for (int i = n; i; --i)
        idl[i] = B.kth(l[i]), idr[i] = B.kth(r[i]);
    for (int i = 1; i <= n; ++i) {
        cout << 2 * (S.query(1, 1, n + n, idr[i], idr[i]) + S.query(1, 1, n + n, idl[i], idl[i]) - 2 * S.query(1, 1, n + n, idl[i], idr[i])) << endl;
        S.update(1, 1, n + n, idl[i], idr[i] - 1, 1);
}
```
