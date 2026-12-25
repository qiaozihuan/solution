令 $V=2^{64}$，可以发现如果 $n>\log_2 V+1$ 则公比 $q\in\{-1,1\}$。

:::info[证明]
若 $q\not\in \{-1,1\}$ 且 $q\in\mathbb Z$，得 $|q^{n-1}|>|q^{\log_2 V}|\ge |2^{\log_2 V}|$，且 $a_1\ne 0$，由等比数列通项公式 $a_n=a_1\cdot q^{n-1}$ 得 $|a_n|>V$，矛盾。

若 $q\not\in \mathbb Z$，显然 $q\in\mathbb Q$，令 $q=\dfrac x y ,x,y\in \mathbb Z,|y|\ne 1,\gcd (x,y)=1$，则 $a_n=a_1\cdot \dfrac{x^{n-1}}{y^{n-1}}\in\mathbb Z$，则 $y^{n-1}\mid a_1$，则 $|a_1|\ge |y^{n-1}|>|y^{\log_2 V}|\ge |2^{\log_2 V}|=|V|$，矛盾。
:::

$n\le \log_2 V+1$ 时可以直接枚举两个数 $a_x,a_y(x<y)$，由 $a_x=a_1\cdot q^{x-1},a_y=a_1\cdot q^{y-1}$ 得 $q^{y-x}=\dfrac{a_y}{a_x}$，根据 $q$ 计算 $a$ 是否合法即可。难点在于精度处理，可以先令 $q^{y-x}=\dfrac s t\left(\gcd(s,t)=1\right)$，判断 $\sqrt[y-x]{s}$ 和 $\sqrt[y-x]{t}$ 是否为整数，再判断 $a_i$ 是否在范围内和 $a_i$ 是否为整数。如果这样做没有合法的 $a$ 则显然是任意找一个 $i$ 然后全部覆盖为 $a_i$。

然后 $n>\log_2 V+1$ 则 $q\in \{-1,1\}$。$q=1$ 时找众数即可，$q=-1$ 时可以把偶数位取反然后和 $q=1$ 一样，二者取 $\min$ 即可。

复杂度 $O(T\log^2 V+\sum n)$。

:::info[Code]
```cpp
int n;
ll a[N], b[N];

map <ll, int> mp;
#define Lf long double
constexpr Lf eps = 1.0E-12L;
#define i128 __int128
const i128 INF = (i128)(1) << (i128)(63);

i128 Gcd (i128 x, i128 y) {
    if (y == 0) return x;
    return Gcd (y, x % y);
}

struct Frac {
    i128 x, y;
    int flg;
    Frac (i128 _t = 0) {
        x = (_t > 0) ? (_t) : (-_t); y = 1;
        flg = (_t >= 0) ? (1) : (-1);
    }
    Frac operator *(const Frac& p) const {
        Frac res; 
        res.x = x * p.x, res.y = y * p.y, res.flg = flg * p.flg;
        auto g = Gcd (res.x, res.y);
        res.x /= g, res.y /= g;
        return res;
    }
    Frac operator /(const Frac& p) const {
        Frac res; 
        res.x = x * p.y, res.y = y * p.x, res.flg = flg * p.flg;
        auto g = Gcd (res.x, res.y);
        res.x /= g, res.y /= g;
        return res;
    }
} ;
using namespace FastIO;
void Main () {
    cin >> n;
    
    F (i, 1, n) cin >> a[i];
    
    if (n >= 80) {
        auto getMx = [&] (ll* s) {
            mp.clear ();
            F (i, 1, n) ++ mp[s[i]];
            int mx = 0;
            for (auto [id, val] : mp) mx = max (mx, val);
            return 1LL * mx;
        } ;
        ll mn = n - getMx (a);
        F (i, 1, n) b[i] = a[i];
        F (i, 1, n)
            if (i & 1) b[i] *= -1;
        mn = min (mn, n - getMx (b));
        cout << mn << '\n';
        return ;
    }
    
    ll mn = n;
    
    F (i, 1, n) {
        F (j, i, n) {
            Frac q = Frac(a[j]) / Frac(a[i]);
            if (q.x < 0 && (j - i) % 2 == 0) continue ;
            auto check = [&] (i128 s, i128 t) {
                i128 r = (i128)floorl ( powl((Lf)s, 1.0L / (Lf)(t)));
                for (i128 i = r - 5; i <= r + 5; ++ i) { // 因为精度问题因此需要枚举前几个数和后几个，不过似乎不枚举也能过？
                    i128 v = 1;
                    F (j, 1, t) v *= i;
                    if (s == v) return true;
                }
                return false;
            } ;
            Frac c;
            if (! check (q.x, j - i) || ! check (q.y, j - i)) continue ;
            auto get = [&] (i128 s, i128 t) {
                i128 r = (i128)floorl ( powl((Lf)s, 1.0L / (Lf)(t)));
                if (t == 0) return s;
                for (i128 i = r - 5; i <= r + 5; ++ i) {
                    i128 v = 1;
                    F (j, 1, t) v *= i;
                    if (s == v) return i;
                }
                return r;
            } ;
            c.x = get (q.x, j - i), c.y = get (q.y, j - i), c.flg = q.flg;
            Frac s = a[i];
            ll v = 0;
            F (k, i + 1, n) {
                s = s * c;
                if (s.x % s.y != 0) {
                    v = n;
                    break ;
                }
                i128 t = s.x / s.y * s.flg;
                if (t > 0 && t >= INF) {
                    v = n; break ;
                }
                if (t < 0 && t < -INF) {
                    v = n; break ;
                }
                if (t != a[k]) ++ v;
            }
            s = a[i];
            D (k, i - 1, 1) {
                s = s / c;
                if (s.x % s.y != 0) {
                    v = n;
                    break ;
                }
                i128 t = s.x / s.y * s.flg;
                if (t > 0 && t >= INF) {
                    v = n; break ;
                }
                if (t < 0 && t < -INF) {
                    v = n; break ;
                }
                if (t != a[k]) ++ v;
            }
            mn = min (mn, v);
        }
    }
    cout << mn << '\n';
}

int main () {
    int T;
    IOS
    cin >> T;
    while (T --> 0) Main ();
}
```
:::
