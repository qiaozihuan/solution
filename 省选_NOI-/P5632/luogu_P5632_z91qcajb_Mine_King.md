## 问题描述

给你一张有边权的连通无向图 $G = (V, E)$，定义这张图上的一组割 $C \subseteq E$ 满足删去 $E$ 中的边后 $G$ 不连通。求割的边权和的最小值。

## Stoer-Wagner 算法

该算法基于一个基本事实：对于任意两点 $s, t$，一组割要么把它们分到不同的连通块中，要么把它们分到同一连通块中。

该算法的核心思想是每次选出两个点 $s, t$，求出这两个点之间的最小割，然后把这两个点合并起来（点合并，对于连接的边取并集，连向相同的边权值相加）继续做直到只剩一个点。

考虑通过一些特殊的选 $s, t$ 的方法使得这两个点的最小割可以快速求出来。

设当前的图为 $G' = (V', E')$，维护一个点集 $A$，初始时为 $\varnothing$。

定义 $d(u, v)$ 为 $u, v$ 之间边的权值，若没有这条边则 $d(u, v) = 0$。  
对于一个点 $u \notin A$，定义 $w(u) = \sum _ {v \in A} d(u, v)$。

每次选择 $w$ 最大的点 $u$，将其加入 $A$，设最后加入的点为 $t$，倒数第二个加入的点为 $s$，则 $w(t)$ 为 $s, t$ 的最小割的大小。

这个被称为 MinimumCutPhase。

那为啥这个是对的啊？

我们定义一个点 $v$ 在割 $C$ 中是 Active 的当且仅当在 $v$ 前最后一个加入到 $A$ 中的点 $u$ 与 $v$ 在割 $C$ 中不属于同一个连通块。  
定义 $A _ v$ 为 $v$ 刚要加入前的 $A$，$C _ S$ 为 $C$ 在点集 $S$ 中的割的大小。

> 引理：对于任意一个割 $C$ 和任意一个 Active 的点 $u$，$w(u) \le C _ {A _ u \cup \{u\}}$。

考虑归纳证明：对于第一个 Active 的点 $u$，显然 $w(u) = C _ {A _ u \cup \{u\}}$。  
对于一个 Active 的点 $u$ 和其之后第一个 Active 的点 $v$，将 $w(v)$ 的贡献拆开：

$$
w(v) = \sum\limits _ {a \in A _ u} d(v, a) + \sum\limits _ {a \in A _ v \setminus A _ u} d(v, a)
$$

对于前半部分： $\sum _ {a \in A _ u} d(v, a) \le w(u) \le C _ {A _ u \cup \{u\}}$，对于后半部分：$\sum _ {a \in A _ v \setminus A _ u} d(v, a) = C _ {(A _ v \cup \{v\}) \setminus A _ u}$。

所以 $w(v) \le C _ {A _ u \cup \{u\}} + C _ {(A _ v \cup \{v\}) \setminus A _ u} \le C _ {A _ v \cup \{v\}}$，引理得证。

因此对于任意一个将 $s, t$ 分开的割 $C$，$t$ 都是 Active 的，所以 $w(t) \le C$，并且将 $t$ 单独割开是一个合法的割且能取到等号，因此 $w(t)$ 即为割开 $s, t$ 的最小割。

时间复杂度是 $O(|V| ^ 3)$，可以使用斐波那契堆优化到 $O(|V||E| + |V| ^ 2 \log |V|)$，但是常数巨大且写起来麻烦，实用价值偏低，故这里不再展开。

以下是一个 $O(|V| ^ 3)$ 的实现：

```cpp
int n, m, g[605][605], vis1[605], vis2[605];
long long w[605];

long long Stoer_Wagner() {
	long long ans = 0x3f3f3f3f3f3f3f3f;
	for (int i = 1; i < n; i++) {
		int s = 0, t = 0;
		memset(vis2, 0, sizeof(vis2));
		memset(w, 0, sizeof(w));
		for (int j = 1; j <= n - i + 1; j++) {
			int now = 0;
			for (int k = 1; k <= n; k++)
				if (!vis1[k] && !vis2[k] && w[k] >= w[now]) now = k;
			s = t, t = now;
			vis2[now] = 1;
			for (int k = 1; k <= n; k++) w[k] += g[k][now];
		}
		ans = min(ans, w[t]);
		vis1[t] = 1;
		for (int j = 1; j <= n; j++)
			if (j != s) g[s][j] += g[t][j], g[j][s] += g[j][t];
	}
	return ans;
}
```

参考：<https://www.cnblogs.com/oyking/p/7339153.html>
