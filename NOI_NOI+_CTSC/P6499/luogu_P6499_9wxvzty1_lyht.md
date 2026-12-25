[题目传送门](https://www.luogu.com.cn/problem/P6499)

听说赛前发题解能 rp++！

致敬传奇乱搞王！

# Problem

每次 Daniel 堵住一个点，然后 Stjepan 走一步（走到相邻的点），不能往回走，问存不存在一种**堵**的**既定**策略，可以使 Stjepan 无论怎么走都走不了 $k$ 步。

# Solution

注意这里是**既定**策略，就是 Daniel 不知道 Stjepan 会怎么走，不能走一步看一步，而是开始前就要计划好怎么堵。Stjepan 无论怎么走，都只能用这一种方法堵。

我们称一种既定策略可以使 Daniel 赢，则这是一个胜利策略。

那么题目就转化为有没有必胜策略。

首先可以发现，如果 Stjepan 从某条路径一直走下去都到走不了 $k$ 次，那他显然不会走，可以删掉这条路径。

如果已经走了 $k$ 步，则 Stjepan 已经赢了，Daniel 输了，则这不是胜利策略。所以深度大于 $k$ 的也可以删掉。

举个例子，树长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/t50f5zfu.png)

长的很抽象~~像个人~~。

整理一下：

![](https://cdn.luogu.com.cn/upload/image_hosting/4o9qbyjz.png)

~~更像人了。~~

然后如果 $k=2$。

按上面的删法，删掉节点 $4$，$7$，$10$，$11$。

![](https://cdn.luogu.com.cn/upload/image_hosting/75985m1u.png)

这种方法可以删掉很多点。

然后你会发现必胜策略很多！

必胜策略很多，那么随机到必胜策略的概率就很大！

然后就用随机化过掉了！

# Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, k;
vector<int> e[514], g[514];
mt19937 rnd(time(0));

inline static int build(int u, int fa, int d) {
	if (d == k) return 1;
	for (auto v : e[u]) if (v ^ fa) {
		if (build(v, u, d + 1)) g[u].push_back(v);
	}
	return g[u].size();
}

inline void lyht() {
	vector<int> v, c;
	for (int u : g[1]) v.push_back(u);
	if (v.empty()) {
		puts("DA");
		exit(0);
	}
	for (int i = 1; i <= k; ++i) {
		v.erase(v.begin() + rnd() % v.size());
		if (v.empty()) {
			puts("DA");
			exit(0);
		}
		c = {};
		for (int u : v) for (int v : g[u]) c.push_back(v);
		v = c;
	}
}

int main()  {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> k;
	for (int i = 1, u, v; i < n; ++i) {
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	build(1, -1, 0);
	while (1. * clock() / CLOCKS_PER_SEC < 0.99) lyht();
	return puts("NE"), 0;
}
```

最后用了卡时，但改成 `for (int i = 1; i <= 400; ++i) lyht();` 也可以过。

主要是必胜策略特别多，随到的概率也特别大。

最优解第一页。
