题解好少，第一篇说的不清楚，第二篇退火（需要火，小孩子不能玩火，玩火尿床），第三个太长了不想看。

其实这题想明白并不多难，这篇题解清晰通俗的讲一个非常好实现的效率很高解法（我这种大常数选手都一发最优解）。从某神秘训练哪里学到的解法微调的，代码极短！

为了更方便描述下标，本题解大部分使用行内代码块而非 $\LaTeX$。

我们想办法实现一个函数，`int solve(vector<int> nodes)` 代表构造一个从返回值开始的，若电脑的位置为任何 `nodes` 的元素都可以被自己完虐的自动机。

这个函数我们要干什么呢？首先，我们创建一个节点，作为这个自动机的初始节点，我们这个节点出一个手势（后文称为 `c`），然后根据对方出的手势，这时将 `nodes` 划分为三类。这样我们的问题规模就能缩小。我们根据电脑的自动机，可以知道这三类点看到我们的手势之后转移到的位置 `go[0], go[1], go[2]`（`go[x]={computer_move[i if computer_choice[i]==x && i in nodes][c]}`），并让当前自己的三个转移分别指向 `solve(go[0]), solve(go[1]), solve(go[2])` 即可。

上面就是我们的大体思路了，具体来说一下实现：找出能胜出当前 `nodes` 中任意一个元素的手势（这里我为了更智能，找出了能胜最多的一个手势），我们出这个手势，根据这个手势和电脑的自动机，求出上文说的三个 `go`，依次`solve` 一下就是答案，最终的自己造的自动机节点数不超过 $215$，这是什么优化都没有加的。

至于怎么让建自动机的递归停下来，考虑记忆化一下就可以，搜到了自己的祖先就造一个环立马跳转回去。

为什么这个看起来是 $O(2^n)$ 的 DFS 复杂度是对的，考虑到如果 `nodes` 中的节点不等价（等价定义为我们 `solve` 的过程中永远无法分清其中的某一些节点，等价就相当于所用 `computer_choice[i in nodes]` 全部一样我们一直保证获胜，不需要考虑），我们一定可以在 $n-1$ 次对 `solve` 的调用内将 `nodes` 划分为至少两个更小的子集，于是可以在最多 $(n-1)\times(n-1)$ 次对 `solve` 的调用内将 `nodes` 分开为若干等价的子集。每一个等价的子集可以用最多 $n-1$ 次对 `solve` 的调用内建立一个吊打电脑的环，于是总点数最多 $(n-1)\times(2\times n-1)$。实际上这题数据上我的方法建立出来的点数最多 215 个。

代码非常短，码风优美，常数小，带注释：

```cpp
#include <bits/stdc++.h>
using namespace std;
using vi = vector<int>;
int n, cnt;
int botc[105]; // 同题解中 computer_choice
int bot[105][3]; // 同题解中 computer_move
int my_botc[50005];
int my_bot[50005][3];
map<vi, int> mem;
int solve(vi &nodes) { // 为了更更智能地找到能胜最多的手势，这里的 nodes 可重（相当于带权），去重的我没试。
	if (mem.count(nodes))
		return mem[nodes];
	int vote[3]{0, 0, 0};
	for (int i : nodes)
		vote[(botc[i] + 1) % 3]++; // 找到能胜最多的手势
	int now_node = ++cnt; // 自己的节点
	mem[nodes] = now_node; // 记忆化
	if (vote[0] >= vote[1] && vote[0] >= vote[2]) my_botc[now_node] = 0;
	if (vote[1] >= vote[0] && vote[1] >= vote[2]) my_botc[now_node] = 1;
	if (vote[2] >= vote[0] && vote[2] >= vote[1]) my_botc[now_node] = 2;
	vi go[3]; // 拆分 nodes 为三堆
	for (int i : nodes)
		go[botc[i]].push_back(bot[i][my_botc[now_node]]);
	for (int i = 0; i < 3; i++) {
		sort(go[i].begin(), go[i].end()); // 排序，记忆化的时候可以少几个节点，比如 [1,2,2] 和 [2,1,2] 就可以返回同一个自动机初始节点（实测没大用）
		if (go[i].size())
			my_bot[now_node][i] = solve(go[i]); // 如果 go 不为空，就 solve
		else
			my_bot[now_node][i] = now_node; // 否则，这个转移没大用，随便指一个倒霉蛋，就他自己比较优雅
	}
	return now_node;
}
signed main() {
	vi tot;
	map<char, int> c2i{{'R', 0}, {'P', 1}, {'S', 2}};
	cin >> n;
	char ch;
	for (int i = 1; i <= n; i++) {
		tot.push_back(i);
		cin >> ch >> bot[i][0] >> bot[i][1] >> bot[i][2];
		botc[i] = c2i[ch];
	}
	solve(tot);
	cout << cnt << endl;
	for (int i = 1; i <= cnt; i++) {
		cout << "RPS"[my_botc[i]] << " " << my_bot[i][0] << " " << my_bot[i][1] << " " << my_bot[i][2] << endl;
	}
	return cnt / 216; // 展示 cnt <= 215，嘻嘻
}
```
