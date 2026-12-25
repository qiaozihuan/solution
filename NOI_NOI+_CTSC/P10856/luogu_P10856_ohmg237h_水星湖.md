这个做法复杂度是 $O(n\log^2 n+m\log n)$。

首先把颜色段个数转化成相邻不同的数量加 $1$。

注意到 $1$ 操作有结合律，所以可以看作没有修改，每次操作额外给出 $x$。求 $a_{l\oplus x},a_{(l+1)\oplus x},\dots,a_{r\oplus x}$ 的相邻不同的个数。

考虑 $j\oplus x=(i\oplus x)+1$ 的条件（也就是两个原序列的位置异或之后相邻的条件）。显然是，删去二进制下 $i\oplus x,j\oplus x$ 的最长公共前缀之后，$i\oplus x$ 是 $0$ 接上若干个 $1$， $j\oplus x$ 是 $1$ 接上同样个数的 $0$。

对于固定的 $x$，枚举 $i\oplus x,j\oplus x$ 最高的不同位的位置，这样就确定了更低位，然后也就确定了 $i,j$ 的这些低位。更高位 $i,j$ 是相同的。可以 $O(n\log n)$ 对于长度为 $n$ 的序列，算出下标异或 $x$ 之后相邻不同的个数。所以对于线段树每个区间算出来这个东西，复杂度是 $O(n\log^2 n)$ 的。

这样就可以做区间查询了。当前在区间 $[l,r]$，如果 $x$ 这一位是 $1$，那么要交换左右子树。其他都是正常查询。访问的区间被询问包含的时候就返回预处理的结果。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 1 << 18 | 2;
int ty, k, q, n, sx;
int a[N];
vector<int> val[N << 2];
void calc(vector<int> a, vector<int> &val, int k) {
    int n = a.size();
    val.resize(n);
    for(int i = 0; i < k; i++) {
        // 0 1 在第 i 位
        int A = (1 << i) - 1, B = (1 << i);
        for(int x1 = 0; x1 < 1 << i + 1; x1++) {
            int cnt = 0;
            for(int x2 = 0; x2 < 1 << (k - i - 1); x2++) {
                cnt += (a[(x1 ^ A) | (x2 << i + 1)] != a[(x1 ^ B) | (x2 << i + 1)]);
            }
            for(int x2 = 0; x2 < 1 << (k - i - 1); x2++) {
                int x = x1 | (x2 << i + 1);
                val[x] += cnt;
            }
        }
    }
}
void D(int p, int l, int r, int k) {
    if(l == r) {
        val[p].push_back(0);
        return;
    }
    vector<int> tmp(r - l + 1);
    for(int i = 0; i < r - l + 1; i++)
        tmp[i] = a[i + l];
    calc(tmp, val[p], k);
    int mid = l + r >> 1;
    D(p << 1, l, mid, k - 1);
    D(p << 1 | 1, mid + 1, r, k - 1);
}
int qry(int p, int l, int r, int L, int R, int k, int v) {
    if(L <= l && r <= R) {
        return val[p][v];
    }
    int mid = l + r >> 1;
    int res = 0, sw = 0;
    if(v >> (k - 1) & 1) sw = 1;
    if(L <= mid) {
        if(R > mid) {
            int x = qry((p << 1) ^ sw, l, mid, L, R, k - 1, v & ((1 << k - 1) - 1));
            int y = qry((p << 1 | 1) ^ sw, mid + 1, r, L, R, k - 1, v & ((1 << k - 1) - 1));
            res = x + y + (a[mid ^ sx] != a[(mid + 1) ^ sx]);
            return res;
        } else {
            return qry((p << 1) ^ sw, l, mid, L, R, k - 1, v & ((1 << k - 1) - 1));
        }
    }
    return qry((p << 1 | 1) ^ sw, mid + 1, r, L, R, k - 1, v & ((1 << k - 1) - 1));
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    int lst = 0;
    cin >> ty >> k >> q;
    n = 1 << k;
    for(int i = 0; i < n; i++) cin >> a[i];
    D(1, 0, n - 1, k);
    while(q--) {
        int op; cin >> op;
        if(op == 1) {
            int x; cin >> x;
            x ^= ty * lst;
            sx ^= x;
        } else {
            int l, r; cin >> l >> r;
            l ^= ty * lst;
            r ^= ty * lst;
            if(l > r) swap(l, r);
            lst = qry(1, 0, n - 1, l, r, k, sx) + 1;
            cout << lst << '\n';
        }
    }
}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
