这小恐龙怕不是来搞笑的吧，难点在于看懂题。

### 思路：

本质上，是要支持：

- 对 $v$ 的前缀加。

- 查询一个前缀中 $a_i \ge d$ 的所有对应 $v_i$ 的和。

看上去不太好做，考虑根号重构。

于是一次询问相当于是整个序列拼上前面 $O(\sqrt n)$ 个操作，先考虑序列固定时的答案，考虑扫描线扫前缀，每次把 $a_i$ 单点插入，然后询问 $< d$ 的位置的和，要插入 $O(n \sqrt n)$ 次，询问 $O(n)$ 次，所以使用 $O(1) - O(\sqrt n)$ 分块即可。

然后考虑前面 $O(\sqrt n)$ 个操作的影响，遍历前面每个操作，设当且是前缀 $L$ 加 $v$，影响是 $f(\min(L, QL), d) v$，其中 $f(L, d)$ 表示询问 $\le L$ 位置 $\ge d$ 的数量。

对于 $f(L, d)$，因为 $a$ 是固定的，可以最后离线下来对 $a$ 扫描线，因为要算 $O(n \sqrt n)$ 次 $f$，所以使用 $O(\sqrt n) - O(1)$ 分块平衡即可。

这样时空都是 $O(n \sqrt n)$ 的，可以适当调整块长防止爆空间。

这题由于保证了 $nmz \le 10^{16}$，直接取 $B = \sqrt{\frac{nm}{z}}$ 即可做到 $O(\sqrt{nmz})$。

### 完整代码:

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) x & (-x)
using namespace std;
typedef long long ll;
const int N = 2e6 + 10;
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
int n, m, z, cnt, num, pre, B;
int a[N], op[N], x[N], y[N], hx[N], hy[N], OP[N], X[N], Y[N];
ll v[N], d[N], ans[N];
vector<int> V[N];
vector<pair<int, int>> Q[N];
namespace Block{
    const int B = 1e3, M = 1e3 + 10;
    int n, k;
    int L[M], R[M], A[N];
    ll a1[N], s1[M];
    int a2[N], s2[M];
    inline void init(){
        n = 1e6;
        k = (n + B - 1) / B;
        for(int i = 1; i <= k; ++i){
            L[i] = R[i - 1] + 1;
            R[i] = i * B;
        }
        R[k] = min(R[k], n);
        for(int i = 1; i <= n; ++i)
          A[i] = (i - 1) / B + 1;
    }
    inline void tidy(int i){
        a1[i] = s1[A[i]] = 0;
    } 
    inline void add1(int i, ll v){
        a1[i] += v;
        s1[A[i]] += v;
    }
    inline ll ask1(int r){
        if(!r)
          return 0;
        ll sum = 0;
        int x = A[r];
        for(int i = L[x]; i <= r; ++i)
          sum += a1[i];
        for(int i = 1; i < x; ++i)
          sum += s1[i];
        return sum;
    }
    inline void add2(int i, int v){
        int x = A[i];
        for(int j = i; j <= R[x]; ++j)
          a2[j] += v;
        for(int j = x; j <= k; ++j)
          s2[j] += v;
    }
    inline int ask2(int r){
        if(!r)
          return 0;
        return s2[A[r] - 1] + a2[r];
    }
};
inline void solve(){
    int len = 0;
    for(int i = 1; i <= cnt; ++i){
        if(op[i] == 1){
            ++len;
            hx[len] = x[i], hy[len] = y[i];
            d[x[i]] += y[i];
        }
        else{
            V[x[i]].push_back(pre + i);
            for(int j = 1; j <= len; ++j){
                Q[min(x[i], hx[j])].push_back({hy[j], pre + i});
                // cerr << "ask: " << min(x[i], hx[j]) << ' ' << hy[j] << ' ' << pre + i << ' ' << Y[pre + i] << '\n';
            }
        }
    }
    ll all = 0;
    for(int i = 1; i <= n; ++i){
        Block::add1(a[i], v[i]);
        all += v[i];
        for(auto t : V[i])
          ans[t] += all - Block::ask1(Y[t] - 1);
    }
    for(int i = 1; i <= n; ++i)
      Block::tidy(a[i]);
    for(int i = n; i >= 1; --i){
        d[i] += d[i + 1];
        v[i] += d[i];
    }
    pre += cnt;
    for(int i = 1; i <= n; ++i){
        d[i] = 0;
        V[i].clear();
    }
    cnt = num = 0;
}
int main(){
    n = read(), m = read(), z = read();
    B = max(1ll, (ll)sqrt(1ll * n * m / z));
    for(int i = 1; i <= n; ++i)
      a[i] = read();
    Block::init();
    for(int i = 1; i <= m + z; ++i){
        ++cnt;
        op[cnt] = read(), x[cnt] = read(), y[cnt] = read();
        OP[i] = op[cnt], X[i] = x[cnt], Y[i] = y[cnt];
        num += op[cnt] == 1;
        if(num == B)
          solve();    
    }
    if(cnt)
      solve();
    for(int i = 1; i <= n; ++i){
        Block::add2(a[i], 1);
        for(auto t : Q[i]){
            // cerr << i << ' ' << Block::ask2(Y[t.se] - 1) << ' ' << Y[t.se] - 1 << '\n';
            ans[t.se] += 1ll * t.fi * (i - Block::ask2(Y[t.se] - 1));
        }
    }
    for(int i = 1; i <= m + z; ++i){
        if(OP[i] == 2){
            write(ans[i]);
            putchar('\n');
        }
    }
	return 0;
}
```
