实际上就是要求 $\sum\limits_{x,y}cover(x,y)$。

一个显然的性质，就是对于长度相同的区间的所有子树的形态都是相同的。故设 $f(u)$ 表示以为根代表的区间长为 $u=r-l+1$ 的所有子区间的 $cover$ 之和。但是这个东西十分在左右子树合并时十分难处理，于是考虑设 $pre/suf(x)$ 表示以长度为 $x$ 的根的区间，以区间开头/末尾为前/后缀的 $cover$ 之和，设 $l,r$ 分别表示左右子树代表区间的长度。那么 $f(u)=suf(l)\times r+pre(r)\times l+f(l)+f(r)-1$。分别表示左到右的的左边贡献和以及右边贡献和，以及左右独立的贡献，减一是去掉同时选左右儿子的。对于 $pre(u)$，显然有递推关系 $pre(u)=pre(l)+pre(r)+r-1$，即先继承左子树的，再算右子树的贡献，$-1$ 实际上是最终是直接选根，而非选两个子节点。而 $suf(u)=suf(r)+suf(l)+l-1$。

这实际上形成的是分治的结构，即 $T(n)=2T(n/2)+\mathcal O(1)$，故 $T(n)=\mathcal O(\log n)$，加上 `map` 的复杂度就是 $\mathcal O(\log^2n)$。

注意溢出，特别恶心。

```cpp
#include <map>
#include <iostream>

#define ll long long
#define ls (x >> 1ll)
#define rs (x - ls)

using namespace std;

const ll P = 1e9 + 7;

map <ll, ll> pre, suf, f;

ll fpre (ll x) {
    if (pre.count (x)) return pre[x];
    pre[x] = ((fpre (ls) + fpre (rs) + rs % P) % P - 1 + P) % P;
    return pre[x];
}

ll fsuf (ll x) {    
    if (suf.count (x)) return suf[x];
    suf[x] = ( (fsuf (ls) + fsuf (rs) + (ls % P) ) % P - 1 + P) % P;
    return suf[x];
}

ll ff (ll x) {
    if (f.count (x)) return f[x];
    f[x] = ((fsuf (ls) * (rs % P) % P + fpre (rs) * (ls % P) % P + ff (ls) + ff (rs)) % P + P - 1) % P; 
    return f[x];
}

int main (void) {

    int t; scanf ("%d", &t); f[1] = 1; pre[1] = 1; suf[1] = 1;
    while (t --) {
        ll l; scanf ("%lld", &l);
        printf ("%lld\n", ff (l));
    }

    return 0;
}
```
