kdt 板题为啥没有二进制分组做法啊。

你们都会证替罪羊树式重构的 kdt 的时间复杂度吗？事实上有一些操作这么写的复杂度是错的，或者对重构系数的要求很严格，或者常数很大。

二进制分组写法更好写（其实代码长一些，但是大家应该都不常写替罪羊树吧，所以它好记很多）。时间复杂度是明确的。建树复杂度 $O(n\log^2n)$，查询复杂度仍然是 $O(n\sqrt{n})$。

这里稍微讲一下为啥查询复杂度仍然是 $O(n\sqrt{n})$。我们都知道不带修的 kdt 区间查询复杂度为 $O(n\sqrt{n})$，所以这等价于证明 $\nexists x, y|x+y=n \land x\sqrt{x}+y\sqrt{y} > n\sqrt{n}$。仿照琴生不等式的结论，这等价于证明 $f(x)=\sqrt{x}$ 是上凸的。根据初等导数知识可以得知这一点成立，所以它的复杂度也成立。

然后还有一点是 kdt 不一定要写成平衡树的样子。写成线段树，把每个点挂在叶子其实更好写（不用判存不存在左右儿子，而且大家往往对线段树更熟悉）。不过这样要开八倍空间，空间常数是两倍，加上二进制分组的常数可能比较大。所以这个就看大家取舍，两者其实都差不多。

注意这题稍微有点卡空间。注意在二进制分组中，合并的时候把另一棵树的空间释放掉，不然极端情况下会对空间复杂度贡献 $2$ 的系数。

**二进制分组才是时代趋势。大家不要再写替罪羊式重构了！**

```cpp
namespace KD_Tree {

#define lc (u << 1) 
#define rc (u << 1 | 1) 

const int K = 2; 

inline bool cmpx(const int& lsh, const int& rsh) {
	return nd[lsh].x < nd[rsh].x; 
} 
inline bool cmpy(const int& lsh, const int& rsh) {
	return nd[lsh].y < nd[rsh].y; 
} 

int xll, yll, xrr, yrr; 
inline bool check(const array<int, 2>& mn, const array<int, 2>& mx) {
	return xll <= mn[0] && mx[0] <= xrr && yll <= mn[1] && mx[1] <= yrr; 
} 
inline bool unchk(const array<int, 2>& mn, const array<int, 2>& mx) {
	return xll > mx[0] || xrr < mn[0] || yll > mx[1] || yrr < mn[1]; 
}

class static_kdt {
	private : 
	int n; 
	vector<int>id; 
	vector<array<int, 2> >mn, mx; 
	vector<int>sum; 
	inline void push_up(int u) {
		sum[u] = sum[lc] + sum[rc]; 
		rep(t, 0, 1) 
			mn[u][t] = min(mn[lc][t], mn[rc][t]), 
			mx[u][t] = max(mx[lc][t], mx[rc][t]); 
	} 
	void init_dfs(int d, int u, int l, int r) {
		if (l == r) {
			sum[u] = nd[id[l]].val; 
			mn[u][0] = mx[u][0] = nd[id[l]].x; 
			mn[u][1] = mx[u][1] = nd[id[l]].y; 
			return; 
		} 
		int mid = (l + r) >> 1; 
		nth_element(id.begin() + l, id.begin() + mid, id.begin() + r + 1, d ? cmpy : cmpx); 
		init_dfs(d ^ 1, lc, l, mid); 
		init_dfs(d ^ 1, rc, mid + 1, r); 
		push_up(u); 
	} 
	public : 
	void release() {
		vector<int>(0).swap(id); 
		vector<array<int, 2> >(0).swap(mn); 
		vector<array<int, 2> >(0).swap(mx); 
		vector<int>(0).swap(sum); 
	}
	void Build(vector<int>&nid) {
		n = nid.size(); 
		id.resize((n << 3) + 5, 0); 
		mn.resize((n << 3) + 5, { 0, 0 }); 
		mx.resize((n << 3) + 5, { 0, 0 }); 
		sum.resize((n << 3) + 5, 0); 
		
		rep(i, 1, n) id[i] = nid[i - 1]; 
		init_dfs(0, 1, 1, n); 
	}
	int Query(int u = 1) {
		if (unchk(mn[u], mx[u])) 
			return 0; 
		if (check(mn[u], mx[u])) 
			return sum[u]; 
		return Query(lc) + Query(rc); 
	}
}tr[30]; 

vector<int>data; 
int top; 
int fr[N], siz[N]; 
void set_tree(int x) {
	vector<int>nid; 
	rep(i, fr[x], (int)(data.size()) - 1)
		nid.emplace_back(data[i]); 
	tr[x].Build(nid); 
}
void merge() {
	tr[top].release(); 
	siz[-- top] <<= 1; 
	set_tree(top); 
} 
void insert(int x) {
	siz[++ top] = 1; 
	fr[top] = data.size(); 
	data.emplace_back(x); 
	set_tree(top); 
	while (siz[top] == siz[top - 1]) 
		merge(); 
	
}
int query() {
	int res = 0; 
	rep(i, 1, top) 
		res += tr[i].Query(); 
	return res; 
}

#undef lc
#undef rc

} // namespace KD_Tree; 
```
