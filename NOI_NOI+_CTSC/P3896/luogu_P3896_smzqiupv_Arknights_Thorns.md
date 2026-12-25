### 这题的核心条件

对于 $100\%$ 的数据，保证 $1≤n≤30$，$1≤p≤2 \times 10^9$。

作为一个成熟的 oier，你应该对数据范围非常敏感了（学会打表了）（bushi

先解释一下题意：对于任意一个数 $x$，都有对应的 $g(x)$、$l(x)$、$f(x)$，这个不难理解，就是把 x 逐位拆开，然后重新排序组成新数，比如 $495$，$g(495)=954$，$l(495)=459$，$f(495)=g(495)-l(495)=954-459=495$，因为 $f(495)=495$，所以 $495$ 是幸运数。

因此，逃（da）课（biao）程序就有了:

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 39;
int l[N], a[N], b[N], c[N], num[19];

inline void chk(int n, int p)
// 用高精度验证 f，当然你也可以试试__int128
{
    memset(num, 0, sizeof(num));
    for (int i = p + 1; i <= n; ++ i) l[i] = 0;
    for (int i = 1; i <= n; ++ i)
        b[i] = a[n - i + 1] = l[i], ++ num[b[i]];
    bool f = false;
    for (int i = 1; i <= n; ++ i)
	{
        c[i] = a[i] - b[i];
        if (c[i] < 0) c[i] += 10, -- a[i + 1];
        -- num[c[i]];
		if (c[i]) f = true;
    }
    if (!f) return;
	for (int i = 0; i <= 9; ++ i)
		if (num[i])
			return;
	cout << '"';
    for (int i = n; i; -- i)
        cout << c[i];
    cout << '"' << ',' << endl;
}
inline void dfs(int x, int p, int n)
{
	if (!x)
		return chk(n, p);
	for (int i = p; i <= n; ++ i)
	{
		for (int j = p + 1; j <= i; ++ j)
			l[j] = x;
		dfs(x - 1, i, n);
	}
}
int main()
{
    freopen("db.out", "w", stdout);
    for (int i = 1; i <= 30; ++ i)
        dfs(9, 0, i);
    return 0;
}
```
然后你会发现大概 $6$ 分钟之后就有结果了，这个时候开个 char 数组直接把已经按格式输出的表复制到程序里头，剩下的部分直接暴力做就好了

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
char s[245][35] = {
// 此处省略打表结果
}
ll n, p, ans, l;

int main()
{
    cin >> n >> p;
    while (strlen(s[l]) < n) ++ l;
    while (strlen(s[l]) == n)
	{
       	ll x = 0;
        for (int i = 0; i < n; ++ i)
            x = (x * 10 % p + s[l][i] - '0') % p;
        ans = (ans + (x * x) % p) % p;
        ++ l;
    }
    cout << ans;
	return 0;
}
```
虽然这样能过这题，但还是建议看一下 dfs 的正解写法。
