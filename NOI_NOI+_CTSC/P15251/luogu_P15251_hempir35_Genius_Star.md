宝宝题。

### 思路：

一个数 $x$ 是否自由显然可以用 $\mu(x)^2$ 来刻画。

考虑用经典 trick 有 $\mu(x)^2 = \sum_{d^2 \mid x} \mu(d)$，那么显然询问相当于：

$$\begin{aligned} Ans &= \sum_{l \le i \le j \le r}  \mu(\gcd(a_i, a_j))^2 \\ &= \sum_{l \le i \le j \le r} \sum_{d^2 \mid a_i, d^2 \mid a_j^2} \mu(d) \\ &= \sum_{d = 1}^{\sqrt w} \mu(d) \sum_{l \le i \le j \le r} [d^2 \mid a_i, d^2 \mid a_j] \\ &= \sum_{d = 1}^{\sqrt w} \mu(d) \binom{1 + \sum_{l \le i \le r} [d^2 \mid a_i]}{2}\end{aligned}$$

直接暴力枚举 $d$ 即可，那么问题变为查询区间内有多少个数含有 $d^2$ 因子：

- 单点修改 $a_i$ 时，也一样枚举 $d$，如果 $d^2 \mid a_i$，那么在 $d$ 对应的树状数组中 $i$ 赋值为 $1$；否则是 $0$。

- 查询时，询问 $d$ 的树状数组中一个区间的和即可。

时间复杂度为 $O(n \sqrt w \log n)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned int uint;
typedef unsigned long long ull;
typedef long long ll;
const int N = 3e5 + 10, M = 101;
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
int n, m, x, y, l, r, cnt;
int a[N], pri[N], mu[N];
bool vis[N];
char op;
class BIT{
public:
    int a[N];
    inline void upd(int x, int v){
        if(!v)
          return ;
        for(int i = x; i <= n; i += lowbit(i))
          a[i] += v;
    }
    inline int ask(int x){
        int sum = 0;
        for(int i = x; i; i -= lowbit(i))
          sum += a[i];
        return sum;
    }
    inline int ask(int l, int r){
        return ask(r) - ask(l - 1);
    }
}T[M];
inline void init(){
    mu[1] = 1;
    for(int i = 2; i < M; ++i){
        if(!vis[i]){
            pri[++cnt] = i;
            mu[i] = -1;
        }
        for(int j = 1; i * pri[j] < M && j <= cnt; ++j){
            vis[i * pri[j]] = 1;
            if(i % pri[j] == 0)
              break;
            mu[i * pri[j]] = -mu[i];
        }
    }
}
int main(){
    init();
    n = read(), m = read();
    for(int i = 1; i <= n; ++i){
        a[i] = read();
        for(int d = 1; d < M; ++d)
          T[d].upd(i, (a[i] % (d * d) == 0));
    }
    while(m--){
        while(1){
            op = getchar();
            if(op == 'U' || op == 'Q')
              break;
        }
        if(op == 'U'){
            x = read(), y = read();
            for(int d = 1; d < M; ++d)
              T[d].upd(x, (y % (d * d) == 0) - (a[x] % (d * d) == 0));
            a[x] = y;
        }
        else{
            l = read(), r = read();
            ll ans = 0;
            for(int d = 1; d < M; ++d){
                ll cnt = T[d].ask(l, r);
                ans += (cnt * (cnt + 1) >> 1) * mu[d];
            }
            // cerr << l << ' ' << r << ' ' << ans << '\n';
            write(ans);
            putchar('\n');
        }
    }
    return 0;
}
```
