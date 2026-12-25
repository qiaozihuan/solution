看起来别的题解都没有给证明，甚至连感性证明都没有，坏坏。

## 做法

把铁道看成流，花费是 $t$，流量是 $l$，跑最小费用最大流。把每一次跑出的流记录下来，这显然是花费递增的（费用流的凸性不证了）。每个增广路的花费和流量记为 $cost_i$ 和 $flow_i$。

若总时间是 $T$，则能传送的人数是 $\sum\limits_{cost_i\le T}flow_i\times(T-cost_i+1)$。

跑 Dinic 求出 $cost_i$ 和 $flow_i$ 枚举一遍即可，不想动脑子就直接二分 $T$ 计算人数。

## 感性证明

先把 Dinic 改成 EK，且每次只增广一个 $1$ 的流量，这是对乘客的至高尊重，这样我只需要说明单流的情况。推广到 Dinic 感性理解肯定是对的。

流量守恒一定不比不守恒劣，这个是显然的，不守恒的点进行退流直到源点，发现时间不变。

我们钦定好一个 $T$ 之后，$cost_i\le T$ 的最大的 $i$ 称为 $m$，则 $1\dots m$ 的流投入使用。$cost$ 计算过程中减去了退流的边的边权，$cost_m\le T$ 怎么就能说明第 $m$ 调增广路增广后所有流的花费都小于等于 $T$？下面我来说明一下这为什么是对的。

假设增广完 $m-1$ 条增广路了，现在有争议的地方就是第 $m$ 条增广路有退流时若 $cost_m\le T$ 则增广完这条路还能保证每个流的花费小于等于 $T$。先考虑只退流一段曾经的流。

后文的所有边均可推广到一个路径。一个边 $a\rightarrow b$ 的长度我们用 $[ab]$ 表示。也就是曾经有 $a\rightarrow b\rightarrow c\rightarrow d$ 这样的流，我们进行了 $a\rightarrow c\rightarrow b\rightarrow d$，同时 $[ac]-[bc]+[bd]\le T$，我们需要说明 $[ac]+[cd]\le T$ 和 $[ab]+[bd]\le T$。

观察发现，这是费用流，每次增广最便宜的路，因此我们还有额外限制条件 $[ac]\ge[ab]+[bc]$，否则在这一步前就不会流 $a\rightarrow b\rightarrow c$ 而会流 $a\rightarrow c$ 了。同理，$[bd]\ge[bc]+[cd]$。我们把一值条件加加减减就证毕了。

之后还得证明若准备新加的 $cost_m>T$，那么增广完后必定存在一个流的花费大于 $T$，这一部分和上面类似。

之后就证完了。

## 实现

注意要开 `__int128`，出题人开 $10^{18}$ 的数据范围可以在计算过程中卡调 `long long`。

核心代码。

```cpp
int n, m, p;
flow::mcf_graph<int, int> g(100005);
signed main() {
	cin >> n >> m >> p;
	for (int i = 1, u, v, w, c; i <= m; i++) {
		cin >> u >> v >> c >> w;
		g.add_edge(u, v, c, w);
	}
	vpii s = g.slope(1, n);
	if (p && s.empty()) {
		cout << -1;
		return 0;
	}
	for (pii &i : s) {
		swap(i.first, i.second);
	}
	__int128 l = 0, r = 2 * INF;
	while (l < r) {
		__int128 t = (l + r) / 2;
		__int128 k = 0;
		for (pii i : s) {
			if (i.first <= t) {
				k += (__int128)i.second * (t - i.first + 1);
			}
		}
		if (k >= p) {
			r = t;
		} else {
			l = t + 1;
		}
	}
	cout << (ll)l;
	return 0;
}
```
