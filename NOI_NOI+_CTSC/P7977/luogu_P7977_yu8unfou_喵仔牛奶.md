## Solution

考虑从 $s_i$ 个石子里面取出 $c$ 个，需要满足什么：
$$\begin{cases}ab=s_i\\a+b=c\end{cases}$$

也就是 $a(c-a)=s_i$，即 $a^2-ca+s_i=0$。根据八年级学过的二次方程判别式，方程有实数解的充要条件是 $\Delta=c^2-4s_i\ge 0$，即 $c\ge 2\sqrt{s_i}$。

也就是每次从至少一堆、至多 $k$ 堆石子里取走至少 $\lceil2\sqrt{s_i}\rceil$ 个。容易发现每堆独立，考虑求出每堆的 $\text{SG}$ 函数。

根据定义 $\text{SG}(x)=\text{mex}_{y\in[0,x-\lceil2\sqrt{x}\rceil]}\{\text{SG}(y)\}$，可以发现 $x-2\sqrt{x}=(\sqrt{x}-1)^2-1$ 不降，所以对于 $x'>x$，$x'$ 转移时的取值范围包含了 $x$ 转移时的取值范围。故我们有 $\text{SG}(x)=\text{SG}(x-\lceil2\sqrt{x}\rceil)+1$。

直接需要 $\mathcal{O}(S)$，考虑优化。可以发现 $\text{SG}(x)\le\sqrt{x}$，设 $l_i$ 为最小的 $x$ 使得 $\text{SG}(x)=i$，如果求出了这个，二分一下即可求出 $\text{SG}(x)$。考虑求出 $l_i$，设 $x=l_i,y=l_{i+1}$：
$$x=\lfloor y-2\sqrt{y}\rfloor$$
$$y-2\sqrt{y}-1<x\le y-2\sqrt{y}$$

考虑右边:
$$x\le (\sqrt{y}-1)^2-1$$
$$1+\sqrt{x+1}\le \sqrt{y}$$
$$y\ge(1+\sqrt{x+1})^2$$

同理可以求得左边，故 $y\in[(1+\sqrt{x+1})^2,(1+\sqrt{x+2})^2)$。直接令 $l_i=(1+\sqrt{l_{i-1}+1})^2$，不断尝试 $+1$ 即可。

至于取 $[1,k]$ 堆，套个 [k-SG](https://www.luogu.com.cn/article/1am7gm8b) 即可。

时间复杂度 $\mathcal{O}(n\log S+\sqrt{S})$。

## Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
#define SZ(x) (int)(x).size()
#define ALL(x) (x).begin(), (x).end()
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 3e7 + 5;
	LL n, k, S, B, x, lw[N], b[N];
	int main() {
		cin >> n >> k >> S, B = sqrt(S);
		REP(i, 1, B) {
			lw[i] = pow(sqrt(lw[i - 1] + 1) + 1, 2);
			while (lw[i] - ceil(sqrt(lw[i]) * 2) < lw[i - 1]) lw[i] ++;
		}
		REP(i, 1, n)
			cin >> x, b[i] = upper_bound(lw + 1, lw + 1 + B, x) - lw - 1;
		int chk = 1;
		REP(i, 0, 16) {
			int x = 0;
			REP(j, 1, n) x += (b[j] >> i & 1);
			chk &= !(x % (k + 1));
		}
		cout << (chk ? "NO" : "YES") << '\n';
		return 0;
	}
}
```
