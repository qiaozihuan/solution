> 场切了，我真棒。
>
> 喜欢这种循循善诱的题目。

---

首先我们注意到这个“每次异或一行/一列”自由度其实挺低，因为整个矩阵的结果完全由每一行和每一列最终异或的值确定（因为异或有交换律和结合律）。

那么我们考虑如何确定每一行和每一列到底共异或了多少。首先需要明确的一点是，这个是求不出来的——你可以所有行和所有列同时异或一个数。但是你可以求出来这样的东西——每一行异或的值都是一个确定的数 $x$ 异或某一个我们求出的数字 $a_i$，每一列是某个确定的数（和行的相同）异或一个确定的值 $b_i$。

这些 $a_i$ 和 $b_i$ 很容易求，我们注意到同一行两个数异或就能抵消掉这一行异或的值，就能求出每两列异或的值的异或，这样就能得到所有列异或的值的关系；所有行类似。而对于行和列，我们随便检查一个元素，比如 $A_{1,1}$ 即可。记得判断是否矛盾。

那么现在问题转化为：

有 $n+m$ 个数字 $p_{1\dots n+m}$ 还有 $n+m$ 个限制 $g_{1\dots n+m}$。求一个数字 $x$，进行若干次操作，每次操作选择 $i,j$，满足 $i\in [1,n+m],j\in [0,g_i]$，然后 $p_i\gets p_i\oplus j$。最小化使 $p_i$ 变成全 $x$ 的操作次数。

首先我们考虑在给定 $x$ 的情况下怎么做。此时相当于给定 $p$，变成全 $0$。注意到每个数字是独立的。

首先如果 $\operatorname{highbit}(p_i)>\operatorname{highbit}(g_i)$ 显然是无解的。然后如果 $p_i=0$ 不需要操作，$p_i\ge g_i$ 一次操作就可以。如果 $\operatorname{highbit}(p_i)=\operatorname{highbit}(g_i)$ 但是 $p_i>g_i$ 呢？

首先显然一步不可以。然后我们可以一次操作把 $\text{highbit}$ 填上，再一次操作把剩下的位填上，所以是两次。

所以单个 $p,q$ 的操作次数是 $f(p,q)=\begin{cases}0&p=0\\1&1\le p\le q\\2&q<p<2\times \operatorname{highbit}(q)\\+\infty&p\ge 2\times \operatorname{highbit}(q)\end{cases}$。

那么我们考虑不知道 $x$ 怎么判断是否有解。显然对于每个限制 $p_i\oplus x\le 2\times\operatorname{highbit}(q_i)$ 我们都能知道 $x$ 的一个范围，那么全部求交即可。

这样我们不仅判断出了是否有解，还求出了 $x$ 的取值范围。同时注意到所有限制的 $x$ 的范围都是一段前缀相同，一段后缀任选，也就是 01-Trie 的一个子树。那么求交后也必然是个子树，满足这样的条件。

那么我们就可以根据 $x$ 的取值范围反向推出 $p_i\oplus x$ 的取值范围了。随便分讨一下（我们限定了范围所以不会出现 $+\infty$ 的情况）可能有哪些取值即可。

那我们考虑给定了取值范围求贡献，最小化总贡献怎么做。考虑到这是二进制，我们拍 01-Trie 上处理即可。做完了。

求 $p,g$ 时间复杂度 $O(nm)$，后面时间复杂度 $O((n+m)\log V)$。总时间复杂度 $O(nm+(n+m)\log V)$。

官解是什么垃圾做法。01-Trie 是最优美的。

:::info[rec&code]

多测没有清空 Trie 根节点的权值和左右儿子虚空调试一万年。

还是要相信自己的代码。

[rec](https://www.luogu.com.cn/record/289810086)。

```cpp
/*
每行有一个权值

每列有一个权值

显然你可以得出每行的权值之间的关系和每列的关系

那么每行和每列异或的数都可以表示为 x ^ ? 的形式，? 可以求，x 是【某个数字】

这样就完成了无范围限定。

我们考虑操作次数。

给定范围 <= k，如何判断【一个数】要多少次异或。

首先如果 <= k，那么直接做即可。

否则我们看最高位，如果比 k 大，No sol.

再否则就是 2。我们先搞出最高位然后直接填上剩余位即可。
*/
/*
很好。但是这个 x ^ ? 仍然不是很好处理。

我们考虑先判断是否有解。

对于每个形式为 x ^ ? 的数字，我们都有一个 highbit 的限制……其实也就是一个范围限制。

那么这样就可以得到一个关于 x 的范围限制了……吗？

嗯，是的。

同时我们考虑 highbit 限制最小的数字。可以直接得到它的范围限制！

那么我们就完成了一般情况的有解判定。
*/
/*
如何最小化操作次数？

现在就要开始仔细思考了。

首先我们得到了一个合法的解。

> 注意到这个操作次数是大小关系，也就是二进制下的字典序。

我们从高到低贪心……对吗？对于某一位，如果看整体异或 0/1 的结果。如果某一种不合法显然是不选，否则看哪种的贡献多……对吗？

欸对我们可以把范围限制去了。

01-trie
*/
#include <cstdio>
#include <vector>
#include <cassert>
#include <algorithm>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

int r[50005], c[50005];
int rval[50005], cval[50005];
vector<int> mp[50005];

int k0[10000005], k1[10000005];
int val[10000005];


int main()
{
	int t;
	scanf("%d", &t);
	while(t--)
	{
		int n, m;
		scanf("%d%d", &n, &m);
		for(int i=1;i<=n;i++) scanf("%d", r + i);
		for(int i=1;i<=m;i++) scanf("%d", c + i);
		for(int i=1;i<=n;i++)
		{
			mp[i].clear();
			mp[i].resize(m + 5);
			for(int j=1;j<=m;j++)
			{
				scanf("%d", &mp[i][j]);
			}
		}
		bool flag = true;
		rval[1] = 0;
		for(int i=2;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				if(j == 1) rval[i] = mp[i][j] ^ mp[i-1][j];
				else if((mp[i][j] ^ mp[i-1][j]) != rval[i])
				{
					flag = false;
					break;
				}
			}
			rval[i] ^= rval[i-1];
			if(!flag) break;
		}
		if(!flag)
		{
			for(int i=1;i<=n;i++)
			{
				mp[i].clear(); mp[i].shrink_to_fit();
			}
			printf("-1\n");
			continue;
		}
		cval[1] = mp[1][1];
		for(int j=2;j<=m;j++)
		{
			for(int i=1;i<=n;i++)
			{
				if(i == 1) cval[j] = mp[i][j] ^ mp[i][j-1];
				else if((mp[i][j] ^ mp[i][j-1]) != cval[j])
				{
					flag = false;
					break;
				}
			}
			cval[j] ^= cval[j-1];
			if(!flag) break;
		}
		if(!flag)
		{
			for(int i=1;i<=n;i++)
			{
				mp[i].clear(); mp[i].shrink_to_fit();
			}
			printf("-1\n");
			continue;
		}
		long long xl = 0, xr = 0x3f3f3f3f3f3f3f3f;
		vector<pair<long long, long long>> vk;
		for(int i=1;i<=n;i++)
		{
			vk.push_back({rval[i], r[i]});
		}
		for(int i=1;i<=m;i++)
		{
			vk.push_back({cval[i], c[i]});
		}
		// 有解判定 & 范围限制
		// qwq!
		// 不会做 T1 真没救了吧这个
		// ！！！我去怎么要特判 <= 0 的情况！
		// 这！不好！玩！
		for(const auto &[xv, lm] : vk)
		{
			if(lm == 0)
			{
				xl = max(xl, xv);
				xr = min(xr, xv);
				continue;
			}
			long long kg = __lg(lm);
			// highbit <= kg
			long long kv = xv & (~((1u << (kg + 1)) - 1));
			xl = max(xl, kv);
			xr = min(xr, kv ^ ((1u << (kg + 1)) - 1));
		}
		if(xl > xr)
		{
			for(int i=1;i<=n;i++)
			{
				mp[i].clear(); mp[i].shrink_to_fit();
			}
			printf("-1\n");
			continue;
		}
		if(xl == xr)
		{
			int cnt = 0;
			for(const auto &[xv, lm] : vk)
			{
				if(xl ^ xv)
				{
					if((xl ^ xv) <= lm) cnt++;
					else cnt += 2;
				}
			}
			for(int i=1;i<=n;i++)
			{
				mp[i].clear(); mp[i].shrink_to_fit();
			}
			printf("%d\n", cnt);
			continue;
		}
		int minn = __lg(xr - xl + 1);
		// printf("xl = %d, xr = %d, minn = %d\n", xl, xr, minn);
		int cur = 1;
		k0[1] = val[1] = k1[1] = 0;
		auto vnode = [&cur] { val[++cur] = 0; k0[cur] = k1[cur] = 0; return cur; };
		auto vins = [&](unsigned xrs)
		{
			int id = 1;
			for(int i=minn-1;i>=0;i--)
			{
				unsigned a = xrs & (1u << i);
				if(a) id = (k1[id] ? k1[id] : (k1[id] = vnode()));
				else id = (k0[id] ? k0[id] : (k0[id] = vnode()));
			}
			val[id] -= 1;
		};
		auto ins = [&](unsigned xrs, unsigned lim)
		{
			int id = 1;
			for(int i=minn-1;i>=0;i--)
			{
				unsigned a = xrs & (1u << i), b = lim & (1u << i);
				if(b == 0)
				{
					if(a) id = (k1[id] ? k1[id] : (k1[id] = vnode()));
					else id = (k0[id] ? k0[id] : (k0[id] = vnode()));
				}
				else
				{
					if(a) val[k1[id] ? k1[id] : (k1[id] = vnode())]--;
					else val[k0[id] ? k0[id] : (k0[id] = vnode())]--;
					if(!a) id = (k1[id] ? k1[id] : (k1[id] = vnode()));
					else id = (k0[id] ? k0[id] : (k0[id] = vnode()));
				}
			}
			val[id]--;
			// vins(xrs);
		};
		int qs = 0;
		for(const auto &[x, y] : vk)
		{
			// printf("raw: x = %d, y = %d\n", x, y);
			unsigned pk = (x & ~((1u << minn) - 1)) ^ xl;
			qs += 2;
			if(pk > y) continue;
			if((pk | ((1u << minn) - 1)) < y)
			{
				qs--;
				if(xl <= x && x <= xr)
				{
					// printf("add: == %d\n", pk);
					vins(x & ((1u << minn) - 1));
				}
				continue;
			}
			// printf("add: xor %d <= %d\n", pk, y & ((1u << minn) - 1));
			ins(x & ((1u << minn) - 1), y & ((1u << minn) - 1));
			if(xl <= x && x <= xr)
			{
				vins(x & ((1u << minn) - 1));
			}
		}
		auto dp = U([&](auto &&self, int id) -> int
		{
			// printf("node #%d: p0 = %d, p1 = %d, val = %d\n", id, k0[id], k1[id], val[id]);
			if(!k0[id] && !k1[id]) return val[id];
			if((!k0[id]) ^ (!k1[id])) return val[id] + self(self, k0[id] ^ k1[id]);
			return val[id] + min(self(self, k0[id]), self(self, k1[id]));
		});
		printf("%d\n", qs + dp(1));
		for(int i=1;i<=n;i++)
		{
			mp[i].clear(); mp[i].shrink_to_fit();
		}
	}
	return 0;
}
```


:::
