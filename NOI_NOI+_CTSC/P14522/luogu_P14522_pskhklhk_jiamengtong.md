非常好玩的一道题！

下文中对于集合的描述是二进制意义下的。记 $A = \max\limits_{i=1}^n a_i$。

先考虑 $f$ 怎么算。如果一共只有 $1$ 个数，答案显然。否则，对于这一种运算，可以观察到 $x\ominus y$ 一定是 $x$ 的子集。那么，如果我们知道最后一次操作是 $p\ominus q$，那么答案就一定是 $p$ 的子集。考虑枚举 $p$，这时 $p$ 再参与前面的运算一定不优，于是把 $p$ 从可以选的数中移除，再枚举一个 $S\subseteq p$ 表示 $p\ominus q$，注意我们并不需要答案恰好等于这个，至于要保证存在一个 $S$ 的超集合法即可。那么 $S$ 没有的位都是不重要的，可以直接不考虑。**下面的讨论都基于把 $S$ 没有的位删除。** 那么现在所有数一定是 $S$ 的子集。我们希望最后的 $q$ 是 $0$，只有这样才能满足 $S\subseteq (p\ominus q)$。如果在当前可选的数中，存在一个数 $x$，满足 $x$ 的所有位在剩余的数除去 $x$ 都至少出现一次，那么这个 $S$ 就是合法的。因为我们把 $x$ 跟所有数减一遍就变成 $0$ 了。如果没有这样的数，$S$ 一定不合法。这是由于剩余每个数都存在一个位满足它是剩余的数中唯一的。那么我们就可以归纳地证明出来每次一操作后每个数仍然有这样的性质。那么 $q$ 一定不为 $0$。

这样我们就有了一个多项式复杂度的做法了。还需要继续优化。

考虑判定条件，由鸽笼原理，如果我们有超过 $\lceil \log A\rceil + 1$ 个数，那么判定条件一定为真，这时选择任意的 $p,S$ 都合法，所以 $f$ 一定等于区间内最大值。这个是容易用单调栈计算的。

那我们只剩下区间长度为 $O(\log A)$ 的情况要计算。暴力枚举 $p,x$，记 $H$ 为 $(p\text{ and } x)$ ，$T$ 为所有数除去 $p,x$ 的按位或，则它们可以给答案产生 $(p \text{ xor } H) \text{ or } (T \text{ and } H)$ 的贡献。计算 $T$ 可以先预处理出长度为 $O(\log A)$ 的子段的按位或，然后再把扣掉 $p,x$ 之后剩下的至多三段拼起来。由此我们得到了一个 $O(n\log^3 A)$ 的做法。

将左端点相同的 $f$ 放在一起考虑，$f(i,j)$ 由 $f(i,j-1)$ 递推。具体地，我们将 $a_j$ 加入时，枚举 $i\le k < j$ 计算 $p=a_k,x=a_j$ 以及 $x=a_k,p=a_j$ 的两种贡献。同时还需维护出新加入 $a_j$ 对其他 $(p,x)$ 对的 $T$ 的影响。枚举 $a_j$ 有的位，如果之前的一对 $p,x$ 不同时包含这一位，显然不会对答案造成影响。同时如果这一位之前出现了至少三次，那么之前的任意一对同时包含这一位的 $p,x$ 都已经算过了这一位的贡献，也不需要管。所以唯一要重新计算的就是之前**恰好**出现过两次的位。他们对应的 $(p,x)$ 对只有两种，暴力对答案更新即可。由于答案不降（由上述做法不难得出），每次对将当前答案取 $\max$ 即可。时间复杂度 $O(n\log^2 A)$。

```cpp
#include<bits/stdc++.h>
#define M 200005
#define int long long
#define mod 998244353
#define K 35
#define B 30
using namespace std;
int n, a[M], buc[K], lst[K][3], orn[M][K], stk[M], top;
int get(int x, int y)
{
	int res = 0;
	for(int i = 26; i >= 0; i--) if((x & (1 << i)) && !(y & (1 << i))) res += (1 << i);
	return res;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++)
	{
		for(int j = i; j <= i + B - 1; j++) orn[i][j - i + 1] = (orn[i][j - i] | a[j]);
	}
	int ans = 0;
	for(int i = 1; i <= n; i++)
	{
		int mx = 0;
		auto upd = [&](int x, int y, int r)
		{
			int tot = max(a[x] ^ (a[x] & a[y]), a[y] ^ (a[x] & a[y])), Orn = 0;
			Orn = orn[i][x - i] | orn[x + 1][y - x - 1] | orn[y + 1][r - y];
			mx = max(mx, tot + (Orn & (a[x] & a[y])));
		};
		memset(buc, 0, sizeof(buc));
		int MX = 0;
		for(int j = i; j <= min(n, i + B - 1); j++)
		{
			MX = max(MX, a[j]);
			if(j == i) (ans += a[i]) %= mod;
			else if(j == i + 1) (ans += max(get(a[i], a[i + 1]), get(a[i + 1], a[i]))) %= mod;
			for(int k = i; k < j; k++) upd(k, j, j);
			for(int k = 0; k <= B; k++) if(a[j] & (1 << k))
			{
				if(buc[k] > 2) continue;
				if(buc[k] == 0) lst[k][0] = j, buc[k]++;
				else if(buc[k] == 1) lst[k][1] = j, buc[k]++;
				else
				{
					upd(lst[k][0], lst[k][1], j);
					buc[k]++;
				}
			}
			if(j > i + 1) (ans += mx) %= mod;
			(ans += mod - MX) %= mod;
		}
	}
	stk[++top] = n + 1;
	a[n + 1] = 0x3f3f3f3f;
	int sum = 0;
	for(int j = n; j >= 1; j--)
	{
		while(top && a[stk[top]] <= a[j]) (sum += mod - (stk[top - 1] - stk[top]) * a[stk[top]] % mod) %= mod, top--;
		stk[++top] = j;
		(sum += (stk[top - 1] - stk[top]) * a[stk[top]]) %= mod;
		(ans += sum) %= mod;
	}
	cout << ans << '\n';
	return 0;
}
```
