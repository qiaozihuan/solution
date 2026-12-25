很有趣的题目。

**本文在写作完成之后使用了 gemini 进行润色。**

显然先询问一次 $1$ 可以获知这个数字的首位，然后我们就容易被误导过去考虑一位一位算，然而这个一是为什么要给你询问 $28$ 次的机会，二是你很难通过乘法知道后面的数字，所以这么做是没有前途的。

那我们去猜测这个数字就只能使用**二分法**解决。但是这个值域太大了，怎么办？由于 $n$ 的末尾没有 $0$，我们考虑将 $n$ 乘上若干个 $10$，使其的取值区间在 $[k\times 10^7, (k+1)\times 10^7]$ 之间，那么这个差值只有 $10^7$，正好询问 $27$ 次能够覆盖。

接下来需要考虑如何进行二分。

回归到猜数，显然我们要知道当前的 $mid$ 和 $n$ 的大小关系，那我们需要考虑，如何乘上一个数 $x$，使得：

- $n \ge mid$ 时，返回 $1$。
- 否则返回除 $1$ 以外的数字。

我们可以令 $x = \lceil \frac{C}{mid} \rceil$（其中 $C$ 是 $1$ 的后面跟着很多个 $0$ 的大数，比如 $10^{16}$）。

- $n \ge mid$：可得 $n \times x \ge mid \times \lceil \frac{C}{mid} \rceil \ge C$。因为 $n < 2mid$ (对于同首位数字的区间极值)，所以 $n \times x < 2C$。它的首位**必然严格等于 $1$**。

- $n < mid$：即 $n \le mid - 1$。那么令 $\lceil \frac{C}{mid} \rceil = \frac{C}{mid} + \epsilon\ (0 \le \epsilon < 1)$。则有 $n \times x \le (mid - 1)(\frac{C}{mid} + \epsilon) = C - \frac{C}{mid} + mid\epsilon - \epsilon$。

  为了让这个值严格小于 $C$（从而使其首位变为 $9$ 或更小，不再是 $1$），我们需要保证 $mid\epsilon < \frac{C}{mid}$。因为 $\epsilon < 1$，所以只要 $mid^2 \le C$，上式就绝对成立！

最后我们把末尾所有的 $0$ 去掉。那么这个题就做完了。

::::success[AC code]
```cpp line-numbers
/*

time : 2026/8/17 21:17:58

contest :

Problem :

Solution :

Code by 720872

*/
#include<iostream>
#include<cstdio>
#include<cmath>
#include<cstring>
#include<algorithm>
#include<vector>
#include<map>
#include<set>
#include<queue>
#include<stack>
#include<climits>
#include<bitset>
#define ll long long
#define ull unsigned long long
#define il inline
//#define endl '\n'
#define y1 Y1
#define pii pair<int,int>
#define pli pair<ll, int>
#define pll pair<ll, ll>
#define _1 first
#define _2 second
#define mkp make_pair
#define pb push_back
#define debug cout << "debug" << endl;
#ifdef __unix__
#define gc getchar_unlocked
#else
#define gc _getchar_nolock
#endif
using namespace std;

inline ll read(){
	ll k = 0, f = 1, c = gc();
	for (; !isdigit(c); c = gc()) if (c == '-') f = -1;
	for (; isdigit(c); c = gc()) k = k * 10 + (c ^ 48);
	return k * f;
}
//inline void put(ll x){
//	if(x < 0) putchar('-'), x = -x;
//	if(x < 10) putchar(x + '0');
//	else put(x / 10), putchar(x % 10 + '0');
//}

int T, q;

int query(int x) {
    cout << "? " << x << endl;
    int res;
    cin >> res;
    if(res == -1) exit(0);
    return res;
}

void solve() {
    int k = query(1);
    int l = k * 1e7, r = (k + 1) * 1e7 - 1, ans = -1;
    while(l <= r){
        ll mid = (l + r) >> 1;
        ll x = ceil(1ll * 1e16 / mid);
        if (query(x) == 1)
            ans = mid, l = mid + 1;
        else r = mid - 1;
    }
    while(ans % 10 == 0)
        ans /= 10;
    cout << "! " << ans << endl;
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin >> T >> q;
    while(T--) solve();
    return 0;
}
/*
*/
```
::::
