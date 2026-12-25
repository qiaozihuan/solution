## 分析
考虑递推。设 $s_i$ 是 $i$ 次方和。

那么 $s_k=\sum\limits_{i=1}^n x_i^k=a_1s_{k-1}-\sum\limits_{i\neq j} x_ix_j^{k-1}$。

把后面的展开，$s_k=a_1s_{k-1}-a_2s_{k-2}+a_3s_{k-3}-\cdots+(-1)^ka_{k-1}s_1+(-1)^{k+1}ka_k$。

直接递推即可，时间复杂度 $O(nm)$。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e5 + 5, p = 1e7 + 29;
int n, m; ll a[N], s[N];
int main() {
    scanf("%d%d", &n, &m);
    for(int i = 1; i <= n; i++) scanf("%lld", &a[i]);
    s[0] = n, s[1] = a[1];
    for(int i = 2; i <= m; i++) {
        for(int j = 1; j < min(i, n + 1); j++) {
            if(j & 1) (s[i] += a[j] * s[i-j] % p) %= p;
            else (s[i] -= a[j] * s[i-j] % p) %= p;
        }
        if(i & 1) (s[i] += i * a[i] % p) %= p;
        else (s[i] -= i * a[i] % p) %= p;
    }
    printf("%lld\n", (s[m] + p) % p);
    return 0;
}
```
