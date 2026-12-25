考虑如果我们枚举哪个数没有出现过，那么这个数会在区间里面出现了若干次（不妨记为 $k$），分别是 $p_0=l \le p_1<p_2<\dots <p_k \le r=p_{k+1}$，那么 $\max_{i=1}^k\{p_{i+1}-p_i-1\}$ 就是这个数的答案。

对于 $p_1,\dots ,p_{k-1}$ 而言，它们的 $p_{i+1}-p_i-1$ 都是固定的，这些数都满足，它们下一次出现的位置在 $r$ 左边。记 $a_i$ 上一次出现的位置为 $lst_i$，下一次出现的位置为 $nxt_i$（假定都存在），不妨把 $i \in [l,r]$ 的 $i$ 分为三类：

- 第一类，$nxt_i \le r$，那么我们只需要查询 $nxt_i-i-1$ 的 $\max$ 即可。这个可以用主席树，或者离线下来扫描线，对于扫描到的 $i$，在 $lst_i$ 处插入一个 $i-lst_i-1$，最后查询区间 $\max$ 即可，用树状数组可以实现。

- 第二类，$nxt_i>r$，那么此时区间的右端点就变成了 $r$，我们就要查询 $r-i-1$ 的 $\max$。那么我们需要使得 $i$ 最小，也就是说，我们要查询一个区间在所有数**最后一次出现的位置中，最小的那个**。这个可以离线下来按照右端点扫描线，然后用 set 或者线段树维护（不建议用 set，会被卡常）。

- 第三类，$lst_i<l$。容易发现如果把序列翻转这种情况和上面那种就一样了，一样的用线段树维护最后一次出现位置的最值即可。

对于第二、三种情况，用可持久化线段树也是可以的，只不过这题不强制在线而且有点卡常，所以建议离线下来。时间复杂度 $O(n \log n)$。

### Code：

```c++
#include <bits/stdc++.h>
using namespace std;
int n, m, l, r, a[2000010], lst[2000010], ans[2000010];
struct Query{
	int l, id;
};
vector <Query> ask[2000010], rev[2000010];
struct BIT{
	int d[2000010];
	void clear(){
		for (int i=1; i<=n; i++) d[i] = 0;
	}
	void add(int p, int x){
		for (; p; p-=p&-p) d[p] = max(d[p], x);
	} 
	int query(int p){
		int ret = 0;
		for (; p<=n; p+=p&-p) ret = max(ret, d[p]);
		return ret;
	}
}S;
inline int read(){
	int s=0, w=1; char ch=getchar();
	while (ch<'0' || ch>'9'){
		if (ch=='-') w=-1; ch=getchar();
	}
	while (ch>='0' && ch<='9'){
		s=(s<<3)+(s<<1)+(ch^48); ch=getchar();
	}
	return s*w;
}
struct segment{
	#define lc(x) x<<1
	#define rc(x) x<<1|1
	int mn[8000010], mx[8000010];
	void clear(int sz){
		for (int i=1; i<=sz; i++) mx[i] = 0, mn[i] = 1e9;
	}
	void pushup(int k){
		mx[k] = max(mx[lc(k)], mx[rc(k)]);
		mn[k] = min(mn[lc(k)], mn[rc(k)]);
	}
	void modify(int k, int l, int r, int x, int y){
		if (l == r){
			if (y == 1) mx[k] = mn[k] = l;
			else mx[k] = 0, mn[k] = 1e9;
			return ;
		}
		int mid = l + r >> 1;
		if (x <= mid) modify(lc(k), l, mid, x, y);
		else modify(rc(k), mid+1, r, x, y);
		pushup(k);
	}
	int querymax(int k, int l, int r, int x, int y){
		if (x <= l && r <= y) return mx[k];
		int mid = l + r >> 1, ret = 0;
		if (x <= mid) ret = max(ret, querymax(lc(k), l, mid, x, y));
		if (y > mid) ret = max(ret, querymax(rc(k), mid+1, r, x, y));
		return ret;
	}
	int querymin(int k, int l, int r, int x, int y){
		if (x <= l && r <= y) return mn[k];
		int mid = l + r >> 1, ret = 1e9;
		if (x <= mid) ret = min(ret, querymin(lc(k), l, mid, x, y));
		if (y > mid) ret = min(ret, querymin(rc(k), mid+1, r, x, y));
		return ret;
	}
}T;
int main(){
	n=read(), m=read();
	for (int i=1; i<=n; i++){
		a[i]=read();
	}
	for (int i=1; i<=m; i++){
		l=read(), r=read();
		ask[r].push_back((Query){l, i});
		rev[l].push_back((Query){r, i});
	}
	T.clear(n*4);
	for (int i=1; i<=n; i++){
		if (lst[a[i]]){
			S.add(lst[a[i]], i-lst[a[i]]-1);
			T.modify(1, 1, n, lst[a[i]], 0);
		}
		lst[a[i]] = i;
		T.modify(1, 1, n, i, 1);
		for (int j=0; j<ask[i].size(); j++){
			int l = ask[i][j].l, id = ask[i][j].id;
			ans[id] = max(ans[id], S.query(l));
			ans[id] = max(ans[id], i - T.querymin(1, 1, n, l, i));
		}
	}
	T.clear(n*4);
	memset(lst, 0, sizeof(lst));
	for (int i=n; i>=1; i--){
		if (lst[a[i]]){
			T.modify(1, 1, n, lst[a[i]], 0);
		}
		lst[a[i]] = i;
		T.modify(1, 1, n, i, 1);
		for (int j=0; j<rev[i].size(); j++){
			int r = rev[i][j].l, id = rev[i][j].id;
			ans[id] = max(ans[id], T.querymax(1, 1, n, i, r) - i);
		}
	}
	for (int i=1; i<=m; i++){
		printf ("%d\n", ans[i]);
	}
	return 0;
}
```
