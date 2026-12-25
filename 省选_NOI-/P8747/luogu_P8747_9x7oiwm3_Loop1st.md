提供一个线性做法。

首先存在一个分界线 $pos$，满足 $a_1 
\cdots a_{pos}$ 是降序的，$a_{pos + 1} \cdots a_n$ 是升序的。接下来分讨一下。

1. $p = 0, q \le pos$ 或 $p = 1, q > pos$，那么这次操作没有意义。
2. $p = 0, q > pos$，计算出 $pos$ 的新位置，为 $q$。
3. $p = 1, q \le pos$，同 2。

我们发现可以去暴力地维护若干降序的连续段，即得到若干段 $[L_i, R_i]$，表示的意思是当前序列有一段排列是 $R_i, R_i - 1, \cdots, L_i$，而 $[L_{i - 1}, R_{i - 1}]$ 在 $[L_i, R_i]$ 的前面。$L_{i - 1} - 1, \cdots, R_i$ 是升序排列的。

每次分界点的偏移都会使一些连续段合并，而合并连续段最多 $\mathcal{O}(n)$ 次，所以时间复杂度是 $\mathcal{O}(n + m)$ 的。

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
// typedef __int128 i128;
typedef pair<int, int> pii;
const int N = 4e6 + 10, mod = 998244353;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    cout << arg << ' ';
    dbg(args...);
}
namespace Loop1st {
int n, m, tot, now;
struct Section {
    int l, r;
} a[N];
void main() {
    cin >> n >> m;
    while (m--) {
        int p, q;
        cin >> p >> q;
        int del = q - now - p;
        if (p == 1 && del < 0) {
            now += del;
            while (tot && a[tot].r + del < a[tot].l) del += a[tot].r - a[tot].l + 1, tot--;
            a[tot].l -= del;
        }
        if (p == 0 && del > 0) {
            now += del;
            a[tot + 1].r = 0;
            while (tot && a[tot].l - a[tot + 1].r - 1 <= del) del -= a[tot].l - a[tot + 1].r - 1, tot--;
            a[++tot].l = 1; a[tot].r += del;
        }
    }
    for (int i = 1; i <= tot; i++) for (int j = a[i].r; j >= a[i].l; j--) cout << j << ' ';
    a[tot + 1].r = 0; a[0].l = n + 1;
    for (int i = tot; i >= 0; i--) for (int j = a[i + 1].r + 1; j <= a[i].l - 1; j++) cout << j << ' ';
    cout << '\n';
}

}
int main() {
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    Loop1st::main();
    return 0;
}
~~~
