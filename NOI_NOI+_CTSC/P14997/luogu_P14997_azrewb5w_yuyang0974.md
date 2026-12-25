:::info[杂谈]

闲来无事，逛逛洛谷。

好题好题。

:::

## 思路

首先，题意简化后就是：

> 有 $n$ 个点，$m$ 条边，给每条边定向，求每个点的入度出度差值的绝对值之和的最小值。

不妨设 $I_u$ 表示 $u$ 的入度，$O_u$ 表示 $u$ 的出度，写成式子就是最小化这个：

$$
\sum\limits_{u=1}^{n} \lvert I_u - O_u \rvert
$$

这个式子似乎不好下手，我们从图的性质找找突破口。

考虑所有点度数都为偶数的情况。这样，对于每一个连通块，必然存在一条欧拉回路。而欧拉回路满足每个点的出入次数相等，也就是相当于给边定向后，出度等于入度。

所以，对于所有点度数都为偶数的情况下，答案就是 $0$，定向结果方案就是欧拉回路的路径形状。

考虑含有奇度数的点的情况。考虑原图一条一条加边的过程，每次只有两个点的度数奇偶性发生改变。稍加讨论可以得出，奇度数的点的数量必然是偶数。

我们可以给两两奇度数的点匹配连边，此时转化成所有点度数都为偶数的情况。容易证明，每个奇度数的点只会贡献 $1$ 的答案。

所以，答案就是奇度数的点的数量，而方案在加边后跑欧拉回路容易得到。

时间复杂度线性，完全可以接受。

## 代码

下面给出代码示例。

请注意，直接交该代码不能通过。该代码仅保留程序主体部分，并且删去、改动了不影响可读性的部分。请勿尝试通过交题解代码的方式 AC 此题！

:::success[code]
```cpp
struct Line {
	int u, v;
	Line(int _u = 0, int _v = 0) : u(_u), v(_v) {}
} line[maxm];
int de[maxn];

struct Edge {
	int nex, v;
	Edge(int _nex = -1, int _v = 0) : nex(_nex), v(_v) {}
} edge[(maxm << 1) + (maxn << 1)];
int head[maxn], cnt;
int vis_edge[(maxm << 1) + (maxn << 1)];
void init() {
	cnt = 0;
	for(int i = 1; i <= n; i ++) head[i] = -1;
}
void add(int u, int v) {
	edge[cnt] = Edge(head[u], v);
	head[u] = cnt ++;
}
void Add(int u, int v) {
	add(u, v);
	add(v, u);
}

int vis_poi[maxn];
void dfs(int u) {
	vis_poi[u] = 1;
	for(int i = head[u]; ~i; i = head[u]) {
		head[u] = edge[i].nex;
		if(!vis_edge[i] && !vis_edge[i ^ 1]) {
			vis_edge[i] = 1;
			dfs(edge[i].v);
		}
	}
}

int mian() {
    read(n, m); // 点数，边数
	for(int i = 1; i <= m; i ++) { // 处理边
		line[i].In();
		de[line[i].u] ++;
		de[line[i].v] ++;
	}
	int ans = 0;
	for(int i = 1; i <= n; i ++) ans += de[i] & 1; // 统计奇点个数
	write(ans); _n; // 输出奇点个数
	init();
	for(int i = 1; i <= m; i ++) Add(line[i].u, line[i].v); // 建图
	for(int i = 1, las = 0; i <= n; i ++) { // 补边，使图上任意一点度数均为偶数，以求解欧拉回路
		if(de[i] & 1) {
			if(las) {
				Add(las, i);
				las = 0;
			}
			else las = i;
		}
	}
	for(int i = 1; i <= n; i ++) { // 求欧拉回路
		if(!vis_poi[i]) {
			dfs(i);
		}
	}
	for(int i = 1, t1 = 0, t2 = 1; i <= m; i ++, t1 += 2, t2 += 2) { // 输出欧拉回路的定向结果
		if(vis_edge[t1]) write(line[i].u, ' ', line[i].v, '\n');
		else write(line[i].v, ' ', line[i].u, '\n');
	}
	return (1 + 1 - 4 + 5 + 1 - 4); // 114514 1919810
}
```
:::
