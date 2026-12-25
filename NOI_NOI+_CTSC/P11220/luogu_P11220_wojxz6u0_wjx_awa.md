讲一下思路吧，忘了圆方树咋写的来着。

为什么大佬说“如果你去发掘特殊性质的话你就已经输了”。

不难发现这个总是具有对称性的，也就是如果 $a_i = x$ 后面可以是 $a_{i + 1} = y$，那么显然 $y$ 后面也可以是 $x$。

所以我们把这种关系建出来，最后形成了一个图，不难发现，这个图的度数是在 $n$ 的大小内。

然后一个合法序列 $b$ 并且 $b_1 = x,b_{|b|} = y$ 的序列可以看作在这个图上，起点为 $x$，终点为 $y$ 的一条路径。

那么最后题意就转化成了

> 给定一个序列的起点 $z$，然后求有多少个有序点对 $x,y$ 使得总存在一条起点为 $z$ 的路径，满足 $x \to y$ 的所有路径总是**恰好**经过这条路径一个点。

那么我们假设恰好经过的这一个点为 $w$，那么对于所有的路径这个 $w$ 应该总是同一个点。这样我们从 $z$ 开始的路径直接走到 $w$ 即可。

这里的 $w$ 必须要求是一个点，是因为如果在环上面的话，那么就有多种路径，这样就不一定满足恰好经过一个点了，有可能是 $0$ 个或者多个。

那也就是这个 $w$ 我们必须选择是一个割点。

那我们考虑在这个 $w$ 上面计数，因为 $w$ 的关联是最大的。

我们思考如果定下来了 $w$，$x,y,z$ 的方向如何。

一个显然的结论就是 $x,y,z$ 必须在不同的子树内（包括父亲节点方向的子树），因为如果在一个相同的子树内，那么就不会满足恰好经过一个节点。

因为假设 $x,y$、$x,z$ 或 $y,z$ 在同一个子树内，那么它们的重复路径一定会有 $\operatorname{lca}(x,y)$、$\operatorname{lca}(x,z)$ 或 $\operatorname{lca}(y,z)$ 到 $w$ 的这部分，所以说一定不能在同一个子树内。

当然这里可以与节点 $w$ 重合。

好的，现在我们知道了它们三个必须要在不同的子树内，现在该如何统计答案后，将这个答案累积到对应的 $z$ 中呢？

这里我们考虑一个其它的问题：

> 如果有三个箱子，里面分别有 $A,B,C$ 个小球，现在需要选出来两个小球，并且来自不同的箱子里的方案数。
>
> 一种方法是 $AB + AC + BC$，但是如果我们真的要这么计数一定是 $n^2$ 的（这里是放在程序中去枚举，$n$ 是箱子个数）。
>
> 但是我们注意到另外一个公式：$(A + B + C)^2 = A^2 + B^2 + C^2 + 2(AB + AC + BC)$。
>
> 这里面的公式恰好有我们想要的 $AB + BC + AC$ 项。
>
> 通过移项得到 $AB + BC + AC = \frac{(A + B + C)^2 - A^2 - B^2 - C^2}{2}$
>
> 我们再一次发现这个好像是通用的，也就是如果有 $n$ 个箱子，每个箱子的大小分别为 $s_1,s_2,\dots,s_n$。
>
> 那么我们所求的 $\sum_{i = 1}^{n} \sum_{j = i + 1}^{n} a_i a_j$
>
> 可以等价的换为 $\displaystyle\frac{(\sum_{i = 1}^{n}a_i)^2 - \sum_{i = 1}^n a_i^2}{2}$
>
> 其实这个说白了就是和的平方减去平方和再除以 $2$。
>
> 证明是简单的，化开式子和的平方即可。

那我们来分别讨论 $z$ 相对于 $w$ 的位置。

这里定义总结点数为 $n$，子树内和为 $s_1$，平方和为 $s_2$。

1. 当 $z$ 在 $w$ 的父亲方向子树中
   - 那么我们已经确定了 $z$，也就是在 $w$ 各个儿子的子树看作箱子，那么答案也就是 $\dfrac{s_1^2 - s_2}{2}$，对 $w$ 父亲范围内的所有节点做加法。
2. 当 $z$ 和 $w$ 重合时
   - 这个时候 $x,y$ 可以选的范围就是以 $w$ 为根，各个儿子的子树内就行，只需要满足不在重复子树内就行。
   - 那这个时候答案的贡献就是 $\dfrac{(n - 1)^2 - \big(s_2 + (n - s_1 - 1)^2\big)}{2}$。
   - 这个时候直接将答案累积到 $w$ 就行。
3. 当 $z$ 在 $w$ 的子树内时
   - 我们枚举 $z$ 所处的子树根节点 $p$，假设其子树大小为 $S$。
   - 那么这个时候还需要统计父亲节点的子树，所以这个时候我们令 $s_1 \leftarrow n - 1$，$s_2 \leftarrow s_2 + (n - s_1 - 1)^2$。
   - 然后我们在计算的时候同理，减去子树 $y$ 的贡献。
   - 后面根据同一个公式计算即可。

这个时候有一个问题在于统计答案的时候怎么算。

我们把整棵树拍成一个序列，顺序为 $\text{dfs}$ 序，那么我们就可以轻易地使用树上差分加子树了。

然后总的时间复杂度为 $O(n)$ 的。

但是注意在写代码的时候节点编号是 $0 \sim n$ 的，所以总节点数是 $n + 1$ 的，码的时候再想想。

:::success[]
我不想写/ll。

但是教练让补/ll。

于是重新学一遍圆方树。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 600005;
int n,w;
vector <int> g[N],t[N];
int ZQ[N],zq[N],DFN,stk[N],top,cnt;
int bel[N];

void Tarjan(int now,int fa){
	ZQ[now] = zq[now] = ++DFN;
	stk[++top] = now;
	for (auto v : g[now]){
		if (!ZQ[v]){
			Tarjan(v,now);
            zq[now] = min(zq[now],zq[v]);
			if (zq[v] >= ZQ[now]){
				++cnt;
				int x = 0;
				do{
					x = stk[top--];
					bel[x] = cnt;
					t[cnt + n].emplace_back(x);
					t[x].emplace_back(cnt + n);
				} while (x != v);
				t[cnt + n].emplace_back(now);
				t[now].emplace_back(cnt + n);
			}
		} else
			zq[now] = min(zq[now],ZQ[v]);
	}
}

int fa[N],sum[N],sz[N],dfn[N],pdf[N];

void dfs1(int now,int fat){
	fa[now] = fat;
	pdf[dfn[now] = ++DFN] = now;
	sum[now] = (now <= n); sz[now] = 1;
	for (auto v : t[now]) if (v != fat){
		dfs1(v,now);
		sum[now] += sum[v];
		sz[now] += sz[v];
	}
}

long long ans[N],pre[N];

void dfs2(int now){
	int y,z;
	long long s1 = 0,s2 = 0;
	for (auto v : t[now]) if (v != fa[now])
		dfs2(v);
	if (now > n)
		return ;
	for (auto v : t[now]) if (v != fa[now])
		s1 += 1ll * sum[v],
		s2 += 1ll * sum[v] * sum[v];
	long long w = (s1 + 1ll) * (s1 + 1ll) - (s2 + 1ll);
	w >>= 1;
	pre[1] += w; pre[dfn[now]] -= w;
	pre[dfn[now] + sz[now]] += w;
	// ok to fa
	s2 += 1ll * (n - s1) * (n - s1); ++s2;
	// 这里把 now 和 父亲方向子树 加进去
	ans[now] += ((n + 1ll) * (n + 1ll) - s2) >> 1;
	// 这里判根节点自己的
	for (auto v : t[now]) if (v != fa[now]){
		w = (n + 1ll - sum[v]) * (n + 1ll - sum[v]);
		w -= (s2 - 1ll * sum[v] * sum[v]);
		w >>= 1;
		pre[dfn[v]] += w;
		pre[dfn[v] + sz[v]] -= w;
	} 
}

signed main(){
	cin >> n >> w;
	vector <int> lg3(n + 5,0),pw3(15,1);
	for (int i = 3;i <= n;++i)
		lg3[i] = lg3[i / 3] + 1;
	for (int i = 1;i <= 12;++i)
		pw3[i] = pw3[i - 1] * 3;
	for (int i = 0;i <= n;++i){
//		cout << i << '\n';
		g[i].emplace_back(i / 3);
		g[i / 3].emplace_back(i);
//		cout << i << '\n';
		if (i % 3 && i <= w){
			int x = i / 3 + (i % 3) * pw3[lg3[i]];
//			cout << i << ' ' << x << '\n';
			if (x >= 0 && x <= n && i != x)
				g[i].emplace_back(x),
				g[x].emplace_back(i);
		}
	}
	Tarjan(0,-1);
//	return 0;
	DFN = 0; dfs1(0,-1); dfs2(0);
	for (int i = 1;i <= DFN;++i)
		pre[i] += pre[i - 1];
	for (int i = 1;i <= DFN;++i){
		int x = pdf[i];
		if (x <= n)
			ans[x] += pre[i];
	}
	for (int i = 0;i <= n;++i)
		cout << ans[i] * 2ll << '\n';
}
```
:::
