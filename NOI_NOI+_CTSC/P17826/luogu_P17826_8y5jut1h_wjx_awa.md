闲话：应该没有那么难，式子比较好推，数据结构比较板（只要数据结构打多了其实打的很快的）。

> 题目描述：现在在平面上面有 $n$ 个柱子，每个柱子都有高度 $h_i$、宽度为 $1$ 且两两紧挨着。
>
> 会有若干次询问，会选出一个子区间 $[l,r]$，节点 $i\ (l \le i \le r)$ 上面的积水量定义为：
> $$\min\bigg( \max_{j = l}^i h_j,\max_{j = i}^r h_j \bigg) - h_i$$
>
> 称点 $i$ 被完全浸没当且仅当点 $i$ 的积水量不为 $0$。
>
> 现在有 $Q$ 次操作，每次进行区间覆盖、区间加法、区间查询有多少个节点没有被完全浸没、区间查询区间积水量总和。

看到这种题目存在区间覆盖、区间加法就一定是用线段树或者分块直接做，我们具体采用什么数据结构视我们需要维护什么而定。

而我们先对「区间查询有多少个节点没有被完全浸没」这一个来看如何量化。

为了方便，对于询问 $[l,r]$，我们令 $pre_i = \max_{j = l}^i h_j,suf_i = \max_{j = i}^r h_j$。

我们看到这种式子，前面项为对前缀最大值、后缀最大值取 $\min$，所以不难想到当 $i$ 为前缀最大值或后缀最大值时，$i$ 的积水量一定为 $0$。

所以我们只需要考虑计算下面式子的值：
$$
\sum_{i = l}^r \Big[ h_i = pre_i \Big] + \sum_{i = l}^r \Big[ h_i = suf_i \Big] - \sum_{i = l}^r \Big[ h_i = \max_{j = l}^r h_j \Big]
$$

即前缀最大值个数加后缀最大值个数减去全局最大值个数，意义就是若 $i$ 为前缀最大值或后缀最大值之一就加一。

若 $i$ 为全局最大值不难发现贡献出现了二，所以减去全局最大值个数就行。

我们现在考虑「区间积水量总和」如何量化。

就是直接拆开：
$$
\begin{aligned}
Ans &= \sum_{i = l}^r \bigg( \min\big(pre_i,suf_i\big) - h_i \bigg) \\
&= \sum_{i = 1}^r \bigg( \min\big( pre_i,suf_i \big) \bigg) - \sum_{i = l}^r h_i \\
\end{aligned}
$$

当然对于这个式子我们是不能直接进行操作的（至少我不会），唯一难点在于第一项，考虑如何求解。

发掘性质，我们追忆到随着 $i$ 的增大，前缀最大值单调不减、后缀最大值单调不增。

于是我们一定可以将原序列划分成三段：$[l,x),[x,y),[y,r]$，分别表示：
$$
\forall i\ (l \le i < x)\ suf_i > pre_i \\
\forall i\ (x \le i < y)\ suf_i = pre_i \\
\forall i\ (y \le i \le r)\ suf_i < pre_i
$$

只需要求和：
$$
\sum_{i = l}^{y - 1} pre_i + \sum_{i = y}^r suf_i
$$

我们注意到当 $i$ 满足 $pre_i = suf_i$ 的时候，这两个值只能都是 $\max_{j = l}^r h_j$，于是我们有了如下性质：

$$
\forall i\ (x \le i \le r)\ pre_i = \max_{j = l}^r h_j \\
\forall i\ (l \le i < y )\ suf_i = \max_{j = l}^r h_j
$$

于是我们直接统计：
$$
\sum_{i = l}^r (pre_i + suf_i)
$$

和原答案的唯一不同在于 $y \le i \le r$ 的 $i$ 多贡献了 $pre_i = \max_{j = l}^r h_j$，$l \le i < y$ 的 $i$ 多贡献了 $suf_i = \max_{j = l}^r h_j$。

于是我们称 $M = \max_{j = l}^r h_j$，通过对于上式减掉多余的贡献，得到：
$$
\begin{aligned}
\sum_{i = l}^r (pre_i + suf_i) - \sum_{i = l}^{y - 1} M - \sum_{i = y}^r M = \sum_{i = l}^r (pre_i + suf_i) - (r - l + 1) \cdot M
\end{aligned}
$$

于是我们只需要处理对于每一个位置，前缀最大值和后缀最大值的和就行了。

---

对于综上考虑，我们需要求出：区间为前缀最大值、为后缀最大值的个数，区间每个位置前缀最大值、后缀最大值的和。而对于这个，是一个线段树维护的经典问题，而接下来就是线段树如何处理的问题了，建议读者先自己思考。

我们对于线段树每个节点，记录：
- 区间最大值，区间和，区间最大值个数。
- 区间为区间前缀最大值个数、为后缀最大值个数，每个位置前缀最大值和，每个位置后缀最大值和。
- 若该节点不为叶子：
  - 则再记录右儿子区间内部，为当前节点区间的前缀最大值个数、每个位置前缀最大值和。
  - 同时记录左儿子区间内部，为当前节点区间的后缀最大值个数、每个位置的后缀最大值和。
- 同时维护修改懒标记和加法懒标记。

```cpp
struct TreeNode{
	int mx,      sum,   sl,                  sr,                   ans_sl,                                  ans_sr;
    // 区间最大值；区间和；区间每个位置前缀最大值和；区间每个位置后缀最大值和；右子区间内部受左子区间影响的每个位置前缀最大值和；左子区间受右子区间影响的每个位置的后缀最大值和
	int tag_seg,   tag_add;
    // 区间覆盖标记；区间加法标记
	int mxcnt,      cl,                cr,               ans_cl,                               ans_cr,                            len;
    // 区间最大值个数；区间为前缀最大值个数；区间为后缀最大值个数；右子区间内部受左子区间影响的为前缀最大值个数；左子区间受右子区间影响的为后缀最大值个数；区间总长度
} tree[800005];
```

对于下放区间修改标记和区间加法标记是简单的：

```cpp
void pushtag_seg(int rt,int v){
	tree[rt].tag_seg = v;
	tree[rt].tag_add = 0;
	tree[rt].mx = v;
	tree[rt].sum = tree[rt].len * v;
	tree[rt].mxcnt = tree[rt].len;
	tree[rt].cl = tree[rt].cr = tree[rt].len;
	tree[rt].sl = tree[rt].sr = tree[rt].len * v;
	if (tree[rt].len > 1){
		int ls = (tree[rt].len + 1) / 2, rs = (tree[rt].len) / 2;
		tree[rt].ans_cl = rs;
		tree[rt].ans_cr = ls;
		tree[rt].ans_sl = rs * v;
		tree[rt].ans_sr = ls * v;
	}
}

void pushtag_add(int rt,int v){
	if (tree[rt].tag_seg != -1)
		pushtag_seg(rt,tree[rt].tag_seg + v);
	else{
		tree[rt].tag_add += v;
		tree[rt].mx += v;
		tree[rt].sum += tree[rt].len * v;
		tree[rt].sl += tree[rt].len * v;
		tree[rt].sr += tree[rt].len * v;
		if (tree[rt].len > 1){
			int ls = (tree[rt].len + 1) / 2, rs = tree[rt].len / 2;
			tree[rt].ans_sl += rs * v;
			tree[rt].ans_sr += ls * v;
		}
	}
}

void pushdown(int rt){
	if (tree[rt].tag_seg != -1)
		pushtag_seg(rt << 1,tree[rt].tag_seg),
		pushtag_seg(rt << 1 | 1,tree[rt].tag_seg),
		tree[rt].tag_seg = -1;
	if (tree[rt].tag_add)
		pushtag_add(rt << 1,tree[rt].tag_add),
		pushtag_add(rt << 1 | 1,tree[rt].tag_add),
		tree[rt].tag_add = 0;
}
```

但是在统计答案的时候，我们不能单一的把线段树的每个区间独立起来去考虑，因为对于一个点，可能它在当前区间是前缀最大值，但是如果再算上这个区间之前的所有值可能就不是了。

所以我们首先把每个区间提取出来。

```cpp
vector <int> nd;
void qry(int rt,int L,int R,int l,int r){
	if (l <= L && R <= r) return nd.push_back(rt), void();
	int mid = (L + R) >> 1;
	pushdown(rt);
	if (l <= mid) qry(rt << 1,L,mid,l,r);
	if (mid < r ) qry(rt << 1 | 1,mid + 1,R,l,r);
	pushup(rt);
}
```

这个时候，我们需要处理「对于当前节点管辖区间，若之前的前缀最大值时 $v$，这个区间内的『每个位置前缀最大值之和』和『为前缀最大值的位置个数』」。

我们考虑在线段树上二分，分为多种情况，根据**顺序从上到下依次考虑**：
- 若当前区间最大值不足 $v$，则为前缀最大值位置个数为 $0$，每个位置前缀最大值之和为 $v \times len$。
- 若当前区间的最大值为 $v$，则为前缀最大值的个数为区间内前缀最大值个数，每个位置前缀最大值之和为 $v \times len$。
- 若当前节点为叶子结点，则为前缀最大值个数是 $1$，每个位置前缀最大值之和为区间最大值。
- 然后如果上面都不行，则进行递归：
  - 若左儿子区间最大值不足 $v$，则左区间最大值位置个数为 $0$，每个位置前缀最大值之和为 $len_{ls} \times v$，对于右儿子进行递归，把左右区间的答案合并（即对应的累加即可）。
  - 若左儿子区间最大值为 $v$，则左区间最大值位置个数为左区间内部为前缀最大值个数，每个位置的前缀最大值之和为 $len_{ls} \times v$，然后同上。
  - 否则现在只能是左儿子区间最大值大于 $v$ 了，对左儿子进行递归，右儿子的贡献就是我们上述的「右儿子区间内部，为当前节点区间的前缀最大值个数、每个位置前缀最大值和」，统计的时候对左右区间答案合并（即对应的答案累加）。

与此同时需要另外一个类似的函数，统计「对于当前节点管辖区间，若后面的后缀最大值为 $v$，这个区间『每个位置后缀最大值之和』和『为后缀最大值的位置个数』」，过程类似于上面。

于是我们这个函数的复杂度是 $\log n$ 的。

```cpp
pair <int,int> ql(int rt,int v){
	if (tree[rt].mx <= v){
		int cnt = (tree[rt].mx == v) ? tree[rt].mxcnt : 0;
		return {cnt,v * tree[rt].len};
	}
	if (tree[rt].len == 1)
		return {1,tree[rt].mx};
	pushdown(rt);
	if (tree[rt << 1].mx > v){
		auto ls = ql(rt << 1,v);
		return {ls.first + tree[rt].ans_cl,ls.second + tree[rt].ans_sl};
	} else{
		int cntl = (tree[rt << 1].mx == v) ? tree[rt << 1].mxcnt : 0;
		auto rs = ql(rt << 1 | 1,v);
		return {cntl + rs.first,tree[rt << 1].len * v + rs.second};
	}
}

pair <int,int> qr(int rt,int v){
	if (tree[rt].mx <= v){
		int cnt = (tree[rt].mx == v) ? tree[rt].mxcnt : 0;
		return {cnt,v * tree[rt].len};
	}
	if (tree[rt].len == 1)
		return {1,tree[rt].mx};
	pushdown(rt);
	if (tree[rt << 1 | 1].mx > v){
		auto rs = qr(rt << 1 | 1,v);
		return {rs.first + tree[rt].ans_cr,rs.second + tree[rt].ans_sr};
	} else{
		int cntr = (tree[rt << 1 | 1].mx == v) ? tree[rt << 1 | 1].mxcnt : 0;
		auto ls = qr(rt << 1,v);
		return {ls.first + cntr,ls.second + v * tree[rt << 1 | 1].len};
	}
}

// tips: 对于上面两个函数的 pair <int,int> 都是：
//  first : 为前/后缀最大值个数
//  second: 为每个位置前/后缀最大值之和
``` 

然后对于 pushup 函数，同样借助上面这两个函数处理即可。

```cpp
void pushup(int rt){
	tree[rt].mx = max(tree[rt << 1].mx,tree[rt << 1 | 1].mx);
	tree[rt].mxcnt = 0;
	if (tree[rt].mx == tree[rt << 1].mx) tree[rt].mxcnt += tree[rt << 1].mxcnt;
	if (tree[rt].mx == tree[rt << 1 | 1].mx) tree[rt].mxcnt += tree[rt << 1 | 1].mxcnt;
	tree[rt].sum = tree[rt << 1].sum + tree[rt << 1 | 1].sum;
	auto ls = ql(rt << 1 | 1, tree[rt << 1].mx);
	tree[rt].ans_cl = ls.first;
	tree[rt].ans_sl = ls.second;
	tree[rt].cl = tree[rt << 1].cl + ls.first;
	tree[rt].sl = tree[rt << 1].sl + ls.second;
	auto rs = qr(rt << 1, tree[rt << 1 | 1].mx);
	tree[rt].ans_cr = rs.first;
	tree[rt].ans_sr = rs.second;
	tree[rt].cr = tree[rt << 1 | 1].cr + rs.first;
	tree[rt].sr = tree[rt << 1 | 1].sr + rs.second;
}
```

别忘了我们最开始用这两个辅助函数是为了干什么的，在统计答案的时候，对于区间正着扫一遍，倒着扫一遍，然后直接根据上述公式计算答案就行，给出主函数：

```cpp
signed main(){
	cin >> n >> Q;
	for (int i = 1;i <= n;++i)
		cin >> h[i];
	build(1,1,n);
	while (Q--){
		int opt; cin >> opt;
		if (opt == 1){
			int x,y; cin >> x >> y;
			update_seg(1,1,n,x,x,y);
		} else if (opt == 2){
			int l,r,x; cin >> l >> r >> x;
			update_seg(1,1,n,l,r,x);
		} else if (opt == 3){
			int l,r,x; cin >> l >> r >> x;
			update_add(1,1,n,l,r,x);
		} else if (opt == 4 || opt == 5){
			int l,r; cin >> l >> r;
			nd.clear();
			qry(1,1,n,l,r);
			int mx = -1,cnt = 0,sumh = 0;
			for (auto rt : nd){
				if (tree[rt].mx > mx)
					mx = tree[rt].mx, cnt = tree[rt].mxcnt;
				else if (tree[rt].mx == mx)
					cnt += tree[rt].mxcnt;
				sumh += tree[rt].sum;
			}
			int pre = -1,cntl = 0,suml = 0;
			for (auto rt : nd){
				auto res = ql(rt,pre);
				cntl += res.first;
				suml += res.second;
				pre = max(pre,tree[rt].mx);
			}
			int suf = -1,cntr = 0,sumr = 0;
			for (int i = nd.size() - 1;i >= 0;--i){
				int rt = nd[i];
				auto res = qr(rt,suf);
				cntr += res.first;
				sumr += res.second;
				suf = max(suf,tree[rt].mx);
			}
			if (opt == 4) cout << cntl + cntr - cnt;
			else cout << suml + sumr - mx * (r - l + 1) - sumh;
			cout << '\n';
		}
	}
}
```

而剩下的，因为我们已经打好了因每个题目不同的 pushtag 和 pushup 函数，所以直接用板子即可，对于建树无需多言。

```cpp
void build(int rt,int l,int r){
	tree[rt].len = r - l + 1;
	tree[rt].tag_seg = -1; tree[rt].tag_add = 0;
	if (l == r){
		tree[rt].mx = h[l];
		tree[rt].mxcnt = 1;
		tree[rt].sum = h[l];
		tree[rt].cl = 1;
		tree[rt].sl = h[l];
		tree[rt].cr = 1;
		tree[rt].sr = h[l];
		return ;
	}
	int mid = (l + r) >> 1;
	build(rt << 1,l,mid);
	build(rt << 1 | 1,mid + 1,r);
	pushup(rt);
}

void update_seg(int rt,int L,int R,int l,int r,int v){
	if (l <= L && R <= r) return pushtag_seg(rt,v);
	int mid = (L + R) >> 1;
	pushdown(rt);
	if (l <= mid) update_seg(rt << 1,L,mid,l,r,v);
	if (mid < r ) update_seg(rt << 1 | 1,mid + 1,R,l,r,v);
	pushup(rt);
}

void update_add(int rt,int L,int R,int l,int r,int v){
	if (l <= L && R <= r) return pushtag_add(rt,v);
	int mid = (L + R) >> 1;
	pushdown(rt);
	if (l <= mid) update_add(rt << 1,L,mid,l,r,v);
	if (mid < r ) update_add(rt << 1 | 1,mid + 1,R,l,r,v);
	pushup(rt);
}
```

而对于总的时间复杂度，因为每次线段树遍历到节点个数是 $\log n$ 的，每次 pushup 都是 $\log n$ 的，所以总时间复杂度为 $O(Q \log^2 n)$，然后建树为 $O(n \log n)$，所以是 $O(n \log n + Q \log^2 n)$。

个人比较菜，感觉修改影响不大，也许可以均摊？我不知道，反正这个能过。
