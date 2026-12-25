首先我们注意到历史上出现的所有边一定构成一个森林，而每条边的存活时间都是一个区间。同时，两个点能够连通的时间就是两个点的路径上所有边的存活时间的交，所以也一定是个区间（如果不是滚木的话）。

我们考虑能不能启发式合并/分裂。

::::info[此处启发式合并/分裂的定义&时间复杂度证明]

这里的启发式合并/分裂指的是，对于每次合并/分裂两端的树，我们将其连通/取消连通的同时遍历较小的树以更新一些信息。

这样做的条件是，历史上出现的所有边构成一棵森林，并且每条边的存活时间是个区间。正是这个题目的条件。

我们考虑所有操作。我们不妨重排所有操作，使得我们先加入所有边，然后删除所有边。容易发现这样的总遍历点数必然不优于原顺序（当然，同种操作的顺序不改变）。

然后，所有删边操作其实相当于所有加边操作，只是时光倒流了而已。那我们只需要算加边。

那我们发现，这个东西实际上就是一个 link by size 的并查集的点的深度之和。这是因为，我们每次要遍历较小的树，也就相当于把较小的树中的所有点的深度增加 $1$，也就相当于把较小的树的树根连到较大的树的树根上，成为后者的子节点。这不就是并查集吗。

我们知道 link by size 并查集的高度是 $O(\log n)$ 的，所以总深度最多就是 $O(n\log n)$，所以总遍历的点数还是 $O(n\log n)$。

:::info[为什么 link by size 并查集的高度是 $O(\log n)$]

具体地，我们要证明 link by size 的并查集的高度 $\le \log_2 n$。其中“高度”代表最长的祖先链的长度，也就是说只有一个点的树的高度为 $0$。

我们考虑数学归纳法。一个大小为 $n$ 的树不可能凭空出现，必须是两棵树合并而来。我们考虑其中一棵是 $x$，另一棵是 $n-x$。我们设 $f(n)$ 为大小为 $n$ 的树（并查集）的最大高度。

那么我们就有递推关系：

$$ f(n)=\max_{1\le x\le\frac{n}{2}} \max(f(x)+1,f(n-x)) $$

显然这个就是

$$ f(n)=\max_{1\le x< n} f(x)+\left[x\le \dfrac{n}{2}\right]$$

显然 $f$ 是单调不降的（我们代入 $x=n-1$ 得到），于是我们得到：

$$ f(n)=\max\left(f\left(\left\lfloor\dfrac{n}{2}\right\rfloor\right)+1,f(n-1)\right) $$

我们数学归纳法证一下 $f(n)=\log_2 n$ 就做完了。$\square$

:::

::::

显然是可行的。

我们先考虑每次询问 $t=0$ 的情况。那么十分简单，由于两个点连通的时刻必定是个区间，我们只需要在开头处统计即可。那么，我们每次连边的时候将答案加上两边点数之积，删边的时候减去即可。

那么现在考虑任意的 $t$。注意到我们可以拆成两部分考虑：在时刻 $s-t$ 就连通的点对和后面新连上的点对。至于后面不连通的点对，我们不需要去除。那么我们考虑两次修改操作的变化量 $\Delta_i$ 为 $G_i$ 和 $G_{i-1}$ 的答案之差，我们只需要求 $G_{s-t}+\displaystyle\sum_{i=s-t+1}^s \max(0,\Delta_i)$ 即可。后面那一堆可以前缀和求。

时间复杂度 $O(q+n\log n)$，做完了。当然如果你用 `set` 存边那就会多一个 $\log$。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/284871819)。

```cpp
#include <set>
#include <stack>
#include <cstdio>
#include <unordered_set>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

long long pdl[1500005];
unordered_set<unsigned> web[500005];
unsigned id[500005];
long long rsz[500005], val[1500005];

int main()
{
	unsigned e;
	scanf("%d", &e);
	unsigned long long lstans = 0;
	unsigned n, q;
	scanf("%d%d", &n, &q);
	unordered_set<unsigned> us;
	for(unsigned i=1;i<=n;i++)
	{
		id[i] = i;
		rsz[i] = 1;
	}
	for(unsigned i=1;i<=q;i++)
	{
		unsigned op;
		long long x, y, t;
		scanf("%d", &op);
		if(op == 1)
		{
			scanf("%lld%lld", &x, &y);
			if(e)
			{
				x ^= lstans;
				y ^= lstans;
			}
			pdl[i] = pdl[i-1] + 1ll * rsz[id[x]] * rsz[id[y]];
			val[i] = val[i-1] + 1ll * rsz[id[x]] * rsz[id[y]];
			// printf("val[%d] = %lld\n", i, val[i]);
			if(rsz[id[x]] <= rsz[id[y]])
			{
				us.insert(id[x]);
				rsz[id[y]] += rsz[id[x]];
				U([&](auto &&self, unsigned u, unsigned fa) -> void { for(unsigned v : web[u]) if(v != fa) self(self, v, u); id[u] = id[y]; })((unsigned)x, 0);
			}
			else
			{
				us.insert(id[y]);
				rsz[id[x]] += rsz[id[y]];
				U([&](auto &&self, unsigned u, unsigned fa) -> void { for(unsigned v : web[u]) if(v != fa) self(self, v, u); id[u] = id[x]; })((unsigned)y, 0);
			}
			web[x].insert((unsigned)y);
			web[y].insert((unsigned)x);
		}
		else if(op == 2)
		{
			scanf("%lld%lld", &x, &y);
			if(e)
			{
				x ^= lstans;
				y ^= lstans;
			}
			// 看看启发式分裂的新写法——dfs
			unsigned a = [](unsigned u, unsigned v)
			{
				class node
				{
				public:
					unsigned u, fa;
					unordered_set<unsigned>::iterator edge;
				};
				stack<node> stk1, stk2;
				stk1.push({u, v, web[u].begin()});
				stk2.push({v, u, web[v].begin()});
				while(!stk1.empty() && !stk2.empty())
				{
					// expand 1
					while(!stk1.empty())
					{
						auto &[ux, ufa, ue] = stk1.top();
						if(ue == web[ux].end())
						{
							stk1.pop();
							continue;
						}
						if(*ue == ufa)
						{
							if(++ue == web[ux].end())
							{
								stk1.pop();
								continue;
							}
						}
						stk1.push({*ue, ux, web[*ue].begin()});
						ue++;
						break;
					}
					while(!stk2.empty())
					{
						auto &[vx, vfa, ve] = stk2.top();
						if(ve == web[vx].end())
						{
							stk2.pop();
							continue;
						}
						if(*ve == vfa)
						{
							if(++ve == web[vx].end())
							{
								stk2.pop();
								continue;
							} // 顺带一提，这份代码是天天和我睡在一张床上的 @SClan_Official (Luogu 911054) 写的。
						}
						stk2.push({*ve, vx, web[*ve].begin()});
						ve++;
						break;
					}
				}
				if(stk1.empty()) return u;
				else return v;
			}((unsigned)x, (unsigned)y);
			unsigned b = unsigned(x ^ y ^ a);
			web[a].erase(b); web[b].erase(a);
			unsigned nid = *us.begin(); us.erase(us.begin());
			rsz[nid] = 0;
			U([&](auto &&self, unsigned u, unsigned fa) -> void { rsz[id[u] = nid]++; for(unsigned v : web[u]) if(v != fa) self(self, v, u); })(a, 0);
			rsz[id[b]] -= rsz[nid];
			pdl[i] = pdl[i-1];
			val[i] = val[i-1] - 1ll * rsz[id[a]] * rsz[id[b]];
			// printf("rsz[id[%d]] = %lld, rsz[id[%d]] = %lld\n", a, rsz[id[a]], b, rsz[id[b]]);
		}
		else
		{
			scanf("%lld", &t);
			if(e) t ^= lstans;
			val[i] = val[i-1]; pdl[i] = pdl[i-1];
			printf("%lld\n", lstans = val[i - t] + pdl[i] - pdl[i - t]);
		}
	}
	return 0;
}
// 嘿嘿嘿
```

:::
