选自 [抛弃随机，保持理性——Leafy Tree 到 WBLT](https://www.luogu.com.cn/article/icwj6l9s)

这篇文章讲解了 Leafy Tree。以它实现的加权平衡树码量与 FHQ 相近，结构与线段树类似，可以像 FHQ Treap 一样分裂合并，同样支持文艺平衡树和可持久化。更重要的是，它的常数远远优于 FHQ Treap。缺点是节点数量为两倍，~~但是这能叫缺点吗？哪个数据结构题卡二倍空间~~。

**若没有特殊说明，文中的图片均为原创。**

**文章中所有代码的测试结果均在洛谷 C++14 (GCC 9) 环境下获得。**

## 概述

Leafy 指将维护的信息记录在叶子节点上，与之对应的是 Nodey。

对于 Leafy Tree，它的叶子节点记录数列，非叶子节点记录左右儿子的值的较大值（由于左儿子的值一定不大于右儿子值，因此直接记录右儿子的值），节点数量为 $2n-1$，且非叶子节点的儿子数量均为 $2$。

## Leafy Tree 实现二叉搜索树

若依次将 `inf 1 14 51 4 19 9 8 10` 插入，可以得到这样的一棵树：

![](https://s1.ax1x.com/2023/01/13/pSKIUVf.png)


其中方点是叶子结点，圆点是非叶子结点。叶子节点的值排成了一个有序数列，非叶子节点上的值为右儿子的值。

利用 Leafy Tree 的性质，可以轻松地实现二叉搜索树。

**下面的代码中尽量使用了非递归写法。即使要改成递归写法也是很容易的，而且没有本质上的区别。**

当且仅当 $siz_x = 1$ 时，节点 $x$ 为叶节点。

规定 $lp_x,rp_x$ 分别是 $x$ 节点的左右儿子，$val_x$ 表示 $x$ 节点的值，$siz_x$ 表示 $x$ 子树内的叶子结点数量。

其中 $siz_x,val_x$ 也可以这样定义：

- $x$ 是叶子节点时，$siz_x = 1$，$val$ 的定义详见新建节点；
- 否则，$siz_x = siz_{lp_x} + siz_{rp_x}, val_x = val_{rp_x}$。

若不作说明，默认被操作数为 $k$。

### 新建节点

无需说明。

```cpp
il int newnode(int k) {
	siz[++tot] = 1; val[tot] = k;
	return tot;
}
```

### 查找排名

首先记录一个 $cnt$，初值为 $0$。其含义为小于等于 $k$ 的值的数量，需要在查询过程中进行累加。

- 当前节点不是叶子节点时，若 $val_{lp_{now}} \geq k$，则 $now \leftarrow lp_{now}$，即在左子树中查询 $k$ 的排名。反之，则 $now \leftarrow rp_{now}$，即在右子树中查询 $k$ 的排名，**同时**，将 $cnt$ 累加 $siz_{lp_{now}}$。原理是找到第一个大于等于 $k$ 的位置，而在这个过程中，$val_{lp_{now}} \geq k$ 时，这个位置一定在左边，反之，这个位置一定在右边，并且左边的所有数都小于 $k$，所以要累加计数器。

- 当前节点是叶子节点时，返回 $cnt + 1$ 即为答案。

```cpp
il int find_rnk(int k) {
	int now = rt, cnt = 0;
	while (true) {
		if (siz[now] == 1) return cnt + 1;
		else if (val[lp[now]] >= k) now = lp[now];
		else cnt += siz[lp[now]], now = rp[now];
	}
}
```

### 查找第 $k$ 小

- 当前节点不是叶子节点时，若 $siz_{lp_{now}} \geq k$，则 $now \leftarrow lp_{now}$，即在左子树中查询第 $k$ 小。反之，则 $k\leftarrow k-siz_{lp_{now}},now \leftarrow rp_{now}$，即在右子树中查询排除左边数量的第 $k$ 小。

- 当前节点是叶子节点时，返回 $val_{now}$ 即为答案。

```cpp
il int find_kth(int k) {
	int now = rt;
	while (true) {
		if (siz[now] == 1) return k == 1 ? val[now] : -1;
		else if (siz[lp[now]] >= k) now = lp[now];
		else k -= siz[lp[now]], now = rp[now];
	}
}
```

### 查找前驱

先找到 $k$ 的排名 $p$，输出第 $p - 1$ 小。

```cpp
il int find_pre(int k) {
	return find_kth(find_rnk(k) - 1);
}
```

### 查找后继

几乎一致，不再赘述。

```cpp
il int find_suc(int k) {
	return find_kth(find_rnk(k + 1));
}
```

### 插入

- 当前节点不是叶子节点时，若 $k \leq val_{lp_{now}}$，则将 $k$ 插入左子树；反之插入右子树。

- 当前节点是叶子节点时，新建两个点 $p, q$。让这两个点的值分别等于 $val_{now}$ 和 $k$，再钦定 $val_p < val_q$，令 $now$ 变为非叶子节点，其左儿子为 $p$，右儿子为 $q$。采用递归实现，**注意回溯时要更新节点信息。**

举个例子。把开头的数列拿过来。若已经将 `inf 1 14 51 4 19 9 8` 插入，现在插入 $10$。首先沿着 $val$ 找到红色叶子节点进行插入操作：

![](https://s1.ax1x.com/2023/01/12/pSu6C8K.png)

红色节点不再是叶子节点。新建点 $p, q$，值为红色节点的值和 $k$，再使 $val_p < val_q$，分别作为红色节点的左右儿子。

![](https://s1.ax1x.com/2023/01/13/pSKIJKI.png)

```cpp
il void pushup(int x) {
	siz[x] = siz[lp[x]] + siz[rp[x]];
	val[x] = val[rp[x]];
}

il void insert(int now, int k) {
	if (siz[now] == 1) {
		int p = newnode(val[now]), q = newnode(k);
		if (val[p] > val[q]) swap(p, q);
		lp[now] = p, rp[now] = q;
		return pushup(now);
	}
	insert(k <= val[lp[now]] ? lp[now] : rp[now], k);
	pushup(now);
}
```

特殊地，初始时没有任何节点，此时使根节点 $rt$ 等于插入的第一个元素即可。

**为了避免各种边界，一般提前插入一个永远不会删除的数。否则可能出现树被删空的情况，增加冗余讨论。**

```
rt = newnode(INT_MAX);
```

除了第一个元素，每一次插入都会新建两个节点，因此一共有 $2n - 1$ 个节点。

### 删除

这里保证被删数存在。

这里没有写垃圾回收，原因是大部分时候可以认为在删除操作上的垃圾回收没有意义。

理解了插入操作后，删除操作也很容易。找到了待删除的叶子结点后，将其父亲的属性均设为兄弟，然后删除该节点和其兄弟节点。

这里的实现是如果要删 $now$ 的儿子，直接修改 $now$，避免了记录父亲。

第一种实现：

```cpp
il void delt(int now, int k) {
	if (val[lp[now]] >= k) {
		if (siz[lp[now]] == 1) {
			val[now] = val[rp[now]]; siz[now] = siz[rp[now]];
			lp[now] = lp[rp[now]]; rp[now] = rp[rp[now]];
		} else delt(lp[now], k), pushup(now);
	} else {
		if (siz[rp[now]] == 1) {
			val[now] = val[lp[now]]; siz[now] = siz[lp[now]];
			rp[now] = rp[lp[now]]; lp[now] = lp[lp[now]];
		} else delt(rp[now], k), pushup(now);
	}
}
```

这份 delete 有一些需要注意的点：

1. 若修改后是叶子结点，不能 pushup。发现如果修改的是 $now$ 的儿子，无需 pushup。综上，仅在回溯时 pushup。

2. 赋值属性时，这里可以发现，如果删除左儿子，则先赋值左儿子，再赋值右儿子；反之，先赋值右儿子，再赋值左儿子。如果脑子累，可以用更巧妙的方式避免这个优先级问题——**引用**。相当于直接把儿子的编号提上来，如下图：

例如在上面的树中删去 $4$。首先找到该叶子节点及其父节点。

![](https://s1.ax1x.com/2023/01/13/pSKIYrt.png)

删除后剩下右儿子子树。

![](https://s1.ax1x.com/2023/01/13/pSKI8xA.png)

将原父节点的编号直接赋为右儿子的编号。

![](https://s1.ax1x.com/2023/01/13/pSKI32d.png)

删除完成。

![](https://s1.ax1x.com/2023/01/13/pSKItqP.png)


```cpp
il void delt(int &now, int k) {
	if (val[lp[now]] >= k) {
		if (siz[lp[now]] == 1) now = rp[now];
		else delt(lp[now], k), pushup(now);
	} else {
		if (siz[rp[now]] == 1) now = lp[now];
		else delt(rp[now], k), pushup(now);
	}
}
```

两种实现的区别在于，第一种相当于分别更新左右子树的编号，而第二种是直接修改了子树根节点的编号。

这些操作可以轻松卡到单次 $\mathcal O(n)$，总时间复杂度 $\mathcal O(nq)$。

可以通过没有删除操作的 [P5076](https://www.luogu.com.cn/problem/P5076)，也可以尝试提交 [P3369](https://www.luogu.com.cn/problem/P3369) 验证删除的正确性。由于其优秀的常数和数据的水分，在 P3369 中可以获得 $88$ 的好成绩。

附上完整的操作代码：

```cpp
struct LEAFY {
	int lp[MAXN], rp[MAXN], val[MAXN], siz[MAXN], tot;
	int rt;
	
	il void pushup(int x) {
		siz[x] = siz[lp[x]] + siz[rp[x]];
		val[x] = val[rp[x]];
	}
	
	il int newnode(int k) {
		siz[++tot] = 1; val[tot] = k;
		return tot;
	}
	
	il int find_rnk(int k) {
		int now = rt, cnt = 0;
		while (true) {
			if (siz[now] == 1) return cnt + 1;
			else if (val[lp[now]] >= k) now = lp[now];
			else cnt += siz[lp[now]], now = rp[now];
		}
	}
	
	il int find_kth(int k) {
		int now = rt;
		while (true) {
			if (siz[now] == 1) return k == 1 ? val[now] : -1;
			else if (siz[lp[now]] >= k) now = lp[now];
			else k -= siz[lp[now]], now = rp[now];
		}
	}
	
	il int find_pre(int k) {
		return find_kth(find_rnk(k) - 1);
	}
	
	il int find_suc(int k) {
		return find_kth(find_rnk(k + 1));
	}
	
	il void insert(int now, int k) {
		if (siz[now] == 1) {
			int p = newnode(val[now]), q = newnode(k);
			if (val[p] > val[q]) swap(p, q);
			lp[now] = p, rp[now] = q;
			return pushup(now);
		}
		insert(k <= val[lp[now]] ? lp[now] : rp[now], k);
		pushup(now);
	}
	
	il void delt(int &now, int k) {
		if (val[lp[now]] >= k) {
			if (siz[lp[now]] == 1) now = rp[now];
			else delt(lp[now], k), pushup(now);
		} else {
			if (siz[rp[now]] == 1) now = lp[now];
			else delt(rp[now], k), pushup(now);
		}
	}
} T;

int main() {
	int q; read(q); T.rt = T.newnode(INT_MAX); T.insert(T.rt, INT_MIN + 1);
	int op, x;
	while (q--) {
		read(op, x);
		if (op == 1) T.insert(T.rt, x);
		else if (op == 2) T.delt(T.rt, x);
		else if (op == 3) printf("%d\n", T.find_rnk(x) - 1);
		else if (op == 4) printf("%d\n", T.find_kth(x + 1));
		else if (op == 5) printf("%d\n", T.find_pre(x));
		else printf("%d\n", T.find_suc(x));
	}
	rout;
}
```

## Leafy Tree 实现加权平衡树 / 复杂度证明

加权平衡树（Weight Balanced Tree），通过 Leafy Tree 实现即 Weight Balanced Leafy Tree（WBLT）。

定义一个节点的权重 $weight_x=siz_x$。如果一个节点满足 $\min\{weight_{lp_x}, weight_{rp_x}\}\geq \alpha \cdot weight_x$，则称这个节点是 $\alpha$ 加权平衡的。显然 $0<\alpha \leq \dfrac{1}{2}$，这里简单证一下：

> 设正整数 $x\leq y$，满足 $\min\{x, y\}\geq \alpha \cdot (x + y)$，则 $x\geq \alpha\cdot(x+y)$，进而 $\alpha\leq\dfrac{x}{x + y}$。显然 $\dfrac{x}{x + y}\leq \dfrac{1}{2}$，则 $\alpha \leq \dfrac{1}{2}$。

若一棵子树 $T$ 的所有非叶子节点均满足 $\alpha$ 加权平衡，则认为这棵子树是 $\alpha$ 加权平衡的。

一棵含有 $n$ 个元素的加权平衡树的高度 $h$ 满足 $h\leq \log_{\frac{1}{1-\alpha}} n=\mathcal O(\log n)$。

*两个旋转图图源：论文*

这里使用旋转维护加权平衡树的平衡。

当插入或删除一个节点后，树的形态发生变化。其中被影响到权重的点是一条链。考虑依次处理这些节点。

设这棵树的一个子树 $T$ 中，除根节点外的所有节点均满足 $\alpha$ 加权平衡。我们可以用一次单旋或双旋操作使 $T$ 满足 $\alpha$ 加权平衡。

定义一个节点 $x$ 的平衡度为 $\dfrac{weight_{lp_x}}{weight_x}$。

![](https://s1.ax1x.com/2023/01/13/pSKIuVK.png)

如图，设 $x,y$ 旋转前的平衡度分别为 $\rho_1,\rho_2$，旋转后的平衡度分别为 $\gamma_1,\gamma_2$。可以得到 $\gamma_1=\dfrac{\rho_1}{\rho_1+\rho_2(1-\rho_1)},\gamma_2=\rho_1+\rho_2(1-\rho_1)$。论文中没有给出证明，自己胡了一个有点丑的推导过程。~~如果有更好的方法请不吝赐教。~~

**注意这里的 $weight_x$ 均表示旋转前的值。**

先展开各式。
$$
\begin{aligned}
\rho_1=\dfrac{weight_{lp_x}}{weight_{lp_x}+weight_{rp_x}}\Rightarrow weight_{lp_x}=\rho_1(weight_{lp_x} + weight_{rp_x})\\
\rho_2=\dfrac{weight_{lp_y}}{weight_{lp_y}+weight_{rp_y}}\Rightarrow weight_{lp_y}=\rho_2(weight_{lp_y} + weight_{rp_y})\\

\end{aligned}
$$

由定义得

$$
\gamma_1=\dfrac{weight_{lp_x}}{weight_{lp_x} + weight_{lp_y}}
$$

代入 $weight_{lp_x}, weight_{lp_y}$ 得

$$
\begin{aligned}
\gamma_1&=\dfrac{\rho_1(weight_{lp_x} + weight_{rp_x})}{\rho_1(weight_{lp_x} + weight_{rp_x}) + \rho_2(weight_{lp_y} + weight_{rp_y})}\\
&=\dfrac{\rho_1}{\rho_1+\rho_2\frac{weight_{lp_y}+weight_{rp_y}}{weight_{lp_x}+weight_{rp_x}}}
\end{aligned}
$$

观察旋转前图像得 $weight_{lp_y}+weight_{rp_y}=weight_{rp_x}$，再次代入得

$$
\begin{aligned}
\gamma_1&=\dfrac{\rho_1}{\rho_1+\rho_2\frac{weight_{rp_x}}{weight_{lp_x}+weight_{rp_x}}}\\
&=\dfrac{\rho_1}{\rho_1+\rho_2(1-\frac{weight_{lp_x}}{weight_{lp_x}+weight_{rp_x}})}\\

&=\dfrac{\rho_1}{\rho_1+\rho_2(1-\rho_1)}
\end{aligned}
$$

$\gamma_2$ 的证明比较简单：

由定义得

$$
\gamma_2=\dfrac{weight_{lp_x}+weight_{lp_y}}{weight_{lp_x} + weight_{lp_y} + weight_{rp_y}}
$$

由 $weight_{lp_y}+weight_{rp_y}=weight_{rp_x}$，代入得

$$
\begin{aligned}
\gamma_2&=\dfrac{weight_{lp_x}+weight_{lp_y}}{weight_{lp_x} + weight_{rp_x}}\\
&=\rho_1+\dfrac{weight_{lp_y}}{weight_{lp_x} + weight_{rp_x}}\\
&=\rho_1+\rho_2\dfrac{weight_{lp_y}+weight_{rp_y}}{weight_{lp_x} + weight_{rp_x}}\\
&=\rho_1+\rho_2\dfrac{weight_{rp_x}}{weight_{lp_x} + weight_{rp_x}}\\
&=\rho_1+\rho_2(1-\rho_1)
\end{aligned}
$$

![](https://s1.ax1x.com/2023/01/13/pSKImb6.png)

如图，设 $x,y,z$ 旋转前的平衡度分别为 $\rho_1,\rho_2,\rho_3$，旋转后的平衡度分别为 $\gamma_1,\gamma_2,\gamma_3$。可以得到 $\gamma_1=\dfrac{\rho_1}{\rho_1+\rho_2\rho_3(1-\rho_1)},\gamma_2=\rho_1+\rho_2\rho_3(1-\rho_1),\gamma_3=\dfrac{\rho_2(1-\rho_3)}{1-\rho_2\rho_3}$。证明方法与单旋时类似，不再赘述。

可以证明当 $\alpha\leq 1-\frac{\sqrt 2}{2}$ 时，通过这两种操作，使得操作后的这些节点的平衡度在 $[\alpha,1-\alpha]$ 内。

当 $\rho_2 < \frac{1-2\alpha}{1-\alpha}$ 时，执行一次单旋，否则执行一次双旋。

------------------

下面在 $lp, rp$ 的同时定义左儿子是 $ch_0$，右儿子是 $ch_1$。

。。。旋转和维护平衡按照上面的规则写就好了。$\alpha$ 取 $1-\frac{\sqrt 2}{2}\approx 0.29$。nalemy 称取 $0.25$ 会更快，不过作者不太懂这方面的内容。

```cpp
il void rotate(int x, bool d) {  // d 表示将哪个儿子旋转到 x 的位置
	swap(lp[x], rp[x]);
	swap(lp[ch(x, d ^ 1)], rp[ch(x, d ^ 1)]);
	swap(ch(ch(x, d ^ 1), d ^ 1), ch(x, d));
	pushup(ch(x, d ^ 1)); pushup(x);
}

il void maintain(int x) {
	int d;
	if (siz[x] == 1) return;
	if (siz[lp[x]] < siz[x] * alpha) d = 1;
	else if (siz[rp[x]] < siz[x] * alpha) d = 0;
	else return;
	if (siz[ch(ch(x, d), d ^ 1)] * (1 - alpha) >= siz[ch(x, d)] * (1 - 2 * alpha))
		rotate(ch(x, d), d ^ 1);
	rotate(x, d);
}
```

只需要在树的形态发生改变时——插入/删除后，对每一个回溯时的节点进行 maintain 操作维护平衡即可。其余操作显然与实现二叉搜索树的代码没有任何差异。

贴上更改后的插入删除代码。

```cpp
il void insert(int now, int k) {
	if (siz[now] == 1) {
		int p = newnode(val[now]), q = newnode(k);
		if (val[p] > val[q]) swap(p, q);
		lp[now] = p, rp[now] = q;
		return pushup(now);
	}
	insert(k <= val[lp[now]] ? lp[now] : rp[now], k);
	pushup(now); maintain(now);
}

il void delt(int &now, int k) {
	if (val[lp[now]] >= k) {
		if (siz[lp[now]] == 1) {
			now = rp[now];
		} else delt(lp[now], k), pushup(now), maintain(now);
	} else {
		if (siz[rp[now]] == 1) {
			now = lp[now];
		} else delt(rp[now], k), pushup(now), maintain(now);
	}
}
```

时间复杂度 $\mathcal O(n\log n)$。在 [P6136](https://www.luogu.com.cn/problem/P6136) 中，WBLT 的常数优势体现得非常明显。稍有优化的 FHQ-Treap（即尽量不依靠分裂合并操作以减小常数）在 13.5s 左右，不优化的 FHQ-Treap 在 16s 左右，贺了一份旋转 Treap 在 12.5s 左右，[WBLT](https://www.luogu.com.cn/record/101211140) 在 8.5s 左右。

不过总时间的比较反而有些片面。若仔细对比每个测试点，会发现在一些测试点上 WBLT 对于 Treap 达到 $2\sim 4$ 倍的碾压；而相对来看，有些 WBLT 稍慢的测试点差距并不明显。

**更多拓展应用参见文首的博客。**

```cpp
struct LEAFY {
	int lp[MAXN], rp[MAXN], val[MAXN], siz[MAXN], tot;
	int st[MAXN], len;
	int rt, x, y; const double alpha = 0.29;
	#define ch(x, d) ((d) ? rp[x] : lp[x])
	
	il void pushup(int x) {
		siz[x] = siz[lp[x]] + siz[rp[x]];
		val[x] = val[rp[x]];
	}
	
	il int newnode(int k) {
		int p = len ? st[len--] : ++tot;
		siz[p] = 1; val[p] = k; lp[p] = rp[p] = 0;
		return p;
	}
	
	il int find_rnk(int k) {
		int now = rt, cnt = 0;
		while (true) {
			if (siz[now] == 1) return cnt + 1;
			else if (val[lp[now]] >= k) now = lp[now];
			else cnt += siz[lp[now]], now = rp[now];
		}
	}
	
	il int find_kth(int k) {
		int now = rt;
		while (true) {
			if (siz[now] == 1) return k == 1 ? val[now] : -1;
			else if (siz[lp[now]] >= k) now = lp[now];
			else k -= siz[lp[now]], now = rp[now];
		}
	}
	
	il int find_pre(int k) {
		return find_kth(find_rnk(k) - 1);
	}
	
	il int find_suc(int k) {
		return find_kth(find_rnk(k + 1));
	}
	
	il void rotate(int x, bool d) {
		swap(lp[x], rp[x]);
		swap(lp[ch(x, d ^ 1)], rp[ch(x, d ^ 1)]);
		swap(ch(ch(x, d ^ 1), d ^ 1), ch(x, d));
		pushup(ch(x, d ^ 1)); pushup(x);
	}
	
	il void maintain(int x) {
		int d;
		if (siz[x] == 1) return;
		if (siz[lp[x]] < siz[x] * alpha) d = 1;
		else if (siz[rp[x]] < siz[x] * alpha) d = 0;
		else return;
		if (siz[ch(ch(x, d), d ^ 1)] * (1 - alpha) >= siz[ch(x, d)] * (1 - 2 * alpha)) rotate(ch(x, d), d ^ 1);
		rotate(x, d);
	}
	
	il void insert(int now, int k) {
		if (siz[now] == 1) {
			int p = newnode(val[now]), q = newnode(k);
			if (val[p] > val[q]) swap(p, q);
			lp[now] = p, rp[now] = q;
			return pushup(now);
		}
		insert(k <= val[lp[now]] ? lp[now] : rp[now], k);
		pushup(now); maintain(now);
	}
	
	il void delt(int &now, int k) {
		if (val[lp[now]] >= k) {
			if (siz[lp[now]] == 1) now = rp[now];
			else delt(lp[now], k), pushup(now), maintain(now);
		} else {
			if (siz[rp[now]] == 1) now = lp[now];
			else delt(rp[now], k), pushup(now), maintain(now);
		}
	}
} T;

int main() {
	int n, m; read(n, m); T.rt = T.newnode(INT_MAX); T.insert(T.rt, INT_MIN + 1);
	rep1(i, 1, n) T.insert(T.rt, read());
	int op, x, S = 0, ans = 0;
	while (m--) {
		read(op, x); x ^= S;
		if (op == 1) T.insert(T.rt, x);
		else if (op == 2) T.delt(T.rt, x);
		else if (op == 3) ans ^= (S = T.find_rnk(x) - 1);
		else if (op == 4) ans ^= (S = T.find_kth(x + 1));
		else if (op == 5) ans ^= (S = T.find_pre(x));
		else ans ^= (S = T.find_suc(x));
	} printf("%d", ans);
}
```
