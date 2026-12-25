神仙题。

首先我们如果把需要猜测的 $n$ 乘上 $10^k$，不会影响任意询问的结果。因此不妨先假设 $n$ 在 $[10^7, 10^8)$ 这个范围内，求出结果后再去掉后导 $0$。

不过这个范围还是太大了，因此我们先进行 $\text{query}(1)$ 确定 $n$ 的最高位 $d$，将范围缩小至 $[d \cdot 10^7, (d + 1) \cdot 10^7)$，此时两个端点相差不超过 $2$ 倍。

接下来考虑在这个范围内二分找到答案，我们需要想出判断 $mid$ 和 $n$ 的大小关系的方法。不妨令 $T = 10^k$，取 $x = \left\lceil \frac{T}{mid} \right\rceil$。此时如果有 $mid \leq n$，则 $n \cdot x = n \cdot \left\lceil \frac{T}{mid} \right\rceil \in [T, 2T)$，首位一定为 $1$；如果此时 $n < mid$，由于 $n$ 和 $mid$ 相差不会超过两倍，所以结果至少是 $\geq \frac{T}{5}$ 的（首尾至少是 $2$），此时只要保证 $n \cdot x < T$，返回的结果就一定不是 $1$，进而就可以判断 $n$ 与 $mid$ 的大小关系了。

现在的问题在于找到合适的 $T$，使得其满足条件。一方面，为了保证 $n < mid$ 时有 $n \cdot x < T$，即 $n \cdot \left\lceil \frac{T}{mid} \right\rceil < T$；另一方面，由于 $1 \leq x \leq 10^9$，有限制 $1 \leq \left\lceil \frac{T}{mid} \right\rceil \leq 10^9$。先考虑第二个，由于 $mid$ 的范围是 $[10^7, 10^8)$，解得 $T \leq 10^{16}$。对于第一个条件，其最严格的时候是 $n$ 取到 $mid - 1$，故只需要保证 $(mid - 1) \cdot \left\lceil \frac{T}{mid} \right\rceil < T$。为了去掉向上取整，再把条件写严格一点，得到 $(mid - 1) \cdot (\frac{T}{mid} + 1) < T$，拆开为 $T - \frac{T}{mid} + mid - 1 < T$，即 $ - \frac{T}{mid} + mid - 1 < 0$，解得 $T > mid(mid - 1)$。由于 $mid \in [10^7, 10^8)$，需要 $T \geq 10^{16}$。

综上所述，取 $T = 10^{16}$ 即可，询问次数 $25$。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int query(int x){
    cout << "?" << ' ' << x << '\n'; fflush(stdout);
    int res; cin >> res;
    return res;
}
inline void answer(int x){
    cout << "!" << ' ' << x << '\n'; fflush(stdout);
    return;
}
const long long T = 10000000000000000ll;
int t, q;
signed main(){
    cin >> t >> q;
    while(t--){
        int d = query(1);
        int l = d * 10000000, r = (d + 1) * 10000000 - 1, n = 0;
        while(l <= r){
            int mid = (l + r) >> 1, x = (T + mid - 1) / mid;
            if(query(x) == 1){
                n = mid;
                l = mid + 1;
            }else{
                r = mid - 1;
            }
        }
        while(n % 10 == 0) n /= 10;
        answer(n);
    }
    return 0;
}
```
