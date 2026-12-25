### 思路：

首先简单式子：

$$\begin{aligned} f(l, r) &=  \sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} [\gcd(b_1,b_2,b_3,\dots,b_{r-l+1})=1] \\ &= \sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} \sum_{d \mid \gcd(b_1,b_2,b_3,\dots,b_{r-l+1})} \mu(d) \\ &= \sum_{d = 1}^{mx}  \mu(d) \prod_{i = l}^{r} \lfloor \frac{a_i}{d} \rfloor \end{aligned}$$

于是：

$$\begin{aligned} \sum^{n}_{l=1} \sum^{n}_{r=l} f(l,r) &= \sum_{d = 1}^{mx}  \mu(d) \sum^{n}_{l=1} \sum^{n}_{r=l} \prod_{i = l}^{r} \lfloor \frac{a_i}{d} \rfloor\end{aligned}$$

直接做是 $O(N^2)$ 的。

但是你发现 $\lfloor \frac{a_i}{x} \rfloor$ 只会变化 $\sqrt V$ 次，于是你相当于 $N \sqrt{V}$ 次单点修改，全局所有区间乘积之和；使用线段树维护维护区间后缀前缀积的和即可，剪枝卡常就是如果同一次修改的太多就重构一次（阈值是 $5 \cdot 10^3$）。

时间复杂度为 $O(N \sqrt{V} \log V)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int mod = 998244353, N = 70005, K = 5000;
inline ll read() {
    ll x = 0, f = 1;
    char c = getchar();
    while (c < '0' || c > '9') {
        if (c == '-') f = -1;
        c = getchar();
    }
    while (c >= '0' && c <= '9') {
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}

inline void write(ll x) {
    if (x < 0) {
        putchar('-');
        x = -x;
    }
    if (x > 9) write(x / 10);
    putchar(x % 10 + '0');
}

inline int mul(int x, int y) {
    return 1ll * x * y % mod;
}

inline int add(int x, int y) {
    return (x + y >= mod) ? (x + y - mod) : (x + y);
}

inline int dec(int x, int y){
	return (x - y < 0) ? (x - y + mod) : (x - y);
}

int n, mx, pc;
int a[N], v[N], mu[N], s[N], np[N], prime[N], idx[N];

struct Node{
    int p, a, b, sum;
} X[N << 2];


void pushup(int k) {
    X[k].p = mul(X[ls(k)].p, X[rs(k)].p);
    X[k].a = add(X[ls(k)].a, mul(X[ls(k)].p, X[rs(k)].a));
    X[k].b = add(X[rs(k)].b, mul(X[ls(k)].b, X[rs(k)].p));
    X[k].sum = add(add(X[ls(k)].sum, X[rs(k)].sum), mul(X[ls(k)].b, X[rs(k)].a));
}

void build(int k, int l, int r) {
    if (l == r) {
        int x = v[l] % mod;
        X[k] = {x, x, x, x};
        return;
    }
    int m = (l + r) >> 1;
    build(ls(k), l, m);
    build(rs(k), m + 1, r);
    pushup(k);
}

void update(int k, int l, int r, int i, int x) {
    if (l == r) {
        x %= mod;
        X[k] = {x, x, x, x};
        return;
    }
    int m = (l + r) >> 1;
    if (i <= m)
	  update(ls(k), l, m, i, x);
    else
	  update(rs(k), m + 1, r, i, x);
    pushup(k);
}

void init(int m) {
    mu[1] = 1;
    for (int i = 2; i <= m; ++i) {
        if (!np[i])
		  prime[++pc] = i, mu[i] = -1;
        for (int j = 1; j <= pc && 1ll * i * prime[j] <= m; ++j) {
            int v = i * prime[j];
            np[v] = 1;
            if (i % prime[j] == 0) {
                mu[v] = 0;
                break;
            }
			else
			  mu[v] = -mu[i];
        }
    }
    for (int i = 1; i <= m; ++i)
	  s[i] = add(s[i - 1], (mu[i] % mod + mod) % mod);
}

int main() {
    n = read();
    for (int i = 1; i <= n; ++i) {
        a[i] = read();
        mx = max(mx, a[i]);
    }
    init(mx);
    for (int i = 1; i <= n; ++i)
	  v[i] = a[i];
    build(1, 1, n);
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> Q;
    for (int i = 1; i <= n; ++i)
      Q.push({1, i});
    ll ans = 0;
    int pre = 0;
    while (Q.size()) {
        int tim = Q.top().fi;
		int h = dec(s[tim], s[pre]);
        ans = (ans + 1ll * h * X[1].sum) % mod;
        int cnt = 0;
        while(!Q.empty() && Q.top().fi == tim){
        	idx[++cnt] = Q.top().se;
        	Q.pop();
		}
        int ch = 0;
        for (int u = 1; u <= cnt; ++u) {
            int i = idx[u], nv = a[i] / (tim + 1);
            if (v[i] != nv)
              ++ch;
        }
        if(ch > K){
	        for (int u = 1; u <= cnt; ++u) {
	            int i = idx[u], nv = a[i] / (tim + 1);
	            if (v[i] != nv)
	              v[i] = nv;
	            if(nv) 
				  Q.push({a[i] / nv, i});
	        }
        	build(1, 1, n);
		}
		else{
	        for (int u = 1; u <= cnt; ++u) {
	            int i = idx[u], nv = a[i] / (tim + 1);
	//            cerr << i << '\n';
	            if (v[i] != nv) {
	                v[i] = nv;
	                update(1, 1, n, i, nv);
	//                ++ch;
	            }
	            if(nv) 
				  Q.push({a[i] / nv, i});
	        }
		}
        pre = tim;
    }
    if (pre < mx) {
        int h = dec(s[mx], s[pre]);
        ans = (ans + 1ll * h * X[1].sum) % mod;
    }
    write((ans % mod + mod) % mod);
    putchar('\n');
    return 0;
}
```
