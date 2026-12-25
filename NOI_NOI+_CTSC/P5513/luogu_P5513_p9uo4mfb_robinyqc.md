这是一个 C++ 压位高精题解。因为考场上交不了 python 嘤嘤嘤。

***

首先分析题目。可以根据线段树的标号方式对这颗二叉树标号。设当前节点为 $x$，那么：

+ 左儿子是 $2x$。
+ 右儿子是 $2x + 1$。
+ 父亲是 $\left\lfloor \frac x2 \right\rfloor$。
+ 左边兄弟（如果有）是 $x - 1$。
+ 右边兄弟（如果有）是 $x + 1$。

我们还是拿这张图说话：

![](https://cdn.luogu.com.cn/upload/pic/74384.png)

当两个点 $A, B$ 在同一层的时候，一个显然的距离是 $|A - B|$。

贪心地来看，最短路的策略一定是两者跳父亲跳到某层，然后横着走。

当两个点不在同一层的时候，让深度较深的那个跳父亲直到深度相等一定是最优的。可以将总距离分解成纵向（向父亲）距离和横向（向兄弟）距离。纵向距离是不变的，横向距离每往上跳一次都减半。所以跳到同一层是比不在同一层优的。

现在我们就只用关心，怎么求出 $A$ 和 $B$ 的具体位置。

直接无脑高精！反正加一，乘二，除以二这些操作都很好维护。

不过 $O(n^2)$ 的复杂度还是不太能接受。此时我们上压位！复杂度变为 $O(\frac {n^2}w)$。注意到做加法或乘法时，位数都最多加一。所以还会带一个二分之一的常数，那么 $w = 128$。可以接受。

现在我们得到了 $A$ 和 $B$ 的具体位置，最后的答案怎么求？

我们是要枚举深度 $x$，然后求 $A$ 的高 $x + 1$ 位与 $B$ 的高 $x + 1$ 位的差。再写一个高精度减法很不好。首先我们可以让两个数一直往上跳，在 $1$ 处汇合，这样距离是 $O(n)$ 的，答案大于这个值直接跳过即可，这样两个数的差只用 int 就能储存。同时考虑枚举深度 $x$ 的过程，设 $x$ 对应的差是 $d_x$，一定满足 $d_x = 2d_{x - 1} + A_x - B_x$。这样就可以线性推出答案了。

代码：

```cpp
#include <iostream>
#include <cstring>
#include <vector>
#include <cstdio>
#include <algorithm>
using namespace std;

#define ull unsigned long long

struct DynInt
{
    vector<ull> b;

    DynInt() { b.reserve(200000); b.push_back(1); }

    void self_add()
    {
        vector<ull>::iterator it = b.begin();
        ++*it;
        while (*it == 0) {
            ++it;
            if (it == b.end()) b.push_back(0ull);
            ++*it;
        }
    }

    void self_dec()
    {
        vector<ull>::iterator it = b.begin();
        while (*it == 0) {
            --*it;
            ++it;
        }
        --*it;
    }

    void self_left_shift()
    {
        ull h = 0;
        for (ull& i : b) {
            if (i >> 63) i = i << 1 | h, h = 1ull;
            else i = i << 1 | h, h = 0ull;
        }
        if (h) b.push_back(1ull);
    }

    void self_right_shift()
    {
        ull h = 0;
        vector<ull>::iterator it = prev(b.end());
        while (it != b.begin()) {
            if (*it & 1) *it = h | (*it >> 1), h = 1ull << 63;
            else *it = h | (*it >> 1), h = 0ull;
            --it;
        }
        *it = h | (*it >> 1);
    }

    void print(string& x)
    {
        for (ull& i : b) {
            for (int j = 0; j < 64; ++j) x.push_back(((i >> j) & 1));
        }
        while (!x.back()) x.pop_back();
    }
};

signed main()
{
    ios::sync_with_stdio(false);
    string s;
    cin >> s;
    DynInt A, B;
    for (char i : s) {
        if (i == '1') A.self_left_shift();
        else if (i == '2') A.self_left_shift(), A.self_add();
        else if (i == 'U') A.self_right_shift();
        else if (i == 'L') A.self_dec();
        else A.self_add();
    }
    cin >> s;
    for (char i : s) {
        if (i == '1') B.self_left_shift();
        else if (i == '2') B.self_left_shift(), B.self_add();
        else if (i == 'U') B.self_right_shift();
        else if (i == 'L') B.self_dec();
        else B.self_add();
    }
    string a, b;
    int up = 0, ans = 300005;
    A.print(a);
    B.print(b);
    if (a.size() < b.size()) swap(a, b);
    reverse(a.begin(), a.end());
    reverse(b.begin(), b.end());
    while (a.size() > b.size()) a.pop_back(), ++up;
    if (a < b) swap(a, b);
    int diff = 0;
    for (int i = 0; i < (int)a.size(); i++) {
        diff = diff * 2 + a[i] - b[i];
        if (abs(diff) > 1000000) break;
        ans = min(ans, abs(diff) + up + ((int)a.size() - i - 1) * 2);
    }
    cout << ans << '\n';
    return 0;
}
```
