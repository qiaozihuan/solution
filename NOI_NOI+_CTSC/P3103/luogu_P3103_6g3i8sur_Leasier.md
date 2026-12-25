~~感觉现有题解都好抽象啊 /ng~~

------------

考虑按照初始位置即编号从大到小处理，显然只有编号大于当前的奶牛会对其产生限制。

考虑逐条画出 $n$ 条由斜率为 $1$ 和水平的线段组成的折线，其中第 $i$ 条表示奶牛 $i$ 在放好行李前的每个 $t$ 时刻所在位置。

考虑现在加入折线 $i$，则此前每条折线 $j$ 的限制即为：

- 设其终于 $(x, y)$，则奶牛 $i$ 在 $x + 1$ 时刻才能到达 $y$。

或者说，折线 $i$ 的纵坐标到达 $s_i$ 的时间被限制为：

- $s_i + (n - i)$。
- $\forall x \leq s_i$，$(s_i - y) + (x + 1)$。

于是 $i$ 的答案为上述两者的最大值加上 $t_i$。

当我们加入折线 $i$ 之后，考虑其被此前折线“卡住”的每个拐点 $(x, y)$，则一个新的限制为 $(x, y - 1)$。它显然强于原限制。

又注意到对于当前折线左上方的拐点，其此后始终不优于被上述拐点，于是我们每次把 $y \leq s_i$ 的限制的 $y$ 加 $1$，再加入折线 $i$ 的限制即可。

平衡树维护即可。时间复杂度为 $O(n \log n)$。

代码：
```cpp
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

typedef struct {
	int ls;
	int rs;
	int add;
	int pos;
	int val;
	int max;
	int heap;
} Node;

int root = 0;
int s[200007], t[200007], tm[200007];
Node tree[200007];

inline void push_add(int x, int k){
	if (x == 0) return;
	tree[x].add += k;
	tree[x].pos -= k;
	tree[x].val += k;
	tree[x].max += k;
}

inline void pushdown(int x){
	if (tree[x].add != 0){
		push_add(tree[x].ls, tree[x].add);
		push_add(tree[x].rs, tree[x].add);
		tree[x].add = 0;
	}
}

inline int max(int a, int b){
	return a > b ? a : b;
}

inline void update(int x){
	tree[x].max = max(tree[tree[x].ls].max, max(tree[tree[x].rs].max, tree[x].val));
}

void split(int x, int &y, int &z, int k){
	if (x == 0){
		y = z = 0;
		return;
	}
	pushdown(x);
	if (tree[x].pos <= k){
		y = x;
		split(tree[x].rs, tree[x].rs, z, k);
	} else {
		z = x;
		split(tree[x].ls, y, tree[x].ls, k);
	}
	update(x);
}

int merge(int x, int y){
	if (x == 0) return y;
	if (y == 0) return x;
	pushdown(x);
	pushdown(y);
	if (tree[x].heap < tree[y].heap){
		tree[x].rs = merge(tree[x].rs, y);
		update(x);
		return x;
	}
	tree[y].ls = merge(x, tree[y].ls);
	update(y);
	return y;
}

int main(){
	int n, ans = 0;
	scanf("%d", &n);
	srand(time(NULL));
	for (register int i = 1; i <= n; i++){
		scanf("%d %d", &s[i], &t[i]);
	}
	for (register int i = n; i >= 1; i--){
		int x, y;
		split(root, x, y, s[i]);
		tm[i] = s[i] + t[i] + max(tree[x].max, n - i);
		push_add(x, 1);
		tree[i].pos = s[i];
		tree[i].val = tree[i].max = tm[i] - s[i] + 1;
		tree[i].heap = rand();
		root = merge(x, merge(i, y));
	}
	for (register int i = 1; i <= n; i++){
		ans = max(ans, tm[i]);
	}
	printf("%d", ans);
	return 0;
}
```
