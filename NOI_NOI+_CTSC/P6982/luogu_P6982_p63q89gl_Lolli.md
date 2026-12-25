先无视询问次数，考虑 $2n$ 的做法。

设一个全 $0$ 串，每次修改最左边的 $0$ 为 $1$，在这至多 $n$ 次询问中，我们一定能找到一个有 $\frac{n}{2}$ 位正确的串。

> 正确性证明：假设全 $0$ 时有小于 $\frac{n}{2}$ 位正确，那么最糟情况，也就是变成全 $1$ 时一定有多于 $\frac{n}{2}$ 位正确；反之亦然。我们每次只改变一位的正确性，也就是说每次正确的位数只会改变 $1$，这样在移动的过程中一定会有一个情况恰好 $\frac{n}{2}$ 位正确。

记你获得的恰好 $\frac{n}{2}$ 位相同的字符串为 $H$。在字符串 $H$ 上我们固定一个位置，每次询问将该位置和其他一个位置取反。若返回的答案为 $\frac{n}{2}$，那么说明固定位置和这个位置的正确性是相反的。我们这样询问固定位置和其他每一个位置，就能够得到包含所有位置的两个正确性相反的集合。然后，我们将这个得到的 $01$ 串和取反后的串询问，找到正确的输出即可。此时你得到了 $2n$ 次操作的确定性做法。

再考虑询问次数 $n+500$ 的特殊性，每次询问求得恰好 $\frac{n}{2}$ 位相同的字符串的概率 $\frac{n\choose{\frac{n}{2}}}{2^n}\geq0.025$。$499$ 次操作中一次恰好为 $\frac{n}{2}$ 位相同的概率可以视为 $1$，所以你可以视为随机询问 $499$ 次字符串中可以会问出一次恰好 $\frac{n}{2}$ 位相同的字符串。事实上，这样的期望询问次数是 $\sqrt{n}$ 次。



询问次数是 $499+n-1+2=n+500$，可以通过。

```cpp
#include<bits/stdc++.h>
// #define int long long
using namespace std;
const int N = 1005, inf = 1e9;
int n, a[N], b[N];
string s;
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
inline int rand(int l, int r) { return uniform_int_distribution<int>(l, r)(rnd); }
signed main() {
    cin >> n;
    auto query = [&](int *a) {
        for(int i = 0; i < n; i++) s[i] = a[i] + '0';
        cout << s << endl;
        int x;
        cin >> x;
        return x;
    };
    for(int i = 0; i < n; i++) s += a[i] + '0';
    int tmp = 0;
    do {
        for(int i = 0; i < n; i++) a[i] = (rand(1, inf) & 1);
        tmp = query(a);
    } while(tmp != n && tmp != n / 2);
    if(tmp == n)
        return 0;
    a[0] ^= 1, b[0] = a[0];
    for(int i = 1; i < n; i++) {
        a[i] ^= 1, tmp = query(a);
        if(tmp == n) return 0;
        b[i] = a[i] ^ (tmp == (n >> 1)), a[i] ^= 1;
    }
    for(int i = 0; i < n; i++) a[i] = b[i] ^ 1;
    if(query(a) != n) tmp = query(b);
}
```
