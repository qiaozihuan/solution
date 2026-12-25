首先考虑两个会不会做，一个是 $a$ 序列一个是 $b$ 序列。

我们先考虑怎么统计呢，因为一个子序列可同时在两个序列出现很多次对吧，我们不能都数。

规定只数在这个序列依次出现的第一次，比如我们的子序列是 zxx 那么我们只在第一个序列中找到第一个 z 然后找他最近的下一个 x 依次这样。

因为 $n$ 比较小我们考虑这个子序列的最后一个数处于原序列的什么位置，假设分别位于 $a_i, b_j$ 那么我们设 $f_{i, j}$ 表示分别以 $a_i, b_j$ 结尾的子序列个数。

首先状态合法肯定要求 $a_i = b_j$ 我们再考虑下一步写上什么字符假设是 $x$ 那么我们分别在 $a, b$ 中找到接下来最近的 $x$ 字符的位置，假设为 $i', j'$ 那么就可以转移给 $f_{i', j'}$。和我们刚刚说的统计方法是一致的。

我们提前处理一下每个位置下一个出现 $x$ 这个字符的位置就行了。

对于三个序列是完全一致的。

复杂度为 $O(n^3 |\sum|)$。其中 $|\sum|$ 为字符集大小。

```cpp
#include<bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int P = 1e8;
const int N = 153;
const int inf = 1e9;
char a[N], b[N], c[N];
int f[N][N][N]; int lst[30];
int na[N][30], nb[N][30], nc[N][30];
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    f[0][0][0] = 1; int n; cin >> n; cin >> a + 1 >> b + 1 >> c + 1;
    rep(i, 0, 28) lst[i] = n + 1;
    repf(i, n, 0) { rep(x, 0, 25) na[i][x] = lst[x]; if(i)lst[a[i]-'a'] = i; }
    rep(i, 0, 28) lst[i] = n + 1;
    repf(i, n, 0) { rep(x, 0, 25) nb[i][x] = lst[x]; if(i)lst[b[i]-'a'] = i; }
    rep(i, 0, 28) lst[i] = n + 1;
    repf(i, n, 0) { rep(x, 0, 25) nc[i][x] = lst[x]; if(i)lst[c[i]-'a'] = i; }
    rep(i, 0, n) rep(j, 0, n) if(a[i] == b[j]) rep(k, 0, n) if(f[i][j][k])
    {
        rep(x, 0, 25)
        {
            f[na[i][x]][nb[j][x]][nc[k][x]] += f[i][j][k];
            if(f[na[i][x]][nb[j][x]][nc[k][x]] >= P) f[na[i][x]][nb[j][x]][nc[k][x]] -= P;
        }
    }
    ll ans = 0;
    rep(i, 1, n) rep(j, 1, n) if(a[i] == b[j]) rep(k, 1, n) if(f[i][j][k]) ans += f[i][j][k];
    cout << ans % P << endl;
    return 0;
}
```
