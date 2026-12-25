我是后来人，随机到的，感觉质量算是比较好的平衡树练手题...

...写完之后，发现题解区全是分块，只有一篇 splay！

挖！捡了大漏！那我就来浅浅写个 fhq 吧（

---

# 0. 如何使用平衡树维护序列

## 0.1. 结构...

维护序列，要和 [【模板】普通平衡树](https://www.luogu.com.cn/problem/P3369) 区分开来。后者维护 **元素权值**（中序遍历得到的结果按照元素权值排序），因为维护的是 **集合** 而非 **序列**，查询的是 **是否属于** 而不是 **位置**。

如果序列没有动态插入/删除，那么我们可以选择使用 **线段树** 解决，但问题就在这里。怎么办呢？

虽然线段树不能用了，但是我们可以试着使用线段树的思想，用 **一个节点** 代表 **一段区间**。

于是！我们就很自然地引出了一个思路：维护 **元素下标**（中序遍历得到的结果按照元素下标排序）而不是元素权值。

更细节的，我们这样说：

> 子树即序列，节点即元素。一棵子树维护的序列 = 左子树的序列 + 根节点 + 右子树的序列

也就是说，如果两棵树的中序遍历相同，那么它们所对应的序列就是相同的，两棵树从我们需求的目光来说，**是等价的**。

这也就是为什么，splay 可以拿来维护序列——旋转操作不改变中序遍历。

> 题外话：splay 也因其丰富多彩的操作，被称为 **序列之王**，但是 fhq 胜在码量小，用的 `split` 和 `merge` 根本不用旋转啦~

## 0.2. 操作的细节

序列操作，我们通常有两种：

> 对区间 $[l,r]$ 进行 插入/删除/移动。

这种操作非常简单，直接按照平衡树的说法就好啦~

> 对区间 $[l,r]$ 进行 ... 的修改。

这个操作才是重点！

既然是借鉴线段树的思路，那么对于修改操作，我们也借鉴其 lazy-tag 技术。

这里面有两个要素：

- 修改要素

	修改要素种类有很多，常见的有 三则运算、覆写、反转、翻转 等等一类的，。
    
    针对于编写代码，我会将这些操作分为两类。
    
    - 数值操作
    
    	只改变元素权值而不改变对应元素之间的先后顺序的操作。就像线段树，我们会记录 **节点总和**，我们平衡树也要。但除此之外，因为节点本身也要对应一个元素，所以我们本身还要多记录一个 **元素权值**。
        
        除外，还需要类似地处理 tag，**一定要保证数值在 `pushdown` 之前就正确地更新好**！
        
        以及血泪的提醒：**别忘记同步更新元素权值**！
        
    - 序列操作
    
    	这种操作则是需要改变 **序列顺序** 而非元素，要和数值操作区分！真正的改变 **只在 `pushdown` 之后才更新**！
        
        （这个说法是从主管上来说的。客观来说，实际上因为查询的操作满足交换律，所以序列操作不改变任何数值~）
        
- 区间要素

	因为我们的操作都针对某一段 **局部区间**，所以我们的平衡树要具备有 **拎出子树** 的操作。很幸运，fhq 和 splay 都有 `split` 操作。
    
    非常可惜的是，目前项目中流行的像 红黑树、AVL 等，都不具有该能力，因为是 **强平衡** 的，对于树的形态有极大限制，难以实现该操作。就笔者知道的，除了 fhq 和 splay 两巨头以外就只有 wblt 支持了...
        
好啦~ ~~淡都扯完了~~ 写代码吧！

# 1. 如何优雅地书写代码

就以我个人来说，遇到这种比较复杂的 [平衡树](https://www.luogu.com.cn/problem/P2710) 或者 [线](https://www.luogu.com.cn/problem/P4979)[段](https://www.luogu.com.cn/problem/P2572)[树](https://www.luogu.com.cn/problem/P6588)，都会有相通的编码习惯。来，按照顺序，和我一起写：

## 1.0. 适配合适的 lazy-tag

通常来说，对于差异较大的操作，我们都要为之弄一个 tag。

先来看操作 1：将 $[A,B]$ 中所有元素值更改为 $X$。很简单的区间覆写操作，单走一个 `overwrite` 的 tag 就 OK 啦~

再来看操作 2：将 $[A,B]$ 中所有元素增加一数，第 $A+k$ 位增加 $(k+1) \times X$，也就是加上一个等差数列，并且起始项就是公差，不能有“断崖”。也给弄一个 tag，tag 名字就叫做 `sblzl`，别问（

思考一下，发现 `sblzl` 并不方便编写 `pushdown` 操作。怎么办呢？

通常来说，遇到这个时候，我们就需要转化！简单思考就会有：

> 对于区间 $[A,B]$ 而言，执行一次 `sblzl` 操作，增量为 $X$，实际上等价于为 $[A,A+t-1]$ 执行一次 `sblzl` 操作，增量为 $X$，再为 $[A+t,B]$ 执行一次 `sblzl` 操作，增量为 $X$，再执行一次 **区间加** 操作，增量为 $t\cdot X$。

非常好理解！还有更幸运的事情：无论是 区间加 还是 `sblzl`，都具有结合律！

但是想好了 tag 可还不够！你是否还记得你第一次写 [线段树 2](https://www.luogu.com.cn/problem/P3373) 时的迷茫（

是的！我们还需要考虑 tag 之间的优先级！

简单想想就会有，`overwrite` 优先级一定最高，至于 `add` 或 `sblzl`，它们等级一样，都更弱一些。

什么意思呢？类似于上面那题的先乘后加：

> 当我们要为一个节点附加上新的 `mul` 的 tag 时，我们必须同时更改 `mul` 和 `add`。

> 但当我们要增加一个节点的 `add` 时，我们只要改变 `add` 的 tag 就好了。

> 新 sum = 旧 sum 先 mul 再 add

类似的意思，要这么理解：

> 当我们要改变一个节点的 `overwrite` 的 tag 时，我们必须要清空 `add` 和 `sblzl`。

> 但当我们要增加一个节点的 `add` 或 `sblzl` 时，我们不用改变除本身外的其它 tag。

> 新 sum = 旧 sum 先 overwrite 再 add 最后 sblzl（或者 再 sblzl 最后 add）

那么接下来，我们就可以开始...

## 1.1. 编写 `addtag` 系列函数

现在，我们需要适配三个 tag：

- `overwrite`

```cpp
void addtagOVERWRITE(int v) {
	add = sblzl = 0;
	overwrite = value = v;
	sum = siz * v;
}
```

没什么好说的。

- `add`

```cpp
void addtagADD(int v) {
	add += v;
	value += v;
	sum += siz * v;
}
```

依旧没啥好说。

- `sblzl`

```cpp
void addtagSBLZL(int v) {
	sblzl += v;
	value += (1 + (l ? l -> siz : 0)) * v;
	sum += (1 + siz) * v * siz / 2;
}
```

这里因为是直接加 tag，还没有 `pushdown`，所以我们还没有必要去更新子树。

OK！第一步解决，接下来要处理一下 `push` 系列函数...

## 1.2. `pushup` 和 `pushdown`

- `pushup`（或者叫做 `maintain`）

与 `pushdown` 相反，指从子树推——上来,就是用子树信息来更新自己。当在某些时候，从下往上更新的时候，可能就需要用它。

```cpp
void pushup() {
	sum = (l ? l -> sum : 0) + (r ? r -> sum : 0) + value;
	siz = (l ? l -> siz : 0) + (r ? r -> siz : 0) + 1;
}
```

- `pushdown`

重头戏！

```cpp
void pushdown() {
	if (overwrite ^ FLAG) {
		if (l)
			l -> addtagOVERWRITE(overwrite);
		if (r)
			r -> addtagOVERWRITE(overwrite);
		overwrite = FLAG;
	}
	if (add) {
		if (l)
			l -> addtagADD(add);
		if (r)
			r -> addtagADD(add);
		add = 0;
	}
	if (sblzl) {
		if (l)
			l -> addtagSBLZL(sblzl);
		if (r) {
			r -> addtagADD((1 + (l ? l -> siz : 0)) * sblzl);
			r -> addtagSBLZL(sblzl);
		}
		sblzl = 0;
	}
}
```

可能写法不太好看... 但是通俗易懂！

通过这种方法，按照优先级，将 tag 们一个一个往下推，这也是为什么我要先写 `addtag` 系列函数的原因。

## 1.3. 最后套板子...

没啥好讲的... 直接把我自己的板子放上来吧。

```cpp
node * build(int n) {
	stack<node *> S;
	S.push(new node(-INF));
	while (n --) {
		node * insertNode = new node;
		while (S.top() -> rk > insertNode -> rk) {
			S.top() -> pushup();
			S.pop();
		}
		insertNode -> l = S.top() -> r;
		S.top() -> r = insertNode;
		S.push(insertNode);
	}
	while (S.size() > 1) {
		S.top() -> pushup();
		S.pop();
	}
	node * res = S.top() -> r;
	delete S.top();
	return res;
}

node * merge(node * A, node * B) {
	if (!A || !B)
		return (node *)((long long)A + (long long)B);
	A -> pushdown();
	B -> pushdown();
	if (A -> rk < B -> rk) {
		A -> r = merge(A -> r, B);
		A -> pushup();
		return A;
	}
	B -> l = merge(A, B -> l);
	B -> pushup();
	return B;
}

pair<node *, node *> split(node * rt, int k) {
	if (!rt)
		return {nullptr, nullptr};
	// {[1, k], [k + 1, n]}
	rt -> pushdown();
	int rk = 1 + (rt -> l ? rt -> l -> siz : 0);
	if (rk > k) {
		auto temp = split(rt -> l, k);
		rt -> l = temp.second;
		rt -> pushup();
		return {temp.first, rt};
	}
	auto temp = split(rt -> r, k - rk);
	rt -> r = temp.first;
	rt -> pushup();
	return {rt, temp.second};
}

tuple<node *, node *, node *> split(node * rt, int l, int r) {
	// {[1, l - 1], [l, r], [r + 1, n]}
	auto temp2 = split(rt, r);
	auto temp1 = split(temp2.first, l - 1);
	return {temp1.first, temp1.second, temp2.second};
}
```

## 1.4. `main` 函数里面的各类操作...

这里就不放了，随心嘛~

# 2. 公示代码

拒绝 copy，从你我做起！

公示代码只为观摩学习，禁止复制！（但是我这个代码这么丑，应该也不会有人 copy 罢（

```cpp
#include <iostream>
#include <cstdlib>
#include <stack>
#include <tuple>
using namespace std;

#define int long long

namespace FHQ {
	
	const int FLAG = 1919810, INF = 0x3f3f3f3f3f3f3f3f;

	struct node {
		
		int sum, value, rk, siz, overwrite, add, sblzl;
		node * l, * r;
		
		// tag 优先级:
		// overwrite > add > sblzl
		// 新 = 旧 先overwrite 再add 最后sblzl
		
		node() :
			rk(rand()), siz(1),
			overwrite(FLAG), add(0), sblzl(0),
			l(nullptr), r(nullptr)
		{
			cin >> value;
			sum = value;
		}
		
		node(int rank) :
			rk(rank),
			l(nullptr), r(nullptr)
		{}
		
		void pushup() {
			sum = (l ? l -> sum : 0) + (r ? r -> sum : 0) + value;
			siz = (l ? l -> siz : 0) + (r ? r -> siz : 0) + 1;
		}
		
		void addtagOVERWRITE(int v) {
			add = sblzl = 0;
			overwrite = value = v;
			sum = siz * v;
		}
		
		void addtagADD(int v) {
			add += v;
			value += v;
			sum += siz * v;
		}
		
		void addtagSBLZL(int v) {
			sblzl += v;
			value += (1 + (l ? l -> siz : 0)) * v;
			sum += (1 + siz) * v * siz / 2;
		}
		
		void pushdown() {
			if (overwrite ^ FLAG) {
				if (l)
					l -> addtagOVERWRITE(overwrite);
				if (r)
					r -> addtagOVERWRITE(overwrite);
				overwrite = FLAG;
			}
			if (add) {
				if (l)
					l -> addtagADD(add);
				if (r)
					r -> addtagADD(add);
				add = 0;
			}
			if (sblzl) {
				if (l)
					l -> addtagSBLZL(sblzl);
				if (r) {
					r -> addtagADD((1 + (l ? l -> siz : 0)) * sblzl);
					r -> addtagSBLZL(sblzl);
				}
				sblzl = 0;
			}
		}
		
	};
	
	node * build(int n) {
		stack<node *> S;
		S.push(new node(-INF));
		while (n --) {
			node * insertNode = new node;
			while (S.top() -> rk > insertNode -> rk) {
				S.top() -> pushup();
				S.pop();
			}
			insertNode -> l = S.top() -> r;
			S.top() -> r = insertNode;
			S.push(insertNode);
		}
		while (S.size() > 1) {
			S.top() -> pushup();
			S.pop();
		}
		node * res = S.top() -> r;
		delete S.top();
		return res;
	}
	
	node * merge(node * A, node * B) {
		if (!A || !B)
			return (node *)((long long)A + (long long)B);
		A -> pushdown();
		B -> pushdown();
		if (A -> rk < B -> rk) {
			A -> r = merge(A -> r, B);
			A -> pushup();
			return A;
		}
		B -> l = merge(A, B -> l);
		B -> pushup();
		return B;
	}
	
	pair<node *, node *> split(node * rt, int k) {
		if (!rt)
			return {nullptr, nullptr};
		// {[1, k], [k + 1, n]}
		rt -> pushdown();
		int rk = 1 + (rt -> l ? rt -> l -> siz : 0);
		if (rk > k) {
			auto temp = split(rt -> l, k);
			rt -> l = temp.second;
			rt -> pushup();
			return {temp.first, rt};
		}
		auto temp = split(rt -> r, k - rk);
		rt -> r = temp.first;
		rt -> pushup();
		return {rt, temp.second};
	}
	
	tuple<node *, node *, node *> split(node * rt, int l, int r) {
		// {[1, l - 1], [l, r], [r + 1, n]}
		auto temp2 = split(rt, r);
		auto temp1 = split(temp2.first, l - 1);
		return {temp1.first, temp1.second, temp2.second};
	}
	
}

FHQ :: node * root;

int n, q;

main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	srand(time(nullptr));
	cin >> n >> q;
	root = FHQ :: build(n);
	while (q --) {
		int command;
		cin >> command;
		if (command == 1) {
			int A, B, X;
			cin >> A >> B >> X;
			auto temp = FHQ :: split(root, A, B);
			get<1>(temp) -> addtagOVERWRITE(X);
			root = FHQ :: merge(FHQ :: merge(get<0>(temp), get<1>(temp)), get<2>(temp));
		} else if (command == 2) {
			int A, B, X;
			cin >> A >> B >> X;
			auto temp = FHQ :: split(root, A, B);
			get<1>(temp) -> addtagSBLZL(X);
			root = FHQ :: merge(FHQ :: merge(get<0>(temp), get<1>(temp)), get<2>(temp));
		} else if (command == 3) {
			int C;
			cin >> C;
			auto temp = FHQ :: split(root, C - 1);
			root = FHQ :: merge(FHQ :: merge(temp.first, new FHQ :: node), temp.second);
		} else {
			int A, B;
			cin >> A >> B;
			auto temp = FHQ :: split(root, A, B);
			cout << get<1>(temp) -> sum << '\n';
			root = FHQ :: merge(FHQ :: merge(get<0>(temp), get<1>(temp)), get<2>(temp));
		}
	}
	return 0;
}
```

OK！这里是一枚致力于摸鱼的 OI 菜鸡，更多优质题解请看个人专栏，感谢~
