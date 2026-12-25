先考虑这个操作的本质，对于一个前缀 $[1,i]$，如果前缀 $[1,i]$ 中的最小值比 $x$ 小，该操作相当于把 $[1,i]$ 的最小值用 $x$ 替换，否则就相当于什么都没做。

现在考虑如何处理有 $q$ 次操作的情况，易得该操作等于把 $[1,i]$ 和所有的 $x$ 中的 $q$ 小值删去，把答案写成前缀减去前缀的形式，再用可持久化 01Trie 维护 $q$ 小值即可。


```cpp
#include <bits/stdc++.h>
using namespace std;
const int kMaxN = 1000005;
int son[21 * kMaxN][2], siz[21 * kMaxN], a[kMaxN], root[kMaxN], idx = 0;
long long tr[21 * kMaxN], sum[kMaxN];
int n, m;
void add(int x, int y, int z) {
    for (int i = 19; i >= 0; i--) {
        int p = ((z & (1 << i)) != 0);
        // cout <<i << " " << y << " "<< p << " "<< z << '\n';
        son[y][!p] = son[x][!p];
        son[y][p] = ++idx;
        x = son[x][p], y = son[y][p];
        tr[y] = tr[x] + z;
        siz[y] = siz[x] + 1;
    }
}
long long query(int x, int y, int z) {
    long long ans = 0;

    for (int i = 19; i >= 0; i--) {
        //cout<< i << ":" << x << "?"<< y << " "<< siz[son[x][0]] << " "<< siz[son[x][1]]<<" "<< siz[son[y][0]]<< " "<< siz[son[y][1]]<<" "<< ans <<" "<< z <<    '\n';
        if (siz[son[x][0]] + siz[son[y][0]] >= z) {
            x = son[x][0], y = son[y][0];
            //   cout << x << " "<< y << '\n';
        } else {
            z -= (siz[son[x][0]] + siz[son[y][0]]);
            ans += (tr[son[x][0]] + tr[son[y][0]]);
            x = son[x][1], y = son[y][1];
            //  cout << x << " "<< y << '\n';
        }
    }

    if (z) {
        ans += z * (max(tr[x], tr[y]) / max(siz[y], siz[x]));
    }

    // cout << ans << "!!!\n";
    return ans;
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    root[0] = ++idx;

    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        sum[i] = sum[i - 1] + a[i];
        root[i] = ++idx;
        add(root[i - 1], root[i], a[i]);
    }

    long long num = 0;

    for (int i = 1; i <= m; i++) {
        int x, l, r;
        cin >> x >> l >> r;
        root[n + i] = ++idx;
        add((i == 1 ? 1 : root[n + i - 1]), root[n + i], x);
        num += x;
        // cout << num << " "<< sum[l-1]<< " "<< sum[r]<<" "<< query(root[l-1],root[n+i],i) << " "<<  query(root[r],root[n+i],i)<< '\n';
        long long e = num + sum[l - 1] - query(root[l - 1], root[n + i], i), y = num + sum[r] - query(root[r],
                      root[n + i], i);
        cout << y - e << '\n';
    }

    return 0;
}
```
