Ynoi 可爱。

求出所有子树的子树补信息，也就是只有这个点子树中的点不在集合内，想到分治。

我们先把整棵树拍到 DFS 序上，那么对于区间 $[l,r]$，我们应该处理子树对应 DFS 区间完全包含于 $[l,r]$ 的节点的子树补信息。考虑 $[l,r]$ 的两个子区间 $[l,mid]$ 和 $[mid + 1,r]$。

- 如果一个节点的子树区间包含于这两个之一，继续分下去处理。
- 那么我们在当前就只需要维护跨过 $mid$ 的节点的答案。

在树上两个节点的子树 DFS 区间具有十分美好的性质，他们要么不交，要么包含。由于他们都包含点 $mid$，所以所有跨过 $mid$ 的区间呈现包含关系。

这样说明我们可以维护左右端点两个指针，直接扫就可以了，每一层上的复杂度是 $\Theta(n)$ 的，总体复杂度是 $\Theta(n\log n)$ 的。

考虑加入次数的限制，每一层每个点至多在被扫和分治的过程中分别被加入一次，上界是 $2n\log n$ 次，可以通过本题。

如何找到跨过 $mid$ 的所有区间？考虑 vector 直接暴力，处理的时候把符合条件的分别存进两个子区间的 vector 里即可。

因为每一个区间在每一层之多被存进一个 vector 里面，所以还是 $\Theta(n\log n)$ 的。

给出分治函数的实现。

```cpp
inline void solve (const std :: vector < pii > a ,int l ,int r) {
	if (a.empty ()) return ;
	if (l == r) return std :: cout << "=" << cor[l] ,void () ;
	int mid = l + r >> 1 ;
	std :: vector < pii > ls ,rs ;
	ls.clear () ,rs.clear () ;
	int curl = l - 1 ,curr = r + 1 ;
	for (auto it = a.begin () ; it != a.end () ; it ++) {
		int fi = it -> first ,se = it -> second ;
		if (se <= mid) ls.emplace_back (mk (fi ,se)) ;
		else if (fi > mid) rs.emplace_back (mk (fi ,se)) ;
		else {
			while (curl < fi - 1) std :: cout << "+" << cor[++ curl] ;
			while (curr > se + 1) std :: cout << "+" << cor[-- curr] ;
			std :: cout << "=" << cor[fi] ;
		}
	} 
	while (curl >= l) { putchar ('-') ; curl -- ;}
	while (curr <= r) { putchar ('-') ; curr ++ ;}
	while (curl < mid) std :: cout << "+" << cor[++ curl] ;
	solve (rs ,mid + 1 ,r) ;
	while (curl >= l) { putchar ('-') ; curl -- ;}
	while (curr > mid + 1) std :: cout << "+" << cor[-- curr] ;
	solve (ls ,l ,mid) ;
	while (curr <= r) { putchar ('-') ; curr ++ ;}
}
```
