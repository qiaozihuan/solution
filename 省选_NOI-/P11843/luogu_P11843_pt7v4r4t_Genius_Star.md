### 思路：

容易发现，我们肯定是取前面一段前缀的 $1$ 和一整段后缀，我们要找到最小的这个后缀长度使得前面 $1$ 的数量加上这个后缀长度是 $\ge k$ 的，容易发现具有单调性，二分即可。

我们需要支持查找区间异或 $1$，查询区间 $1$ 的数量，查询区间的 $01$ 的哈希值，且是先异或后再询问。

于是可以离散化，然后区间查询的时候二分左右端点，再算上左右端点到离散化端点的贡献即可。

时间复杂度为 $O(N \log^2 N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x, y) (x + y >= mod) ? (x + y - mod) : (x + y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define pii pair<ll, pair<ll, ll>>
#define iip pair<pair<ll, ll>, ll>
#define ppii pair<pair<ll, ll>, pair<ll, ll>>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define full(l, r, x) for(auto it = l; it != r; ++it) (*it) = x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i, l, r) for(register int i = l; i <= r; ++i)
#define _For(i, l, r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10, B = 35000, Mod = 1e9 + 7;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
bool End;
struct Period {
    int l, r;
};

Period P[N];
int n, m, q, len, pre[N], prehash[N], spw[B], bpw[B];
set<int> S;
void ins(int x) {
    if (!S.count(x)) {
        S.insert(x);
    } else {
        S.erase(S.find(x));
    }
    return;
}

void pwInit() {
    spw[0] = bpw[0] = 1;
    for (int i = 1; i < B; i ++) {
        spw[i] = (spw[i - 1] << 1);
        spw[i] = spw[i] - ((spw[i] >= Mod) ? Mod : 0);
    }
    int base = spw[B - 1] << 1;
    base = base - ((base >= Mod) ? Mod : 0);
    for (int i = 1; i < B; i ++) {
        bpw[i] = 1ll * bpw[i - 1] * base % Mod;
    }
    return;
}

int pow2(int t) {
    return 1ll * bpw[t / B] * spw[t % B] % Mod;
}

void init() {
    pwInit();
    n = read(), m = read(), q = read();
    for (int i = 0; i < m; i ++) {
        int l = read() - 1, r = read();
        ins(l), ins(r);
    }
    while (!S.empty()) {
        P[len].l = *S.begin();
        S.erase(S.begin());
        P[len].r = *S.begin();
        S.erase(S.begin());
        len ++;
    }
    int last = 0;
    for (int i = 0; i < len; i ++) {
        pre[i + 1] = pre[i] + P[i].r - P[i].l;
        prehash[i + 1] = (1ll * prehash[i] * pow2(P[i].r - last) + pow2(P[i].r - P[i].l) - 1) % Mod;
        last = P[i].r;
    }
    return;
}

int getCnt(int x) {
    int l = 0, r = len, mid;
    while (l < r) {
        mid = (l + r) >> 1;
        if (x >= P[mid].r) {
            l = mid + 1;
        } else {
            r = mid;
        }
    }
    if (l == len || x <= P[l].l) {
        return pre[l];
    }
    return pre[l] + x - P[l].l;
}

int getHash(int x) {
    int l = 0, r = len, mid;
    while (l < r) {
        mid = (l + r) >> 1;
        if (x >= P[mid].r) {
            l = mid + 1;
        } else {
            r = mid;
        }
    }
    if (l == len || x <= P[l].l) {
        return 1ll * prehash[l] * pow2(x - (l ? P[l - 1].r : 0)) % Mod;
    }
    return (1ll * prehash[l] * pow2(x - (l ? P[l - 1].r : 0)) + pow2(x - P[l].l) - 1) % Mod;
}

void calculate() {
    while (q --) {
        int l = read() - 1, r = read(), k = read(), precnt = getCnt(l);
        int ll = 0, rr = k, mid;
        while (ll < rr) {
            mid = (ll + rr) >> 1;
            if (getCnt(r - mid) - precnt + mid >= k) {
                rr = mid;
            } else {
                ll = mid + 1;
            }
        }
        int pre = 1ll * (pow2(k - ll) - 1) * pow2(ll) % Mod;
        int suf = (getHash(r) - 1ll * getHash(r - ll) * pow2(ll) % Mod + Mod) % Mod;
        printf("%d\n", (pre + suf) % Mod);
    }
    return;
}

void solve() {
    init();
    calculate();
    return;
}

int main() {
    solve();
    return 0;
}

```
