这题其实可以直接反过来算期望（？

题面容易想到 AC 自动机上 dp。建出自动机后，状态 $f_{i,j}$ 表示当前字符串长度为 $i$，对应到自动机上的节点为 $j$，求此时的期望，那么有转移（为了固定转移的起点，一定要倒着转移）：

$$f_{i,x} = \displaystyle\sum_{x\to y} \dfrac{f_{i+1,y}+tag_y}{alphabet}$$

这样最后 $f_{0,0}$ 就是答案了。然后用矩阵快速幂优化一下。

最后为了防止算重，经过一个 $tag=1$ 的点后要直接回到起点，也就是对于 $tag_y=1$ 的 $y$，把 $x\to y$ 的转移改成 $x\to 0$。



```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ld;
const int N = 80;
int n, m, al, tot;
struct Matrix
{
    ld a[N][N];
    inline Matrix() { memset(a, 0, sizeof(a)); }
    inline Matrix operator*(const Matrix &t) const
    {
        Matrix res;
        for (int i = 0; i <= tot; i++)
            for (int j = 0; j <= tot; j++)
                for (int k = 0; k <= tot; k++)
                    res.a[i][j] += a[i][k] * t.a[k][j];
        return res;
    }
    inline Matrix operator^(ll k)
    {
        Matrix res, x = *this;
        for (int i = 0; i <= tot; i++)
            res.a[i][i] = 1;
        while (k)
        {
            if (k & 1)
                res = res * x;
            x = x * x;
            k >>= 1;
        }
        return res;
    }
} A, B;
struct ACAM
{
    int t[N][26], fail[N], tag[N], deg[N];
    inline void insert(string s)
    {
        int p = 0;
        for (char c : s)
        {
            c -= 'a';
            if (!t[p][c])
                t[p][c] = ++tot;
            p = t[p][c];
        }
        tag[p] = 1;
    }
    inline void build()
    {
        queue<int> q;
        for (int i = 0; i < al; i++)
            if (t[0][i])
                q.emplace(t[0][i]);
        while (!q.empty())
        {
            int x = q.front();
            q.pop();
            tag[x] |= tag[fail[x]];
            for (int i = 0; i < al; i++)
                if (t[x][i])
                    fail[t[x][i]] = t[fail[x]][i], q.emplace(t[x][i]);
                else
                    t[x][i] = t[fail[x]][i];
        }
    }
} ac;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> m >> al;
    string s;
    for (int i = 1; i <= n; i++)
        cin >> s, ac.insert(s);
    B.a[0][++tot] = 1, ac.build();
    for (int i = 0; i < tot; i++)
        for (int j = 0; j < al; j++)
            if (ac.tag[ac.t[i][j]])
                A.a[0][i] += ld(1) / al, A.a[tot][i] += ld(1) / al;
            else
                A.a[ac.t[i][j]][i] += ld(1) / al;
    A.a[tot][tot] = 1;
    B = B * (A ^ m);
    cout << fixed << setprecision(10) << B.a[0][0] << '\n';
    return 0;
}
```
