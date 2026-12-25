居然没多少人写题解。省流：水题，但是细节有亿点点多。

明显的数位 dp，但是注意是从后往前合，而不是从前往后。。而且要把 $0$ 算上去。

$f_{i,j}$ 表示把 $[i,n]$ 合出一个 $j$ 的方案数，然后写个二进制高精就好了。

转移的话，题目的操作其实就是 $x\operatorname{or}y$ 取反，所以是：

$f_{i,j} = \displaystyle\sum_{cur=0}^{lim}\sum_{k=0}^1f_{i+1,k}[cur\operatorname{or}k\ne j]$

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 205;
int T, n, m, vis[N][2][2];
struct Int
{
    int a[N];
    inline Int() { memset(a, 0, sizeof(a)); }
    inline Int(int k)
    {
        for (int i = n; i; i--, k >>= 1)
            a[i] = k & 1;
    }
    inline int &operator[](const int &x) { return a[x]; }
    inline void operator+=(const Int &t)
    {
        for (int i = n; i; i--)
            if ((this->a[i] += t.a[i]) > 1)
                this->a[i] -= 2, this->a[i - 1]++;
    }
    inline void operator-=(const Int &t)
    {
        for (int i = n; i; i--)
            if ((this->a[i] -= t.a[i]) < 0)
                this->a[i] += 2, this->a[i - 1]--;
    }
    inline void print()
    {
        bool flag = 0;
        for (int i = 1; i <= n; i++)
            if (flag |= a[i])
                cout << a[i];
        if (!flag)
            cout << 0;
        cout << '\n';
    }
} f[N][2][2], a, L, R;
inline Int dfs(int x, int free, int k)
{
    int lim = free ? 1 : a[x];
    if (x == n)
        return k <= lim;
    if (vis[x][free][k])
        return f[x][free][k];
    Int res = 0;
    for (int i = 0; i <= lim; i++)
        for (int j = 0; j < 2; j++)
            if (!(i | j) == k)
                res += dfs(x + 1, free | i < lim, j);
    vis[x][free][k] = 1;
    return f[x][free][k] = res;
}
inline Int solve(Int arr)
{
    bool flag = 0;
    for (int i = 1; i <= n; i++)
        flag |= arr[i];
    if (!flag)
        return 0;
    a = arr;
    memset(vis, 0, sizeof(vis));
    memset(f, 0, sizeof(f));
    return dfs(1, 0, m);
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> T;
    while (T--)
    {
        cin >> n >> m;
        char c;
        for (int i = 1; i <= n; i++)
            cin >> c, L[i] = c == '1';
        for (int i = 1; i <= n; i++)
            cin >> c, R[i] = c == '1';
        Int res = solve(R);
        L -= 1, res -= solve(L);
        res.print();
    }
    return 0;
}
```
