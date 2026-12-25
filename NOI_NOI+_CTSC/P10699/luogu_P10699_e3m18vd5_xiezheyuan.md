## 思路

这道题非常费脑子，我也不会做，看了题解才会的。

首先需要证明一个结论 $q^{(2^x)}\bmod 2^{x+2}=1$。

欲证明原命题，先证明对于 $x=1$ 的情况，也就是 $q^2\bmod 8=1$。因为 $q=p^k$，而 $p$ 为奇数，所以 $q$ 也是奇数，则 $q+1,q-1$ 均为偶数。且 $q+1,q-1$ 中至少有一个为 $4$ 的倍数。所以 $(q+1)(q-1)=q^2-1$ 是 $8$ 的倍数，也就是 $q^2\bmod8=1$ 证毕。

然后我们采用数学归纳法，若已经证明了 $x=n$ 成立，那么需要证明 $x=n+1$ 同样成立。

对式子变形：$q^{(2^{x+1})}-1=(q^{(2^x)})^2-1=(q^{(2^x)}-1)(q^{(2^x)}+1)$。

又因为 $q^{2^x}\bmod 2^{x+2}=1$，则 $2^{x+2}\mid (q^{(2^x)}-1)$，而 $q^{(2^x)}=p^{k2^x}$ 是奇数，所以 $q^{(2^x)}+1$ 是偶数，所以 $2^{x+3}\mid (q^{(2^x)}-1)(q^{(2^x)}+1)$，所以 $2^{x+3}\mid (q^{(2^{x+1})}-1)$。

因此 $q^{(2^{x+1})}\bmod 2^{x+3}=1$。故该结论得证。

于是我们可以构造 $a_i=2^i$，得到 $g(q^{(2^i)})$。如何求出 $g(q^{(2^i)})\bmod(m\cdot a_i)$？我们不妨令 $m=2^2\cdot 9=36$。就转化成了已知两个同余方程，如何合并为一个同余方程？

可以直接 CRT，我比较懒，所以贺了我 exCRT 的板子。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 55;

void exgcd(int a,int b,int &x,int &y){
    if(!b) x = 1, y = 0;
    else exgcd(b, a%b, y, x), y -= a/b * x;
}

struct Equation{
    int a,b;// x=b(mod a)
};

Equation excrt(Equation eq1, Equation eq2){
    int a = eq1.a, b = eq1.b, A = eq2.a, B = eq2.b;
    int g = __gcd(a,A), d = (B - b) / g, k1, k2;
    exgcd(a,A,k1,k2);
    k1 = (k1 * d);
    int x = k1 * a + b, y = (a * A) / g;
    x = (x % y + y) % y;
    return {y, x};
}

int ans[N];

void solve(){
    int n, k;
    cin >> n >> k;
    for(int i=1;i<=n;i++){
        cout << (1ll << i) << '\n';
        cout.flush();
        int v; cin >> v;
        auto ret = excrt({1ll << (i + 2), 1}, {9, v});
        ans[i] = ret.b;
    }
    cout << 36 << '\n';
    for(int i=1;i<=n;i++) cout << ans[i] << ' ';
    cout << '\n';
    cout.flush();
}

signed main(){
    int t; cin >> t;
    while(t--) solve();
    return 0;
}

// Written by xiezheyuan
```
