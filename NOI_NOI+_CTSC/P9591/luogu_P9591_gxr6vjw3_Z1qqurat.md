神仙题，感谢 xde 组题 & zdc 提供的简洁做法。

设 $k = \left\lfloor \log_2 n \right\rfloor, t = 2 ^ {k + 1} - 1$。首先考虑如果只是想要最小化选的数的个数那怎么选，肯定就是直接选 $2 ^ k, 2 ^ k - 1$。

当然还得先特判掉 $m = 1$ 的情况，这很简单，接下来默认 $m > 1$。

但是这可能不足 $m$ 个啊，怎么补充？我们试图最小化影响到的位数，发现 $2i \oplus (2i + 1) = 1$，所以我们选择 $(2i, 2i + 1), i \neq 2 ^ {k - 1}, 2 ^ {k - 1} - 1$。这样选择了若干组后，直到选出了 $m$ 个。可能 $m$ 是奇数，这样选不满，我们就再选一个 $1$，并不冲突。

但是这样可能最后，这 $m$ 个数的异或和的个位变成了 $0$，那么我们就把原来的 $2 ^ k - 1$ 改选为 $2^k - 2$。

这可以适用于大部分情况，而当 $n - m \le 2$ 是会错的，因为我们浪费了一些数。

考虑特判一下啊！设 $s$ 为 $1 \sim n$ 所有数的异或和。

* $n = m$，那么只有 $s = t$ 时才有解。
* $n = m + 1$，那么抛弃一个数 $i = s \oplus t$。
* $n = m + 2$，抛弃两个数，枚举其中抛弃的一个 $i$，那么另一个 $j = s \oplus t \oplus i$。

每种情况的复杂度都不超过 $\mathcal O(n)$，阿妹胫骨！

代码有点丑，话说当时是一个交互格式，我在判 `s ^ t ^ i = j` 时没有打括号，Dangerous Syscalls 了一波。

```cpp
/*
ああナイチンゲール　ああナイチンゲール　共に歌おう
Tica-linga-lira Tica-linga-lira　世界の目覚め
*/

#include <bits/stdc++.h>
#define ll long long
using namespace std;
vector <int> a;

vector <int> Shu_Itsuki(int n, int m) {
    int k = log2(n), s = 0, t = (1 << k + 1) - 1;
    vector <int> ans;
    for (int i = 1; i <= n; ++i) s ^= i;
    if(m == 1) {
        if(t >= 1 && t <= n) return {t};
        else return {-1};
    }
    else if(n == m) {
        if(s == t) {
            for (int i = 1; i <= n; ++i) ans.emplace_back(i);
            return ans;
        }
        else return {-1};
    }
    else if(n == m + 1) {
        for (int i = 1; i <= n; ++i) {
            if((s ^ i) != t) continue;
            for (int j = 1; j <= n; ++j) {
                if(j != i) ans.emplace_back(j);
            }
            return ans;
        }
        return {-1};
    }
    else if(n == m + 2) {
        for (int i = 1; i <= n; ++i) {
            int j = (s ^ i ^ t);
            if(j != i && j >= 1 && j <= n) {
                for (int k = 1; k <= n; ++k) {
                    if(k != i && k != j) ans.emplace_back(k);
                }
                return ans;
            }
        }
        return {-1};
    }
    int f = 1;
    ans = {(1 << k) - 2, 1 << k};
    if(m & 1) ans.emplace_back(1), f = 0;
    for (int i = 2; i <= n && ans.size() < m; i += 2) {
        if(i != ans[0] && i != ans[1]) ans.emplace_back(i), ans.emplace_back(i + 1), f ^= 1;
    }
    if(f) ans[0]++;
    return ans;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int T; cin >> T;
    while(T--) {
        int n, m; cin >> n >> m;
        a = Shu_Itsuki(n, m);
        for (int i : a) cout << i << " ";
        cout << "\n";
    }
    return 0;
}
```
