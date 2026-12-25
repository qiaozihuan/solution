非常有趣一个题目，但是感觉其他题解说得并不细致，来整理一下思路。

$s$ 为源点，$t$ 为汇点，考虑建立一个最小割模型，后文 $S$ 和 $T$ 分别代表包含源点和汇点的割。

我是看题解直到这个模型的建立方法的，因此无法描述建模思路。这里直接说建模方法：

$\forall\ 1\le i\le n$ 建立 $s\rightarrow i$，容量为 $\sum\limits_{j=1}^nE_{i,j}$。\
$\forall\ 1\le i,j\le n$ 建立 $i\rightarrow j$，容量为 $E_{i,j}\times2$。\
$\forall\ 1\le i\le n$ 建立 $i\rightarrow t$，容量为 $A_i$。

最后答案为 $\sum\limits_{i=1}^n\sum\limits_{j=1}^nE_{i,j}$ 减最小割。这篇题解将细致地解释这个建模的正确性。

为了更生动地写出我们的资本家策略，以下题解使用“老子”（东周道家代表人物）代替“小 L”。

对于两个人 $i$ 与 $j$：\
两个人都给老子干活——两倍合作贡献。\
两个人都不给老子干活——零倍合作贡献。\
一个人给老子干活，另一个不干——负一倍合作贡献。

老子肯定希望获得全部合作贡献并且不发任何工资，这样算下来，老子的初始收益为 $\sum\limits_{i=1}^n\sum\limits_{j=1}^nE_{i,j}$。我们跑上面的最小割，最小割 $S$ 集中的人为选，考虑这个最小割干了什么。

选了的节点（也就是 $i\in S$）必定存在割边 $i\rightarrow t$，为割掉工资，否则必定不发工资，工资处理好了。

接下来考虑人间贡献：\
$i$ 选 $j$ 选，无不合作的浪费，也就是上面计算的 $\sum\limits_{i=1}^n\sum\limits_{j=1}^nE_{i,j}$ 中不需要扣掉价值；\
$i$ 选 $j$ 不选，$i\rightarrow j$ 割掉两倍 $E_{i,j}$，$s\rightarrow j$ 的割边中 $E_{j,i}$ 那一项为割掉第三倍，于是正二恰好被削成了负一；\
$i$ 不选 $j$ 不选，$s\rightarrow i$ 和 $s\rightarrow j$ 这两条割边中 $E_{j,i}$ 那两项组成了两倍的消耗，正二恰好被削成了零。

证毕。神仙题！

```cpp
flow::mf_graph<int> G(1003, 1001000);
int n, m, s, t;
long long tot_sum, sum;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	s = n + 1;
	t = n + 2;
	for (int i = 1, A; i <= n; i++) {
		cin >> A;
		G.add_edge(i, t, A);
	}
	for (int i = 1; i <= n; i++) {
		sum = 0;
		for (int j = 1, E; j <= n; j++) {
			cin >> E;
			if (i != j) {
				G.add_edge(i, j, E << 1);
			}
			sum += E;
		}
		G.add_edge(s, i, sum);
		tot_sum += sum;
	}
	cout << tot_sum - G.max_flow(s, t) << endl;
	return 0;
}
```
