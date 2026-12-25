[P14312 【模板】K-D Tree](https://www.luogu.com.cn/problem/P14312)。

[查看 OI Wiki 上的 K-D Tree 页面](https://oi-wiki.org/ds/kdt/)。

update：感谢 @[fish_love_cat](https://www.luogu.com.cn/user/754021) dsa 的指正，替罪羊树维护 K-D Tree 的插入操作复杂度其实是假的，已在下文修正。

update：你说的对，但是 @[MZMTab](https://www.luogu.com.cn/user/1046687) 成功证明了替罪羊树维护 K-D Tree 的复杂度，让我们拜谢 ta。

## 写在前面

K-D Tree 全称 K-dimensional 树，是一种高效维护 $k$ 维数据的数据结构，可以以非常优秀的时间复杂度实现插入、修改、查询等操作。相较 cdq 分治，其可以在线处理问题；而相较于树套树，其又更节省空间，~~是考场上骗分的一大利器~~。

K-D Tree 的基本思想是分治，将空间不断划分，使得每个节点管理的区间内数据有序。和线段树非常相似，本篇题解默认你已经熟练掌握线段树和懒标记等知识点。

值得一提是，由于一般的竞赛题目 $k$ 不大于 $4$（其实 $k=4$ 也较为少见），所以在分析时间复杂度时一般将 $k$ 视做常数。

# K-D Tree

K-D Tree 的本质其实是一颗二叉树，只不过它的中序遍历序列是有序的。其每个节点存储一个 $k$ 维向量，以及左右子树指针。为了方便起见，我们约定 $x$ 轴为第一维，$y$ 轴为第二维，以此类推。

## 建树

建树的过程与二叉搜索树类似，只不过在分治时我们需要选择一个维度，将当前区间内的点按照该维度的值排序，然后取中点作为当前节点，递归处理左右子区间。

这么说似乎有点抽象，下面给出一组例子：维护二维平面上的点，插入点 $(1,2),(2,6),(3,4),(5,6),(6,1)(6,8),(8,3)$，这些点在平面上的排布如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/v6tizasg.png)

我们先按 y 轴为第一维，选取点 $B(3,4)$ 作为根节点，递归处理 $B$ 点上/下方的点（红线），随后交替选择 x/y 轴进行分治（蓝线、绿线）：

![](https://cdn.luogu.com.cn/upload/image_hosting/3xumo88m.png)

~~哇塞好像线段树的建树过程欸~~。最终得到的 K-D Tree 如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/afu3i5gf.png)

这时候有同学就要问了：为什么要选择 $B$ 作为根而不是其他点呢？其实，选择哪个点作为根节点对最终结果没有影响，但是，我们希望尽量平衡左右子树的大小，从而使得树高尽量小，提高查询效率。如果我们每次选择的点不是中点，在最坏情况下，树高会退化成 $O(n)$，查询效率会退化到 $O(n)$。

那么建树操作我们仿照线段树，用递归实现，每次将区间 $[l,r]$ 拆分为 $[l,mid-1]$ 和 $[mid+1,r]$，其中 $mid$ 为当前选择的点的下标。

参考代码：

```cpp
int build(int l , int r , int dep){
	if(l > r) return 0;
	int mid = (l + r) >> 1;
	cmp_ = dep % K;
	nth_element(pool.begin() + l , pool.begin() + mid , pool.begin() + r + 1 , cmp);
	int u = pool[mid];
	t[u].lc = build(l , mid - 1 , dep + 1);
	t[u].rc = build(mid + 1 , r , dep + 1);
	t[u].lazy = 0;
	pushup(u);
	return u;
}
```

::::info[`nth_element` 是什么？]

`nth_element` 是 STL 中的函数，用于将第 $k$ 小（或大）的元素放到第 $k$ 个位置，其余元素按顺序排列。具体实现是双指针，时间复杂度 $O(n)$。

`nth_element(l , x , r , cmp)` 表示将 $[l,r)$ 区间的所有元素按 cmp 排序，$x$ 前面的元素严格小于 $x$，$x$ 后面的元素严格大于 $x$。

::::

## 查询

查询操作也与线段树类似，每次递归查询左右子树，并判断当前节点是否在查询区间内。如果当前节点在查询区间内，则将当前节点加入答案即可，否则递归查找即可。

参考代码：


```cpp
LL query(int u , LL *L , LL *R , int dep){
	if(!u)
        return 0;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
        return t[u].sum;
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return 0;
	pushdown(u);
	LL res = 0;
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
        res += t[u].val;
	res += query(t[u].lc , L , R , dep + 1);
	res += query(t[u].rc , L , R , dep + 1);
	return res;
}
```

## 区间修改

修改操作还是与线段树类似，每次递归修改左右子树，并判断当前节点是否在修改区间内。如果当前节点在修改区间内，则将当前节点修改，否则递归查找。

参考代码：

```cpp
inline void add(int u , LL *L , LL *R , LL v , int dep){
	if(!u)
        return;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag){
		apply(u , v);
		return;
	}
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return;
	pushdown(u);
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
        t[u].val += v;
	add(t[u].lc , L , R , v , dep + 1);
	add(t[u].rc , L , R , v , dep + 1);
	pushup(u);
}
```

## 插入元素

前面的区间查询、修改都和线段树类似，但是插入可就不一样了，这可是重头戏。首先我们暴力插入节点肯定是错误的，因为这样会破坏 K-D Tree 的平衡性。哪怎么办呢？我们可以每插入一个节点就重构一次，解决方法有很多，比如二进制分组、根号分治等。

### 替罪羊树

::::success[关于复杂度]{open}

:::error[旧的分析]

**请注意此处的分析已经过时。**

由于 K-D Tree 的时间复杂度极度依赖树高，只有在树高严格为 $\log n + O(1)$ 时，才能保证复杂度的正确性，但替罪羊树维护 K-D Tree 的树高为 $O(\log n)$，所以不能严格保证复杂度的正确性。
:::

详细的解释读者可以自行阅读 《[基于替罪羊树维护的 K‑D Tree 复杂度证明](https://www.luogu.com.cn/article/shh0v8zb)》。

简单来说 $k=2,\alpha=0.6$ 时，查询的复杂度约为 $O(n^{0.57})$.

更具体的，$\alpha\in(0.5,0.75]$ 时，查询的复杂度为 $O(n^p)$（$p\in(0.6,0.68]$），重构的复杂度为 $O(\frac{1-\alpha}{\alpha-0.5}\log N\log_{\alpha^{-1}} N)$，其中 $N$ 为整棵树最多的结点树。

同时，@[MZMTab](https://www.luogu.com.cn/user/1046687) 还证明了 $n=10^5$，插入、查询比例为 $1:1$ 时，$\alpha\approx 0.63$ 最优。

注：文中 $\alpha$ 为替罪羊树的平衡因子。

::::

替罪羊树是平衡树的一种，它的基本思想是每次插入一个节点后，检查树是否失衡，如果失衡则拍扁重构。拍扁重构的过程是先对树进行中序遍历，将节点取出，然后重新构建一棵树。

考虑到 K-D Tree 是不可旋转的，我们想到使用**替罪羊树**维护 K-D Tree 的平衡性，每次 K-D Tree 失衡就拍扁重构。

参考代码：

```cpp
inline void rebuild(int &u, int dep){
    pool.clear();
    collect(u);//中序遍历，拍扁
    if (pool.empty()) {
        u = 0;
        return;
    }
    u = build(0 , (int)pool.size() - 1 , dep);
}
```

### 二进制分组

二进制分组是一种将动态插入问题转化为若干个静态数据结构维护的技巧。

二进制分组本质上模拟的是二进制计数器的进位过程。我们把已插入的点集拆分成若干个互不相交的静态 K-D Tree，所有树的大小都是 $2$ 的幂，第 $i$ 棵树的规模非 $0$ 即 $2^i$。插入一个新点时，先将其单独视为一棵规模为 $1$（即 $2^0$）的树，尝试放入第 $0$ 个桶中。若第 $0$ 个桶已被占用（说明已有 $2^0$ 个点），则将这两棵规模相同的树拍扁，即把它们的中序遍历取出来，暴力重构为一棵规模为 $2^1$ 的平衡 K-D Tree，并尝试放入第 $1$ 个桶。若依然冲突，则继续合并进位，直至遇到一个空桶。查询时，只需顺序遍历所有非空桶，对每个桶内的静态 K-D Tree 分别进行矩形查询，并将结果累加。这样便巧妙地利用二进制拆分，将动态插入问题转化为了若干个静态树的维护问题。

参考代码：

```cpp
inline void insert(LL *x , LL v){
	int node = new_node(x , v);
	int cur1 = node , cur2 = 1;
	int pos = 0;
	while(pos < 25 && roots[pos]){
		pool.clear();
		collect(roots[pos]);
		collect(cur1);
		pool.insert(pool.begin() , 0);
		cur1 = build(1 , pool.size() - 1 , 0);
		cur2 += szs[pos];
		roots[pos] = 0;
        szs[pos] = 0;
		pos += 1;
	}
	roots[pos] = cur1;
	szs[pos] = cur2;
}
```


## 复杂度分析

| 复杂度维度 | 静态 K-D Tree | 二进制分组 | 替罪羊树重构 |
| :--- | :--: | :--: | :--: |
| **静态建树** | $O(n \log n)$ | 无需建树，初始为空 | 无需建树，动态插入 |
| **单点插入**（摊还时间复杂度） | 不支持动态插入 | $O(\log^2 n)$ | < |
| **区间查询** | $O(n^{1-\frac{1}{k}})$ | $O(n^{1-\frac{1}{k}} \log n)$ | $O(n^p)$ |
| **重构** | — | < | $O(\frac{1-\alpha}{\alpha-0.5}\log N\log_{\alpha^{-1}} N)$ |
| **空间复杂度** | $O(n)$ | $O(n)$（常数略大） | $O(n)$  |


注：复杂度分析中 $K$ 视为常数。

## [P4148 简单题](https://www.luogu.com.cn/problem/P4148)

[P14312 【模板】K-D Tree](https://www.luogu.com.cn/problem/P14312) 的弱化版，要求维护一个静态 K-D Tree（20M 的空间卡掉了所有树套树，强制在线卡掉了 CDQ 分治）支持单点修改和区间查询，建议读者通过本题后再挑战 P14312。

::::success[AC code]
```cpp
#include <bits/stdc++.h>
#define N 200010
#define K 2
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
struct Node{
	LL x[K] , val , sum;
	LL mn[K] , mx[K];
	int lc , rc , sz;
}t[N];
int tot , cmp_;
bool cmp(int a , int b){
	return t[a].x[cmp_] < t[b].x[cmp_];
}
inline void pushup(int u){
	Node &p = t[u];
	p.sz = 1;
	p.sum = p.val;
	if(p.lc)
		p.sz += t[p.lc].sz,
		p.sum += t[p.lc].sum;
	if(p.rc)
		p.sz += t[p.rc].sz,
		p.sum += t[p.rc].sum;
	for(int d = 0 ; d < K ; ++d){
		p.mn[d] = p.mx[d] = p.x[d];
		if(p.lc)
			p.mn[d] = min(p.mn[d] , t[p.lc].mn[d]),
			p.mx[d] = max(p.mx[d] , t[p.lc].mx[d]);
		if(p.rc)
			p.mn[d] = min(p.mn[d] , t[p.rc].mn[d]),
			p.mx[d] = max(p.mx[d] , t[p.rc].mx[d]);
	}
}
vector<int> pool;
inline void collect(int u){
	if(!u)
		return;
	collect(t[u].lc);
	pool.push_back(u);
	collect(t[u].rc);
}
int build(int l , int r , int dep){
	if(l > r) return 0;
	int mid = (l + r) >> 1;
	cmp_ = dep % K;
	nth_element(pool.begin() + l , pool.begin() + mid , pool.begin() + r + 1 , cmp);
	int u = pool[mid];
	t[u].lc = build(l , mid - 1 , dep + 1);
	t[u].rc = build(mid + 1 , r , dep + 1);
	pushup(u);
	return u;
}
int new_node(LL *x , LL v){
	tot += 1;
	for(int d = 0 ; d < K ; ++d){
		t[tot].x[d] = x[d];
		t[tot].mn[d] = t[tot].mx[d] = x[d];
	}
	t[tot].val = t[tot].sum = v;
	t[tot].sz = 1;
	t[tot].lc = t[tot].rc = 0;
	return tot;
}
LL query(int u , LL *L , LL *R , int dep){
	if(!u) return 0;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
		return t[u].sum;
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return 0;
	LL res = 0;
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag) res += t[u].val;
	res += query(t[u].lc , L , R , dep + 1);
	res += query(t[u].rc , L , R , dep + 1);
	return res;
}
int roots[25] , szs[25];
inline void insert(LL *x , LL v){
	int node = new_node(x , v);
	int cur1 = node , cur2 = 1;
	int pos = 0;
	while(pos < 25 && roots[pos]){
		pool.clear();
		collect(roots[pos]);
		collect(cur1);
		if(!pool.empty()){
			pool.insert(pool.begin() , 0);
			cur1 = build(1 , pool.size() - 1 , 0);
		}
		else cur1 = 0;
		cur2 += szs[pos];
		roots[pos] = 0;
		szs[pos] = 0;
		pos += 1;
	}
	roots[pos] = cur1;
	szs[pos] = cur2;
}
bool check_(int u , LL *x , LL v , int dep){
	if(!u) return false;
	bool same = true;
	for(int d = 0 ; d < K ; ++d)
		if(t[u].x[d] != x[d]){ same = false; break; }
	if(same){
		t[u].val += v;
		t[u].sum += v;
		return true;
	}
	int d = dep % K;
	bool found = false;
	if(x[d] <= t[u].x[d]) found = check_(t[u].lc , x , v , dep + 1);
	if(!found && x[d] >= t[u].x[d]) found = check_(t[u].rc , x , v , dep + 1);
	if(found) pushup(u);
	return found;
}
bool check(LL *x , LL v){
	for(int i = 0 ; i < 25 ; ++i)
		if(roots[i] && check_(roots[i] , x , v , 0))
			return true;
	return false;
}
int n;
LL lst = 0;
int main(){
	scanf("%d" , &n);
	int op;
	while(true){
		int op;
		scanf("%d" , &op);
		if(op == 1){
			LL x[2] , v;
			scanf("%lld%lld%lld" , &x[0] , &x[1] , &v);
			x[0] ^= lst; x[1] ^= lst; v ^= lst;
			if(!check(x , v))
				insert(x , v);
		}
		else if(op == 2){
			LL L[2] , R[2];
			scanf("%lld%lld%lld%lld" , &L[0] , &L[1] , &R[0] , &R[1]);
			L[0] ^= lst; L[1] ^= lst; R[0] ^= lst; R[1] ^= lst;
			LL ans = 0;
			for(int i = 0 ; i < 25 ; ++i)
				if(roots[i])
					ans += query(roots[i] , L , R , 0);
			printf("%lld\n" , ans);
			lst = ans;
		}
		else
			break;
	}
	return 0;
}
```

~~其实我是先过了 P14312 才过的这道题，本份代码由 P14312 修改而来~~。

::::

## [P14312 【模板】K-D Tree](https://www.luogu.com.cn/problem/P14312)

K-D Tree 模板，要求动态插入、区间修改、区间查询，使用二进制分组维护即可。

### 二进制分组

[提交记录](https://www.luogu.com.cn/record/283933340)。

```cpp
#include <bits/stdc++.h>
#define N 200010
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
int K;
struct Node{
	LL x[3] , val , sum , lazy;
	LL mn[3] , mx[3];
	int lc , rc , sz;
}t[N];
int tot , cmp_;
bool cmp(int a , int b){
	return t[a].x[cmp_] < t[b].x[cmp_];
}
inline void apply(int u , LL v){
	t[u].val += v;
	t[u].sum += v * t[u].sz;
	t[u].lazy += v;
}
inline void pushdown(int u){
	if(t[u].lazy){
		LL v = t[u].lazy;
		if(t[u].lc)
            apply(t[u].lc , v);
		if(t[u].rc)
            apply(t[u].rc , v);
		t[u].lazy = 0;
	}
}
inline void pushup(int u){
	Node &p = t[u];
	p.sz = 1;
	p.sum = p.val;
	if(p.lc)
		p.sz += t[p.lc].sz,
		p.sum += t[p.lc].sum;
	if(p.rc)
		p.sz += t[p.rc].sz,
		p.sum += t[p.rc].sum;
	for(int d = 0 ; d < K ; ++d){
		p.mn[d] = p.mx[d] = p.x[d];
		if(p.lc)
			p.mn[d] = min(p.mn[d] , t[p.lc].mn[d]),
			p.mx[d] = max(p.mx[d] , t[p.lc].mx[d]);
		if(p.rc)
			p.mn[d] = min(p.mn[d] , t[p.rc].mn[d]),
			p.mx[d] = max(p.mx[d] , t[p.rc].mx[d]);
	}
}
vector<int> pool;
inline void collect(int u){
	if(!u)
        return;
	pushdown(u);
	collect(t[u].lc);
	pool.push_back(u);
	collect(t[u].rc);
}
int build(int l , int r , int dep){
	if(l > r) return 0;
	int mid = (l + r) >> 1;
	cmp_ = dep % K;
	nth_element(pool.begin() + l , pool.begin() + mid , pool.begin() + r + 1 , cmp);
	int u = pool[mid];
	t[u].lc = build(l , mid - 1 , dep + 1);
	t[u].rc = build(mid + 1 , r , dep + 1);
	t[u].lazy = 0;
	pushup(u);
	return u;
}
int new_node(LL *x , LL v){
	tot += 1;
	for(int d = 0 ; d < K ; ++d){
		t[tot].x[d] = x[d];
		t[tot].mn[d] = t[tot].mx[d] = x[d];
	}
	t[tot].val = t[tot].sum = v;
	t[tot].sz = 1;
	t[tot].lazy = 0;
	t[tot].lc = t[tot].rc = 0;
	return tot;
}
inline void add(int u , LL *L , LL *R , LL v , int dep){
	if(!u)
        return;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag){
		apply(u , v);
		return;
	}
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return;
	pushdown(u);
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
        t[u].val += v;
	add(t[u].lc , L , R , v , dep + 1);
	add(t[u].rc , L , R , v , dep + 1);
	pushup(u);
}
LL query(int u , LL *L , LL *R , int dep){
	if(!u)
        return 0;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
        return t[u].sum;
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return 0;
	pushdown(u);
	LL res = 0;
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
        res += t[u].val;
	res += query(t[u].lc , L , R , dep + 1);
	res += query(t[u].rc , L , R , dep + 1);
	return res;
}
int roots[25] , szs[25];
inline void insert(LL *x , LL v){
	int node = new_node(x , v);
	int cur1 = node , cur2 = 1;
	int pos = 0;
	while(pos < 25 && roots[pos]){
		pool.clear();
		collect(roots[pos]);
		collect(cur1);
		pool.insert(pool.begin() , 0);
		cur1 = build(1 , pool.size() - 1 , 0);
		cur2 += szs[pos];
		roots[pos] = 0;
        szs[pos] = 0;
		pos += 1;
	}
	roots[pos] = cur1;
	szs[pos] = cur2;
}
int m;
LL lst = 0 , L[3] , R[3] , v , A[10];
int main(){
	scanf("%d%d" , &K , &m);
	while(m--){
		int op;
		scanf("%d" , &op);
		if(op == 1){
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &A[d]);
				A[d] ^= lst;
			}
			scanf("%lld" , &v);
			v ^= lst;
			insert(A , v);
		}
		else if(op == 2){
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &L[d]);
				L[d] ^= lst;
			}
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &R[d]);
				R[d] ^= lst;
			}
			scanf("%lld" , &v);
			v ^= lst;
			for(int i = 0 ; i < 25 ; ++i)
				if(roots[i])
					add(roots[i] , L , R , v , 0);
		}
		else{
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &L[d]);
				L[d] ^= lst;
			}
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &R[d]);
				R[d] ^= lst;
			}
			LL ans = 0;
			for(int i = 0 ; i < 25 ; ++i)
				if(roots[i])
					ans += query(roots[i] , L , R , 0);
			printf("%lld\n" , ans);
			lst = ans;
		}
	}
	return 0;
}
```

### 替罪羊树

[提交记录](https://www.luogu.com.cn/record/283656694)。

```cpp
#include <bits/stdc++.h>
#define N 200010
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
const double ALPHA = 0.7;
int K;
struct Node{
	LL x[3] , val , sum , lazy;
	LL mn[3] , mx[3];
	int lc , rc , sz;
}t[N];
int tot , cmp_;
bool cmp(int a , int b){
	return t[a].x[cmp_] < t[b].x[cmp_];
}
inline void apply(int u , LL v){
	t[u].val += v;
	t[u].sum += v * t[u].sz;
	t[u].lazy += v;
}
inline void pushdown(int u){
	if(t[u].lazy){
		LL v = t[u].lazy;
		if(t[u].lc)
            apply(t[u].lc , v);
		if(t[u].rc)
            apply(t[u].rc , v);
		t[u].lazy = 0;
	}
}
inline void pushup(int u){
	Node &p = t[u];
	p.sz = 1;
	p.sum = p.val;
	if(p.lc)
		p.sz += t[p.lc].sz,
		p.sum += t[p.lc].sum;
	if(p.rc)
		p.sz += t[p.rc].sz,
		p.sum += t[p.rc].sum;
	for(int d = 0 ; d < K ; ++d){
		p.mn[d] = p.mx[d] = p.x[d];
		if(p.lc)
			p.mn[d] = min(p.mn[d] , t[p.lc].mn[d]),
			p.mx[d] = max(p.mx[d] , t[p.lc].mx[d]);
		if(p.rc)
			p.mn[d] = min(p.mn[d] , t[p.rc].mn[d]),
			p.mx[d] = max(p.mx[d] , t[p.rc].mx[d]);
	}
}
vector<int> pool;
inline void collect(int u){
	if(!u) return;
	pushdown(u);
	collect(t[u].lc);
	pool.push_back(u);
	collect(t[u].rc);
}
int build(int l , int r , int dep){
	if(l > r) return 0;
	int mid = (l + r) >> 1;
	cmp_ = dep % K;
	nth_element(pool.begin() + l , pool.begin() + mid , pool.begin() + r + 1 , cmp);
	int u = pool[mid];
	t[u].lc = build(l , mid - 1 , dep + 1);
	t[u].rc = build(mid + 1 , r , dep + 1);
	t[u].lazy = 0;
	pushup(u);
	return u;
}
void rebuild(int &u , int dep){
	pool.clear();
	collect(u);
	if(pool.empty()){
		u = 0;
		return;
	}
	u = build(0 , (int)pool.size() - 1 , dep);
}
int new_node(LL *x , LL v){
	tot += 1;
	for(int d = 0 ; d < K ; ++d){
		t[tot].x[d] = x[d];
		t[tot].mn[d] = t[tot].mx[d] = x[d];
	}
	t[tot].val = t[tot].sum = v;
	t[tot].sz = 1;
	t[tot].lazy = 0;
	t[tot].lc = t[tot].rc = 0;
	return tot;
}
void insert(int &u , int node , int dep){
	if(!u){
		u = node;
		return;
	}
	pushdown(u);
	int dim = dep % K;
	if(t[node].x[dim] < t[u].x[dim])
		insert(t[u].lc , node , dep + 1);
	else
		insert(t[u].rc , node , dep + 1);
	pushup(u);
	int lsz = t[u].lc ? t[t[u].lc].sz : 0;
	int rsz = t[u].rc ? t[t[u].rc].sz : 0;
	if(max(lsz , rsz) > ALPHA * t[u].sz)
		rebuild(u , dep);
}
inline void add(int u , LL *L , LL *R , LL v , int dep){
	if(!u) return;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag){
		apply(u , v);
		return;
	}
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return;
	pushdown(u);
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag)
		t[u].val += v;
	add(t[u].lc , L , R , v , dep + 1);
	add(t[u].rc , L , R , v , dep + 1);
	pushup(u);
}
LL query(int u , LL *L , LL *R , int dep){
	if(!u) return 0;
	bool flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].mn[d] < L[d] || t[u].mx[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag) return t[u].sum;
	for(int d = 0 ; d < K ; ++d)
		if(t[u].mn[d] > R[d] || t[u].mx[d] < L[d])
			return 0;
	pushdown(u);
	LL res = 0;
	flag = true;
	for(int d = 0 ; d < K ; ++d){
		if(t[u].x[d] < L[d] || t[u].x[d] > R[d]){
			flag = false;
			break;
		}
	}
	if(flag) res += t[u].val;
	res += query(t[u].lc , L , R , dep + 1);
	res += query(t[u].rc , L , R , dep + 1);
	return res;
}
int rt = 0;
int m;
LL lst = 0 , L[3] , R[3] , v , A[10];
int main(){
	scanf("%d%d" , &K , &m);
	while(m--){
		int op;
		scanf("%d" , &op);
		if(op == 1){
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &A[d]);
				A[d] ^= lst;
			}
			scanf("%lld" , &v);
			v ^= lst;
			int node = new_node(A , v);
			insert(rt , node , 0);
		}
		else if(op == 2){
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &L[d]);
				L[d] ^= lst;
			}
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &R[d]);
				R[d] ^= lst;
			}
			scanf("%lld" , &v);
			v ^= lst;
			add(rt , L , R , v , 0);
		}
		else{
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &L[d]);
				L[d] ^= lst;
			}
			for(int d = 0 ; d < K ; ++d){
				scanf("%lld" , &R[d]);
				R[d] ^= lst;
			}
			LL ans = query(rt , L , R , 0);
			printf("%lld\n" , ans);
			lst = ans;
		}
	}
	return 0;
}
```

## 参考资料与致谢

1. OI Wiki K-D Tree https://oi-wiki.org/ds/kdt/
2. 基于替罪羊树维护的 K-D Tree 复杂度证明 https://www.luogu.com.cn/article/shh0v8zb
3. P4148 简单题 https://www.luogu.com.cn/problem/P4148
4. P14312 【模板】K-D Tree https://www.luogu.com.cn/problem/P14312

由衷地感谢 @[fish_love_cat](https://www.luogu.com.cn/user/754021) 的指正和 @[MZMTab](https://www.luogu.com.cn/user/1046687) 的复杂度证明。
