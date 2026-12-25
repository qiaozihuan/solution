一个自然的想法就是每个数字复制几次放进去，但是这样太劣了，一旦某个数出错那么就完蛋了，所以我们尽量让更充分的利用信息，一种可行的方法就是转化成多项式，用拉格朗日插值法。

我们将原数组的 $100$ 个数，视为一个 $99$ 次多项式 $f(x)$ 在 $x = 0 \sim 99$ 时的取值。如果我们能额外算出这个多项式在 $x = 100 \sim 149$ 时的 $50$ 个取值，我们就拥有了 $150$ 个点。根据多项式的性质，在这 $150$ 个点中，只要有任意 $100$ 个点在传输中存活下来，我们就可以利用拉格朗日插值法，完美还原出这个唯一的 $99$ 次多项式，进而求出原数组！这种做法的本质，是将离散的个别数字，绑定成了一个具有极强冗余校验能力的整体。

传送的长度 $\le 750$ 即可获得满分。我们手头有 $150$ 个点位，每个点位恰好可以重复发送 $5$ 次（$150 \times 5 = 750$）。

在接收端，对于每组 $5$ 个相同的点，只要真实数字出现次数 $\ge 2$ 次，由于错误数据是在 $[0, 998244353)$ 中完全随机生成的，我们就可以毫无悬念地通过**找众数**来确立该点的真实值。

那么，在这种策略下，我们的翻车概率到底有多大？我们可以从微观和宏观两个维度进行极其严谨的概率计算：

**单个点位报废的概率**

一个点发了 $5$ 遍，每个数字被随机篡改的概率是 $50\%$。该点位“报废”（即真实值出现次数 $< 2$ 次）的情况只有两种：

- 真实值出现 $0$ 次的概率：$\binom{5}{0} \times (\frac{1}{2})^5 = \frac{1}{32}$
- 真实值出现 $1$ 次的概率：$\binom{5}{1} \times (\frac{1}{2})^5 = \frac{5}{32}$

因此，单个点位在传输中报废的概率为 $p = \frac{6}{32} = \frac{3}{16} = 18.75\%$。存活的概率为 $\frac{13}{16} = 81.25\%$。

**整组数据解码失败的概率**

这本质上是一个二项分布。有兴趣可以算算，总之很对。

实现还是有一点难度的，也可能是我写的比较蠢。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
typedef long long ll;
const int P = 998244353;
ll qmi(ll x, ll y)
{
    ll res = 1;
    while(y)
    {
        if(y & 1) res = x * res % P;
        x = x * x % P; y >>= 1;
    }
    return res;
}
const int L = 99, R = 149;
bool mem = 0;
int H[155][155]; ll pre[155][155], suf[155][155];
ll inv_m[155];
ll frac[155];
vector <int> Encode ( vector <int> vec )
{
    int n = vec.size();
    if(! mem) 
    {
        rep(idx, L, R)
        {
            int val = idx;
            rep(i, 0, n - 1) H[idx][i] = val, val --;
        }
        rep(idx, L, R)
        {
            pre[idx][0] = H[idx][0];
            rep(i, 1, n - 1) pre[idx][i] = pre[idx][i - 1] * H[idx][i] % P;
            suf[idx][n - 1] = H[idx][n - 1];
            repf(i, n - 2, 0) suf[idx][i] = suf[idx][i + 1] * H[idx][i] % P;
        }
        frac[0] = 1;
        rep(i, 1, n - 1) frac[i] = frac[i - 1] * i % P;
        rep(i, 0, n - 1)
        {
            ll m = frac[i] * frac[n - 1 - i] % P;
            if((n - 1 - i) & 1) m = (P - m) % P;
            inv_m[i] = qmi(m, P - 2);
        }
    }
    mem = 1;
    vector<int> x(n), y(n);
    rep(i, 0, n - 1) x[i] = i, y[i] = vec[i];
    vector<int> A; rep(i, 0, n - 1) rep(jjj, 1, 5) A.push_back(y[i]);
    rep(val, 100, 150 - 1)
    {
        ll ans = 0;
        rep(i, 0, n - 1)
        {
            ll res = y[i];
            if(i != 0) res *= pre[val][i - 1], res %= P;
            if(i != n - 1) res *= suf[val][i + 1], res %= P;
            res *= inv_m[i]; res %= P;
            ans += res; ans %= P;
        }
        rep(jjj, 1, 5) A.push_back(ans);
    }
	return A;
}
vector<int> Decode(vector<int> vec)
{
    vector<pair<int, int> > v;
    v.reserve(150);
    for (int i = 0, x = 0; i < 750; i += 5, x++)
    {
        int fff = -1;
        for (int j = 0; j < 5; j++)
        {
            for (int k = j + 1; k < 5; k++)
                if (vec[i + j] == vec[i + k])
                {
                    fff = vec[i + j];
                    break;
                }
            if (fff != -1) break;
        }
        if (fff != -1) v.push_back({x, fff}); 
    }
    v.resize(100);
    vector<ll> inv_m(100);
    for (int i = 0; i < 100; i++)
    {
        ll m = 1;
        for (int j = 0; j < 100; j++)
        {
            if (i == j) continue;
            ll diff = (v[i].first - v[j].first) % P;
            diff = (diff + P) % P;
            m = m * diff % P;
        }
        inv_m[i] = qmi(m, P - 2);
    }
    vector<int> Res(100);
    vector<ll> pre(100), suf(100);
    for (int val = 0; val < 100; val++)
    {
        bool eX = false;
        for(int i = 0; i < 100; i++)
            if (v[i].first == val)
            {
                Res[val] = v[i].second;
                eX = true;
                break;
            }
        if (eX) continue;
        pre[0] = (val - v[0].first + P) % P;
        for (int i = 1; i < 100; i++)
        {
            pre[i] = pre[i - 1] * ((val - v[i].first + P) % P) % P;
        }
        suf[99] = (val - v[99].first + P) % P;
        for (int i = 98; i >= 0; i--)
        {
            suf[i] = suf[i + 1] * ((val - v[i].first + P) % P) % P;
        }
        ll ans = 0;
        for (int i = 0; i < 100; i++)
        {
            ll num = 1;
            if (i != 0) num = num * pre[i - 1] % P;
            if (i != 99) num = num * suf[i + 1] % P;
            ll term = (ll)v[i].second * num % P * inv_m[i] % P;
            ans = (ans + term) % P;
        }
        Res[val] = ans;
    }
    return Res;
}
```
:::
