$\Large\text{Solution}$

这里说明一下三模 NTT 求逆为什么不能像普通求逆时，对两个多项式 DFT 后把整个式子 IDFT 再 CRT。感觉其他两篇 NTT 题解讲得不是很清楚。

以多项式乘法为例，三模 NTT 的原理，是用三个类似 $998244353$ 的特殊模数 $m_1,m_2,m_3$ 对多项式分别进行一次操作，求出一个在这个模数下的结果。对于精确结果 $a$ 和模数下的结果 $b_1,b_2,b_3$，我们有：

$$
\begin{cases}
a_i\equiv b_{1,i}\pmod {m_1}\\
a_i\equiv b_{2,i}\pmod {m_2}\\
a_i\equiv b_{3,i}\pmod {m_3}\\
\end{cases}
$$

所以我们可以用 CRT 求出一个 $a_i$ 满足 $a_i \equiv x\pmod {m_1m_2m_3}$，由于选取的三个模数都是 $10^9$ 级别，积为 $10^{27}$ 级别，而精确结果应该是 $10^{23}$ 以内的，所以这样 CRT 求出的最小的 $x$ 就是 $a_i$ 的精确值。这个时候再对题目要求的模数取模即可。

而在求逆的过程中，式子是 $2B-AB^2$，问题不是出在减法的取模上，而是 $AB^2$ 乘起来也会变成 $10^{27}$ 左右的数，这样 CRT 出来的就不一定是精确值了。所以我们要采取先求 $AB$，CRT出精确值后，再求 $(2-AB)B$ 的方式。

迭代的过程必须一次 NTT 一次 CRT 也是一个道理。

$\Large\text{Code}$

```cpp line-numbers
#include <bits/stdc++.h>
//#define int long long
#define x first
#define y second
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair <int, int> pii;
typedef pair <int, pii> piii;
const double PI = acos (-1);
const double eps = 1e-10;
const int N = 5.1e5 + 10, M = 2e5 + 10;
const int tmod = 1e9 + 7;
//const int mod = 998244353;
int mod[3] = {998244353, (1 << 21) * 479 + 1, (1 << 26) * 7 + 1};
__int128 mul = (__int128) mod[0] * mod[1] * mod[2];
int add(int x, int mod) {return (x >= mod) ? (x - mod) : x;}
int dec(int x, int mod) {return (x < 0) ? (x + mod) : x;}
int qmi(ll a, int b, int p)
{
    a %= p;
    ll t = 1;
    while (b)
    {
        if (b & 1) t = t * a % p;
        a = a * a % p, b >>= 1;
    }
    return t;
}
int lim, pos[N];
void init(int len)
{
    for (lim = 1; lim <= len; lim <<= 1);
    for (int i = 1; i < lim; i++)
        pos[i] = (pos[i >> 1] >> 1) | ((i & 1) * (lim >> 1));
}
struct poly
{
    vector <ll> v;
    ll& operator [] (const int& x) {return v[x];}
    int siz() {return v.size () - 1;}
    void extend(int len) {v.resize (len);}
    void print(int len)
    {
        for (int i = 0; i < len; i++)
            cout << v[i] << " ";
        cout << "\n";
    }
    void ntt(bool mode, int mod)
    {
        if (v.size () < lim) extend (lim);
        for (int i = 1; i < lim; i++)
            if (i < pos[i]) swap (v[i], v[pos[i]]);
        for (int mid = 1; mid < lim; mid <<= 1)
        {
            int wn = qmi (3, (mod - 1) / (mid << 1), mod);
            for (int i = 0; i < lim; i += mid << 1)
            {
                ll w = 1;
                for (int j = 0; j < mid; j++)
                {
                    int x = v[i + j], y = v[i + j + mid] * w % mod;
                    v[i + j] = add (x + y, mod);
                    v[i + j + mid] = dec (x - y, mod);
                    w = w * wn % mod;
                }
            }
        }
        if (mode) return;
        int inv = qmi (lim, mod - 2, mod);
        reverse (v.begin () + 1, v.begin () + lim);
        for (int i = 0; i < lim; i++)
            v[i] = v[i] * inv % mod;
    }
    static poly CRT(poly a, poly b, poly c, int len)
    {
        poly res; res.extend (len);
        for (int i = 0; i < len; i++)
        {
            __int128 tep = 0;
            (tep += mul / mod[0] * qmi (mul / mod[0], mod[0] - 2, mod[0]) * a[i]) %= mul;
            (tep += mul / mod[1] * qmi (mul / mod[1], mod[1] - 2, mod[1]) * b[i]) %= mul;
            (tep += mul / mod[2] * qmi (mul / mod[2], mod[2] - 2, mod[2]) * c[i]) %= mul;
            res[i] = tep % tmod;
        }
        return res;
    }
    friend poly operator * (poly a, poly b)
    {
        int len = a.siz () + b.siz ();
        init (len);
        poly c, d, res[3];
        for (int i = 0; i < 3; i++)
        {
            res[i].extend (lim);
            c = a, d = b;
            c.ntt (1, mod[i]), d.ntt (1, mod[i]);
            for (int j = 0; j < lim; j++)
                res[i][j] = c[j] * d[j] % mod[i];
            res[i].ntt (0, mod[i]);
            res[i].extend (len + 1);
        }
        res[0] = CRT (res[0], res[1], res[2], len + 1);
        return res[0];
    }
    poly inv()
    {
        poly f0; f0.v.push_back (qmi (v[0], tmod - 2, tmod));
        for (int i = 1; i < v.size (); i <<= 1)
        {
            poly a = *this;
            // init ((i << 2) - 1);
            a.extend (i << 1), f0.extend (i << 1);
            poly ab = a * f0;
            ab.extend (i << 1);
            for (int j = 0; j < ab.v.size (); j++)
                ab[j] = tmod - ab[j];
            ab[0] = add (ab[0] + 2, tmod);
            f0 = f0 * ab;
            f0.extend (i << 1);
        }
        return f0;
    }
} A;
signed main()
{
    cin.tie (0), cout.tie (0);
    ios :: sync_with_stdio (false);
    int n; cin >> n;
    A.extend (n);
    for (int i = 0; i < n; i++) cin >> A[i];
    A.inv ().print (n);
    return 0;
}
```
