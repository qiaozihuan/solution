## 解法
### 数据结构 $0$
在一个初始为空的可重集 $a$ 上：
1. 加入一个元素 $x$。
2. 删除一个元素 $x$。
3. 查询 $f(a)$ 的最小值，其中 $f$ 是题述函数，对所有元素（奇数补 $0$）选择一组匹配，在所有匹配方案间求每对匹配元素差的总和的最小值。

对于一组匹配 $\{(p_i,q_i)\}$，这等价于在数轴上连接 $p_i,q_i$，将每段 $(x,x+1)$ 被覆盖的次数求和。若 $\le x$ 的数个数为奇数，则 $(x,x+1)$ 至少产生 $1$ 的贡献。而将所有元素排序后相邻匹配可以取到这一最小值。将贡献改写为 $\sum (-1)^{\operatorname{rk} a_i} a_i$，其中 $\operatorname{rk} x$ 表示 $x$ 是第 $\operatorname{rk}+1$ 大，使用权值线段树维护每个区间里数个数的奇偶性和权值总和即可。时间复杂度 $T_0(q, V)=\Omicron (q\log V)$。

### 数据结构 $1$ 
在一张初始为 $n$ 个孤点的无向图 $G$ 上：
1. 加入一条边 $(u,v)$。
2. 撤销上一次加边操作。
3. 在每次操作后指出连通块大小可重集的变化。

使用基于启发式合并的可撤销并查集维护即可。时间复杂度 $T_1(n)=\Omicron (q\log n)$。

### 数据结构 $2$
维护一个初始为空的栈：
1. 在栈中压入一条边 $(u,v)$。
2. 弹出栈顶的边（保证有）。
3. 查询将栈中所有边建一张图后，题述问题的答案。

将数据结构 $0$ 和数据结构 $1$ 拼接即可。时间复杂度 $T_2(q, n)=\Omicron(q\log n)$。

### 数据结构 $3$
维护一个初始为空的优先队列：
1. 在优先队列中压入一条边 $(u,v)$，附带 $p$ 的优先级。不同操作给出的优先级两两不同。
2. 弹出队列中优先级最大的边。
3. 查询将优先队列中所有边建一张图后，题述问题的答案。

对数据结构 $2$ 应用单栈模拟优先队列方法：
+ 压入一条边时，将其标记为 $-1$。
+ 弹出一条边时，不断弹栈直到弹空，或当前弹出元素标记总和为 $1$。
  + 若弹空，将弹出的所有元素标记改为 $1$。
  
  将弹出的所有元素按优先级从小到大排序。独立地，将所有标记从小到大排序（使用时间复杂度为 $\Omicron(n\log n)$ 的排序算法）。排好序后，对位将标记分配给每个元素，然后按照优先级正序压回栈中，留下其中优先级最大的边。

时间复杂度 $T_3(q,n)=\Omicron(T_2(q,n)\log q+q\log^2q)=\Omicron(q\log^2 q)$。（这是因为 $q<n$ 时可以把权值线段树中的 $V$ 改成 $q$，进而把所有 $\log n$ 分析到 $\log q$。）

时间复杂度及正确性证明可以参考王梓丞在 2025 年发表的集训队论文 $^{[1]}$。

## 实现

```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<stack>
#define fopen(x, y) freopen(x".in", "r", stdin); freopen(y".out", "w", stdout);

#define maxn 100005
#define maxq 500005

using namespace std;

int n, q, u, v, p;

const int N = 131072;

struct Dat {
	int s1, s2;
	Dat operator+(Dat b)const {
		return (Dat){ s1 * b.s1, s2 * b.s1 + b.s2 };
	}
} a[N * 2];

void init() {
	for(int i = 0; i < N; i++) a[i | N] = {1, 0};
	for(int i = N - 1; i; i--) a[i] = a[i << 1] + a[i << 1 | 1];
}

void add(int x) {
	a[x | N].s2 += a[x | N].s1 * x;
	a[x | N].s1 *= -1;
	for(int i = (x | N) >> 1; i; i >>= 1) a[i] = a[i << 1] + a[i << 1 | 1];
}

int query() {
	return a[1].s2;
}

// 以上是数据结构 0

int f[maxn], siz[maxn];

stack<int> s2;

void mg(int u, int v) {
	while(f[u] ^ u) u = f[u];
	while(f[v] ^ v) v = f[v];
	if(u == v) return s2.push(0), void();
	if(siz[u] > siz[v]) swap(u, v);
	f[u] = v;
	s2.push(u);
	add(siz[u]);
	add(siz[v]);
	siz[v] += siz[u]; 
	add(siz[v]);
}

void undo() {
	int x = s2.top(); s2.pop();
	if(!x) return ;
	add(siz[f[x]]);
	siz[f[x]] -= siz[x];
	add(siz[f[x]]);
	add(siz[x]);
	f[x] = x;
}

// 以上是数据结构 1 

int tp;
struct Node {
	int u, v, p, tp;
	bool operator<(Node y)const {
		return p < y.p; 
	}
} s[maxq];

void push(Node x) { s[tp++] = x; mg(x.u, x.v); }
Node pop() { return undo(), s[--tp]; }

// 以上是数据结构 2

void Pop() {
	int c[2] = {0, 0}, r = tp;
	while(tp && c[1] <= c[0]) c[pop().tp]++;
	if(!tp) c[1] += c[0], c[0] = 0;
	sort(s + tp, s + r);
	for(int i = tp; i < r; i++) s[i].tp = (i >= tp + c[0]);
	while(tp + 1 < r) push(s[tp]);
}

// 以上是数据结构 3

char op;

signed main() {
	ios::sync_with_stdio(false);
	init();
	cin >> n >> q;
	for(int i = 1; i <= n; i++) f[i] = i, siz[i] = 1, add(1);
	while(q--) {
		cin >> op;
		if(op == 'a') {
			cin >> u >> v >> p;
			push((Node){u, v, p, 0});
		}
		else if(op == 'r') {
			Pop();
		}
		else {
			cout << query() << '\n';
			fflush(stdout);
		}
	}
}
```

在 qoj 上获得了第三优解，惜败 LCT。  

## 参考文献
$[1]$ 王梓丞. 可撤销模型在一类特定情形下的拓展, 2025.
