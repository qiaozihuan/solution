## 前言

好难的题。

被 [Starrykiller](https://www.luogu.com.cn/user/235125) 姐姐手把手教会了，喜欢姐姐喵。

## 正文

### Part 1 观察

$O(n^2+\dfrac{n^3}{w})$ 显然。只需要把第一项关系建出来，两两枚举直接跑传递闭包就行。

可以发现传递闭包是个瓶颈，所以要想办法减小复杂度。

仔细观察可以发现，这张图不是一般的图啊。

#### 性质 1

对于任意两名选手 $u,v$，$u$ 与 $v$ 间一定有连边。或者说，该图是一张**竞赛图**。

证明：首先，$u$ 和 $v$ 的三项排名不可能有任意一项相同（题目保证为排列）。对于每一项竞赛只能有 $u$ 排名更高和 $v$ 排名更高两种情况，根据鸽巢原理，至少有一个情况出现两次，于是得证。

#### 性质 2

该图缩完点后，对缩完点的图跑传递闭包，不会增加边。

证明：显然缩完点之后仍是一张竞赛图。那么若存在边 $u \rightarrow v$，$v \rightarrow w$。则：

+ 根据竞赛图的性质，必有 $u \rightarrow w$ 或 $w \rightarrow u$。
+ 由于缩完点了，$w \rightarrow u$ 一定不存在，所以只能有 $u \rightarrow w$。
+ 归纳可得该结论。

### Part 2 维护&实现

根据上述结论，我们不再需要传递闭包，现在的问题就是找出 SCC。

那 SCC 怎么找呢？有一个非常巧妙的方法。

我们可以把 $<$ 和 $>$ 重载，比较两个选手，然后进行排序，把同一个 SCC 里的判为相等。

其实我也不知道 `sort` 会 UB 的原理（猜测是因为这样的 $>$ 和 $<$ 不具有传递性），但是能过。手写排序还是最保险的。

然后就是排完序怎么找 SCC 了，我们声称：对于一个位置 $j$，找到最左边比它大的 $i$，则 $[i, j]$ 都属于同一个 SCC。因为排完序以后其实自带一个向左连的链，有向右的边自然就会成一个环。

那怎么找呢？对于一个位置 $j$，分三种情况讨论，枚举每两个竞赛都比它排名高的人的最左位置。这可以 CDQ 分治。由于是排列，值域树状数组维护前缀 $\min$ 即可。

然后就得到了 $n$ 个区间，把这些区间存下来排序，对左端点扫描线，根据单调性，只要维护一个指针不断向右扩展，在扩展的过程中用并查集合并就可以了。

代码长但细节不多，一发通过，好诶。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n, q, f[500005], nid[500005], L1[500005], L2[500005], L3[500005]; 
struct node{
	int a, b, c, id;
	bool operator < (node v) const {
		int p1 = (this -> a < v.a);
		int p2 = (this -> b < v.b);
		int p3 = (this -> c < v.c);
		return (p1 + p2 + p3) < 2;
	}
	bool operator > (node v) const {
		int p1 = (this -> a < v.a);
		int p2 = (this -> b < v.b);
		int p3 = (this -> c < v.c);
		return (p1 + p2 + p3) > 1;
	}
}a[500005], tmp[500005];
int lowbit(int x){
	return x & -x;
}
struct BIT{
	int n, tr[500005];
	vector<int> used;
	void upd(int u, int x){
		for (; u <= n; u += lowbit(u)){
			if (tr[u] > x){
				tr[u] = x;
				used.emplace_back(u); 
			}
		}
	}
	int qry(int u){
		int res = 1145141919;
		for (; u; u -= lowbit(u))
			res = min(res, tr[u]);
		return res;
	}
	void clr(){
		for (auto u : used)
			tr[u] = 1145141919;
		used.clear();
	}
}Bit;
int find(int x){
	if (f[x] == x)
		return x;
	return f[x] = find(f[x]);
}
void merge(int u, int v){
	int fu = find(u), fv = find(v);
	f[fu] = fv;
}
vector< pair<int, int> > ran;
int pos = -1, r = 0;
bool cmp1(node u, node v){
	return u.a < v.a;
}
bool cmp2(node u, node v){
	return u.b < v.b;
}
void CDQ12(int l, int r){
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	CDQ12(l, mid);
	CDQ12(mid + 1, r);
	vector<node> vec, vvec;
	for (int i = l; i <= mid; i++)
		vec.emplace_back(a[i]);
	for (int i = mid + 1; i <= r; i++)
		vvec.emplace_back(a[i]);
	sort(vec.begin(), vec.end(), cmp1);
	sort(vvec.begin(), vvec.end(), cmp1);
	auto it = vec.begin(), iit = vvec.begin();
	while (iit != vvec.end()){
		while (it != vec.end() && it -> a <= iit -> a){
			Bit.upd(it -> b, nid[it -> id]);
			++it;
		}
		L1[nid[iit -> id]] = min(L1[nid[iit -> id]], Bit.qry(iit -> b));
		++iit;
	}
	Bit.clr();
}
void CDQ13(int l, int r){
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	CDQ13(l, mid);
	CDQ13(mid + 1, r);
	vector<node> vec, vvec;
	for (int i = l; i <= mid; i++)
		vec.emplace_back(a[i]);
	for (int i = mid + 1; i <= r; i++)
		vvec.emplace_back(a[i]);
	sort(vec.begin(), vec.end(), cmp1);
	sort(vvec.begin(), vvec.end(), cmp1);
	auto it = vec.begin(), iit = vvec.begin();
	while (iit != vvec.end()){
		while (it != vec.end() && it -> a <= iit -> a){
			Bit.upd(it -> c, nid[it -> id]);
			++it;
		}
		L2[nid[iit -> id]] = min(L2[nid[iit -> id]], Bit.qry(iit -> c));
		++iit;
	}
	Bit.clr();
}
void CDQ23(int l, int r){
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	CDQ23(l, mid);
	CDQ23(mid + 1, r);
	vector<node> vec, vvec;
	for (int i = l; i <= mid; i++)
		vec.emplace_back(a[i]);
	for (int i = mid + 1; i <= r; i++)
		vvec.emplace_back(a[i]);
	sort(vec.begin(), vec.end(), cmp2);
	sort(vvec.begin(), vvec.end(), cmp2);
	auto it = vec.begin(), iit = vvec.begin();
	while (iit != vvec.end()){
		while (it != vec.end() && it -> b <= iit -> b){
			Bit.upd(it -> c, nid[it -> id]);
			++it;
		}
		L3[nid[iit -> id]] = min(L3[nid[iit -> id]], Bit.qry(iit -> c));
		++iit;
	}
	Bit.clr();
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++)
		f[i] = i;
	for (int i = 1; i <= n; i++){
		cin >> a[i].a;
		a[i].id = i;
	}
	for (int i = 1; i <= n; i++){
		cin >> a[i].b;
	}
	for (int i = 1; i <= n; i++){
		cin >> a[i].c;
	}
	memset(Bit.tr, 0x3f, sizeof Bit.tr);
	sort(a + 1, a + 1 + n);
	for (int i = 1; i <= n; i++)
		nid[a[i].id] = i;
	Bit.n = n;
	memset(L1, 0x3f, sizeof L1);
	memset(L2, 0x3f, sizeof L2);
	memset(L3, 0x3f, sizeof L3);
	CDQ12(1, n);
	CDQ13(1, n);
	CDQ23(1, n);
	for (int i = 1; i <= n; i++){
		if (min(min(L1[i], L2[i]), L3[i]) < i)
			ran.emplace_back(make_pair(min(min(L1[i], L2[i]), L3[i]), i));
	}
	sort(ran.begin(), ran.end());
	for (int i = 1; i <= n; i++){
		while (pos + 1 < ran.size() && ran[pos + 1].first == i){
			++pos;
			while (r < ran[pos].second){
				merge(r, r + 1);
				++r;
			}
		}
		r = max(r, i + 1);
	}
	cin >> q;
	while (q--){
		int l, r;
		cin >> l >> r;
		if (find(nid[l]) == find(nid[r]) || a[nid[l]] > a[nid[r]])
			cout << "TAK\n";
		else
			cout << "NIE\n";
	}
	return 0;
}
```
::::

## 结语

>可是啊 我却
>
>却愿意 去相信
>
>最渺小 最微弱 最柔软 最无畏 的你
>
>用尽了 全力
>
>努力地 去回应
>
>再无边 再无尽 再无解 总有一线生机
>
>光亮你自己
>
>:::align{right}
>——《光亮》

夜的尽头是黎明。
