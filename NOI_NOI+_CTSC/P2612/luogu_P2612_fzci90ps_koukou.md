谁教你这么出题的？

显然这个概率是假的，只需要求出波动强度 $\ge M$ 的方案数即可。不妨去求波动强度 $<M$ 的方案数，那么根据 [这个题](https://www.luogu.com.cn/problem/P9197) 的套路，考虑从 $1,2,\dots,n$ 的顺序插入序列 $P$。

首先显然有

$$
y-x=\sum_{i=x}^{i\le y-1}(i+1-i)
$$

于是考虑每个 $(i+1)-i$ 被覆盖的次数。

$dp_{i,j,k,c}$ 表示现在需要插入 $i$，已经有 $j$ 段连续的数，其中 $1$ 和 $n$ 被覆盖了 $k$ 个（及两个端点被覆盖了几个，取值 $0\sim2$），当前波动强度为 $c$ 时的方案数。

那么现在旁边还有空位的端点数为 $2j-k$，因为是从小到大填的，所以所有填上去的数字都会 $<i$，将来要填在空位上的数都 $\ge i$，也就是说所有旁边有空位的端点都会产生一组贡献，和起来就是 $2j-k$。

显然有 $5$ 种转移方式：
1. 新开段，不封边界
2. 新开端，封边界
3. 接一个段，不封边界
4. 接一个段，封边界
5. 合并两个段

转移方程都很简单，自己思考一下。

然后这个显然可以滚动数组一下，但是这不重要。

你发现出题人不知道想要干什么，要你输出 $30$ 位，这显然存不下。

于是你要写一个高精度。然后发现 $N\le100$ 的数据跑不过去。此时 $K\le8$，换成 `long double` 即可。

谁教你这么出题恶心人的！！！

:::success[没有高精度的代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e2 + 5;
const int V = 6e3 + 5;
int n, l, k;
ll ans, fac, dp[2][N][3][V];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> l >> k;
    dp[0][0][0][0] = 1, l = min(l - 1, n * (n - 1) / 2);
    for(int i = 1; i <= n; i++)
    {
        int now = (i & 1), lst = !now;
        memset(dp[now], 0, sizeof(dp[now]));
        for(int j = 0; j < i; j++)
        {
            for(int k = 0; k <= 2; k++)
            {
                for(int c = 0; c <= l; c++)
                {
                    if(!dp[lst][j][k][c]) continue;
                    int nc = ((j << 1) - k) * (i != 1) + c;
                    if(nc > l) continue;
                    dp[now][j + 1][k][nc] += dp[lst][j][k][c] * (j + 1 - k);
                    if(k < 2) dp[now][j + 1][k + 1][nc] += dp[lst][j][k][c] * (2 - k);
                    if(j) dp[now][j][k][nc] += dp[lst][j][k][c] * ((j << 1) - k);
                    if(j && k < 2) dp[now][j][k + 1][nc] += dp[lst][j][k][c] * (2 - k);
                    if(j >= 2) dp[now][j - 1][k][nc] += dp[lst][j][k][c] * (j - 1);
                }
            }
        }
    }
    for(int c = 0; c <= l; c++) ans += dp[n & 1][1][2][c];
    fac = 1;
    for(int i = 1; i <= n; i++) fac *= i;
    cout << fixed << setprecision(k) << 1.0 * (fac - ans) / fac;
    return 0;
}
```
:::

:::success[高精度部分]
```cpp line-numbers
struct BIGNUM
{
    unsigned char d[70];
    int len;
    BIGNUM(ll x = 0)
    {
        memset(d, 0, sizeof(d));
        if(!x) 
        {
            len = 1;
            return; 
        }
        len = 0;
        while(x)
        {
            d[len++] = x % 10;
            x /= 10; 
        }
    }
    void clear()
    {
        len = 1;
        memset(d, 0, sizeof(d)); 
        return;
    }
    bool zero() const 
    {
        return len == 1 && !d[0]; 
    }
    void trim()
    {
        while(len > 1 && !d[len - 1]) len--; 
        return;
    }
    BIGNUM& operator += (const BIGNUM &o)
    {
        int c = 0, m = max(len, o.len);
        for(int i = 0; i < m || c; i++)
        {
            if(i == len) d[len++] = 0;
            d[i] += c + (i < o.len ? o.d[i] : 0);
            c = d[i] / 10;
            d[i] %= 10;
        }
        return *this;
    }
    BIGNUM& operator *= (ll x)
    {
        if(!x) 
        {
            clear(); 
            return *this; 
        }
        ll c = 0;
        for(int i = 0; i < len || c; i++)
        {
            if(i == len) d[len++] = 0;
            ll t = (ll)d[i] * x + c;
            d[i] = t % 10;
            c = t / 10;
        }
        trim();
        return *this;
    }
    BIGNUM operator * (ll x) const 
    {
        BIGNUM r = *this;
        r *= x; 
        return r; 
    }
    BIGNUM operator - (const BIGNUM &o) const
    {
        BIGNUM r = *this;
        int b = 0;
        for(int i = 0; i < r.len; i++)
        {
            int val = r.d[i] - b - (i < o.len ? o.d[i] : 0);
            if(val < 0) val += 10, b = 1;
            else b = 0;
            r.d[i] = val;
        }
        r.trim();
        return r;
    }
    bool operator < (const BIGNUM &o) const
    {
        if(len != o.len) return len < o.len;
        for(int i = len - 1; i >= 0; i--)
        {
            if(d[i] != o.d[i]) return d[i] < o.d[i];
        }
        return 0;
    }
};
void output(BIGNUM num, BIGNUM den, int k)
{
    int integer = 0;
    if(!(num < den)) num = num - den, integer = 1;
    string s;
    for(int i = 0; i <= k; i++)
    {
        num *= 10;
        int q = 0;
        while(!(num < den)) num = num - den, q++;
        s.push_back('0' + q);
    }
    if(s[k] >= '5')
    {
        int i = k - 1;
        while(i >= 0 && s[i] == '9') s[i--] = '0';
        if(i >= 0) s[i]++;
        else 
        {
            integer++;
            s = string(k, '0'); 
        }
    }
    if(k == 0) 
    { 
        cout << integer; 
        return; 
    }
    cout << integer << "." << s.substr(0, k);
    return;
}
```
:::
