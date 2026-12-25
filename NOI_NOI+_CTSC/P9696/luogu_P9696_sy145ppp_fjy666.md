提供一个极其好写的做法。

首先找出那些全部为为 $1$ 的位，这些位在答案的贡献必定是 $2\times 2^i$，统计这些位的贡献和。

然后把剩下的数的 $\max$ 加上上面的贡献和作为初始答案。

然后枚举两位 $x, y$，从前往后找到第一个 $x$ 位为 $0$ 的下标 $i$，从后往前找到第一个 $y$ 位为 $0$ 的下标 $j$，交换 $a_i, a_j$，计算答案。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define _rep(i_,a_,b_) for(int i_ = (a_); i_ <= (b_); ++i_)
template<typename T, typename U> void chkmax(T &a, const U &b) { if(b > a) a = b; } 
int in(void) { int x; scanf("%d", &x); return x; } 
const int kN = 500500;
int n;
unsigned a[kN], msk;
int solve(void) {
    static unsigned pre[kN], nxt[kN];
    pre[0] = ~0; _rep(i,1,n) pre[i] = pre[i - 1] & a[i];
    nxt[n + 1] = ~0; for(int i = n; i; --i) nxt[i] = nxt[i + 1] & a[i];
    int ans = 0;
    _rep(k,1,n - 1) chkmax(ans, pre[k] + nxt[k + 1]);
    return ans;
}
int main() { 
    int T = in(); while(T--) {
    n = in();
    _rep(i,1,n) a[i] = in();
    msk = 0;
    for(int k = 29; ~k; --k) {
        bool flg = 1; 
        _rep(i,1,n) flg &= a[i] >> k & 1;
        if(flg) msk |= 1 << k;
    }
    unsigned ans = solve();
    unsigned tmp = msk * 2; msk = (~0u) ^ msk;
    _rep(i,1,n) a[i] &= msk;
    chkmax(ans, *max_element(a + 1, a + 1 + n) + tmp);
    _rep(x,0,29) if(msk >> x & 1) _rep(y,0,29) if(msk >> y & 1) {
        int p1 = -1, p2 = -1;
        _rep(i,1,n) if(!(a[i] >> x & 1)) { p1 = i; break; }
        for(int i = n; i; --i) if(!(a[i] >> y & 1)) { p2 = i; break; }
        swap(a[p1], a[p2]); 
        chkmax(ans, solve() + tmp);
        swap(a[p1], a[p2]); 
    }printf("%u\n", ans); }
    return 0;
}
```

欢迎来叉！
