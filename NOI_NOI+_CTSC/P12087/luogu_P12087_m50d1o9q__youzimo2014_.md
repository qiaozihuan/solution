模拟赛 T3 放一个紫？口糊出后由于代码过于诡异没写出来，赛后成功调过。

# 题意简述

+ 定义求一个数 $x$ 的答案表示求非负整数 $y \le x$ 使得 $y$ 的十进制表示中**不含**子串 $13$。
+ 给定一个长度为 $n$ 的数字字符串，把它当成一个数字后求这个数的答案。
+ 给定若干个操作，有些是修改操作修改一个位置的值，有些是查询操作查询把一个区间看成十进制数字的答案。

# 前置知识

+ 数位 DP（记忆化搜索写法，递推写法可能稍有不同）；
+ 线段树。

# 思路

先思考如何暴力，数位 DP 即可。

修改查询和线段树非常像。自然而然地想到线段树维护数位 DP。

具体地，我们可以在线段树的结点上记录**这一位**的 DP 状态，即记录这一位上的 `dp[lst][limit]`，其中 $lst$ 表示上一位，这一位用于判断是否是 $1$。

然而这样并不够，因为要和后面的合并，所以我们还要记录**下一位的上一位**（即这一位）和**下一位的 `limit`**，我们的状态就变成了 `dp[lst1][limit1][lst2][limit2]`，由于这很像一个输入和一个输出，所以我们把 `lst1` 和 `limit1` 称为**输入状态**，剩下两个称为**输出状态**，状压精简成两个状态 `dp[in][out]`。

合并时，左区间的输出状态应为右区间的输入状态，左区见的输入和右区间的输出分别作为合并后区间的输入和输出。

由乘法原理，左区间方案数和右区间方案数相乘，所有对应的左区间和右区间的乘积求和。

但这样不足以通过此题，此时我们发现 `lst` 只需要记录是不是 $1$ 就可以了，更多细节见代码。

:::info[代码]

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

const int N = 1e5 + 5;
const ll MOD = 1e9 + 7;

int n, q;
int a[N];
struct Nod {
    ll data[4][4];
    void set(int d) { // 叶子节点，这一位（的上界）修改为 d
        for (int i = 0; i < 4; i++) {
            for (int j = 0; j < 4; j++) {
                data[i][j] = 0;
            }
        }
        for (int ilim = 0; ilim <= 1; ilim++) { // 上一位及之前的 limit
            for (int i1 = 0; i1 <= 1; i1++) { // 上一位是否是 1
                for (int olim = 0; olim <= (!ilim ? 0 : 1); olim++) { // 这一位及之前是否贴紧上界
                    for (int o1 = 0; o1 <= 1; o1++) { // 这一位是否是 1
                        int res = 0;
                        if (olim) { // 如果输出要求贴紧上界
                            if (!(i1 && d == 3) && !(o1 && d != 1) && !(!o1 && d == 1)) {
                                res = 1;
                            }
                        } else {
                            int up = (ilim ? d - 1 : 9); 
                            /*
                             如果之前全都贴紧了上界，这一位开始不贴紧上界就等价于要求不贴紧上界，故不能取 d，
                             但如果之前就有没贴紧上界，这一位贴不贴就无所谓了
                            */
                            res = up + 1;
                            if (i1 && up >= 3) res--; // 上一位是 1，这一位就不能是 3
                            if (o1) { // 这一位必须是 1
                                if (up >= 1) res = 1; // 如果能满足，那就只有 1 这一种
                                else res = 0; // 如果不能满足，那就不合法，没有方案
                            } else if (up >= 1) res--;
                        }
                        data[ilim << 1 | i1][olim << 1 | o1] = res;
                    }
                }
            }
        }
    }
} tr[N << 2];
bool flag;
Nod merge(const Nod &a, const Nod &b) {
    Nod c;
    for (int i = 0; i < 4; i++) {
        for (int j = 0; j < 4; j++) {
            c.data[i][j] = 0ll;
        }
    }
    for (int i = 0; i < 4; i++) {
        for (int k = 0; k < 4; k++) {
            for (int j = 0; j < 4; j++) {
                (c.data[i][j] += a.data[i][k] * b.data[k][j]) %= MOD;
            }
        }
    }
    return c;
}
void pushup(int id) {
    tr[id] = merge(tr[id << 1], tr[id << 1 | 1]);
}
void build(int id, int l, int r) {
    if (l == r) {
        tr[id].set(a[l]);
        return;
    }
    int mid = (l + r) >> 1;
    build(id << 1, l, mid);
    build(id << 1 | 1, mid + 1, r);
    if (id == 2) {
        flag = true;
    }
    pushup(id);
if (id == 2) {
        flag = false;
    }
}
Nod query(int id, int ql, int qr, int l, int r) {
    if (ql <= l && r <= qr) return tr[id];
    int mid = (l + r) >> 1;
    if (qr <= mid) return query(id << 1, ql, qr, l, mid);
    if (mid < ql) return query(id << 1 | 1, ql, qr, mid + 1, r);
    return merge(query(id << 1, ql, mid, l, mid), query(id << 1 | 1, mid + 1, qr, mid + 1, r));
}
void modify(int id, int x, int l, int r, int k) {
    if (l == r) {
        tr[id].set(k);
        return;
    }
    int mid = (l + r) >> 1;
    if (x <= mid) modify(id << 1, x, l, mid, k);
    else modify(id << 1 | 1, x, mid + 1, r, k);
    pushup(id);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
        char s;
        cin >> s;
        a[i] = s - '0';
    }
    build(1, 1, n);
    Nod res = query(1, 1, n, 1, n);
    cout << (res.data[2][0] + res.data[2][1] + res.data[2][2] + res.data[2][3]) % MOD << '\n';
    while (q--) {
        int op;
        cin >> op;
        if (op == 2) {
            int p, d;
            cin >> p >> d;
            modify(1, p, 1, n, d);
        } else {
            int l, r;
            cin >> l >> r;
            Nod res = query(1, l, r, 1, n);
            cout << (res.data[2][0] + res.data[2][1] + res.data[2][2] + res.data[2][3]) % MOD << '\n';
        }
    }
    return 0;
}
```
:::
