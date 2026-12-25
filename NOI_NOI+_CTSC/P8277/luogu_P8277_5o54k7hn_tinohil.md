### 前言
先推荐一下我的同学 Atserckcn 的这篇题解：<https://www.luogu.com.cn/article/vclfzt5g>，我的思路与其一致（欢迎先阅读以下他的文章再来看这篇）。但在敲代码时发现实现方法可以更加简单，在他的思路上，做个改进。
### 题目大意
从给定的一个排列中选出尽可能长的一个子序列，使其相邻元素的大小关系满足给定的要求。
### 思路
在这里我们把字符串的第 $a$ 个字符记为 $S_a$。状态设计 $f_{i}$，表示以 $p_i$ 作为子序列末项的最大答案（是选出的子序列长度减一）。考虑如何转移答案。此时有两种情况：
- 最后一项大小和前一项比是上升关系，那么答案可能从 $f_j(j<i,p_j < p_i,S_j = {\tt U})$ 得到转移。
- 最后一项大小和前一项比是下降关系，那么答案可能从 $f_j(j<i,p_j > p_i,S_j = {\tt D})$ 得到转移。

那么我们可以得到状态转移方程：
$$f_i = \max\left\{ f_j + 1 \mid j < i,\ \left( p_j < p_i \land S_{f_{j}+1} = \texttt{U} \right) \lor \left( p_j > p_i \land S_{f_{j}+1} = \texttt{D} \right) \right\}$$

于是现在我们的状态设计相较于 Atserckcn 可以减少一个状态维度，时间复杂度 $\Theta(n^2)$。

那么看看如何优化这个 DP。发现枚举 $j$ 十分费时。我们想到我们筛选出的 $j$ 都要满足 $p_j$ 在一定权值区间内，而且 $p_j$ 权值区间较小：$p_j \in \left[1, n \right]$。我们就想到可以用线段树或树状数组维护区间最大值。那么当然用树状数组啦，线段树还是太累人了。对于两者权值升降情况，我们各维护一个树状数组分别维护前缀最大值和后缀最大值。

- 对于第一种的值上升情况，第一个树状数组维护的区间 $\left[1, i \right]$ 内的是 $\max\{f_j | p_j \in [1,i] , S_{f_j + 1} = {\tt U}\}$。
- 同理，对于第二种的值上升情况，第二个树状数组维护的区间 $\left[i, n \right]$ 内的是 $\max\{f_j | p_j \in [i,n] , S_{f_j + 1} = {\tt D}\}$。

那么在计算 $f_i$ 的时候可以直接从两个树状数组中获得转移，求出答案。此时要根据 $S_{f_i + 1}$ 的值更新第一个或第二个树状数组的节点 $p_i$ 的值。于是此题就愉快地解决了：枚举 $i$ 和维护树状数组的总时间复杂度达到了 $\Theta(n \log n)$，可以通过。

::::info[代码]
```cpp
#include <bits/stdc++.h>
#define lowbit(NUM) (NUM & (-NUM))
using namespace std;
const int maxn = 3e5 + 5;
int n, p[maxn], tu[maxn], td[maxn], ans;
void update(int tree[], int idx, int tmp) {
	while(idx <= n) {
		tree[idx] = max(tree[idx], tmp);
		idx += lowbit(idx);
	}
}
int query(int tree[], int idx) {
	int tmp = 0;
	while(idx > 0) {
		tmp = max(tree[idx], tmp);
		idx -= lowbit(idx);
	}
	return tmp;
}
string s;
int main() {
	ios::sync_with_stdio(0);
	cin >> n;
	for(int i = 1; i <= n; ++i) cin >> p[i];
	cin >> s;
	for(int i = 1; i <= n; ++i) {
		int tmp = max(query(tu, p[i] - 1), query(td, n - p[i]));
		if(s[tmp] == 'U') update(tu, p[i], tmp + 1);
		else update(td, n - p[i] + 1, tmp + 1);
		ans = max(ans, tmp);
	}
	cout << ans;
	return 0;
}
```
::::
