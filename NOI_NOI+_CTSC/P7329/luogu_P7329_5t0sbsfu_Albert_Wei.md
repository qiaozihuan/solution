考虑 $n$ 个序列同时二分。设目前每个序列二分的左右边界为 $[l_1, r_1), [l_2, r_2), \cdots, [l_n, r_n)$，取中点为 $mid_1, mid_2, \cdots, mid_n$，若 $\sum\limits_{i = 1} ^ n mid_i \ge k$，我们将查询到的重要度最高的 $mid_j$ 的 $r_j$ 变为 $mid_j$，否则同理将重要度最低的 $mid_j$ 对应的 $l_j$ 变为 $mid_j$。考虑分析复杂度，我们每个区间的 $l, r$ 总共只会移动 $m$ 次，而每次二分只需要多查询一个点（即有断点移动的序列新的 $mid$）的重要度，故至多查 $nm$ 次。
```cpp
/*******************************
| Author:  Albert_Wei
| Problem: P7329 「MCOI-07」Dream and More Discs
| Contest: Luogu
| URL:     https://www.luogu.com.cn/problem/P7329
| When:    2025-07-25 08:17:46
| 
| Memory:  250 MB
| Time:    2000 ms
*******************************/
#include <bits/stdc++.h>
#define int long long
#define F(i, l, r) for (int i = l; i <= r; i ++)
#define G(i, r, l) for (int i = r; i >= l; i --)
using namespace std;

const int N = 1e6 + 5;

int read() {
    char c = getchar(); int x = 0, p = 1;
    while ((c < '0' || c > '9') && c != '-') c = getchar();
    if (c == '-') p = -1, c = getchar();
    while (c >= '0' && c <= '9') x = (x << 1) + (x << 3) + (c ^ 48), c = getchar();
    return x * p;
}

int n, m, k, l[N], r[N], mid[N], val[N], T;

int query(int x, int y) {
    cout << "? " << x << ' ' << y << endl;
    return read();
}

signed main() {
    n = read(), m = read(), k = read(), T = read();
    F(i, 1, n) l[i] = 0, r[i] = (1 << m), mid[i] = (1 << m - 1);
    F(i, 1, n) val[i] = query(i, mid[i]);
    F(s, 1, n * m) {
        int smid = 0;
        F(i, 1, n) smid += mid[i]; 
        auto upd = [&](int id) {
        	mid[id] = (l[id] + r[id]) >> 1;
        	if (r[id] != l[id] + 1) val[id] = query(id, mid[id]);
        };
        if (smid > k) {
            int id = 1;
            F(i, 1, n) if (r[i] > l[i] + 1 && (r[id] == l[id] + 1 || val[i] > val[id])) id = i;
            r[id] = mid[id], upd(id);
        	if (s == n * m) cout << "! " << id << ' ' << mid[id] << '\n';
        } else {
            int id = 1;
            F(i, 1, n) if (r[i] > l[i] + 1 && (r[id] == l[id] + 1 || val[i] < val[id])) id = i;
            l[id] = mid[id], upd(id);
        	if (s == n * m) cout << "! " << id << ' ' << mid[id] << '\n';
        }
    }
    return 0;
}

/*
n = 3, m = 3, k = 10
1 3 5 7 9 11 13
2 4 6 8 10 12 14
15 16 17 18 19 20 21
*/ 

```
