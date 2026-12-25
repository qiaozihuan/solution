感觉有点意思的题。以一个参赛者的视角展开思考。

首先看到 $f_i$ 不降，很诡异啊！  
然后题目要求一个区间的权值最小值。然后开始尝试有没有一些奇妙的性质。

首先，看看区间相交或相离或包含的时候有没有一些性质。  
注意到两个区间 $A \subseteq B$ 的时候，$B$ 一定不会成为答案。

证明很显然，利用 $f$ 不降的性质，仅考虑 $A,B$ 共有部分（也就是 $A$）的贡献就可以比出来大小。

然后进一步思考。考虑对于每一个右端点 $i$，算出以其为合法区间右端点的**最大的**左端点。（由上，左端点更小不会成为答案）

这里从 $1$ 到 $n$ 枚举 $i$。考虑颜色的限制。  
记 $last_i$ 为 $c_i$ 左一次出现的位置。特别地，如果没有，那么为 $0$。记 $first_i$ 表示这种颜色第一次出现的位置。  
考虑在移动的过程中，维护（标记）一些不能成为左端点的位置。

首先，$c_i$ 如果不是*这种颜色最右边的位置*，那么 $i$ 一定不会是一个合法的右端点。  
对于这种情况，我们**相较于上一次标记颜色 $c_i$** 的时候，需要 ban 掉 $[last_i+1, i]$。这一个区间的位置不能成为合法的左端点。

否则，$i$ 可能成为一个合法的右端点。相较于上一次，那些被 ban 掉的点会重新有成为左端点的可能。同时，某一个 $r$（大于等于 $ i$）作为右端点时，一定不能让左端点在 $first_{c_i}, i$ 之间。否则 $c_i$ 就有的在里面，有的在外面了。

上面说的可能有一些绕。这种怎么说呢，对“扫描线”熟悉的同志们应该是可以有这个感觉的。

当然可以画图手玩样例，试试左端点可能的取值。这里就不详细展开了。

然后上面这个过程是可以线段树二分维护的。

接下来是如何利用每一个可能成为答案的区间（$[L_i, i]$），求出最终的答案。

我们有一个观察，就是这些区间在**去除包含关系**之后**两两不交**。

考虑反证。若两个区间 $A,B$ 相交，设左端点较大的为 $A$，那么由合法区间的限制，$B$ 的外面不会出现 $A\cap B$ 内的颜色。也就是说，$A \setminus (A \cap B)$ 内部是不会有 $A\cap B$ 内的颜色的。  
于是，$A \setminus (A \cap B)$ 也是一个合法区间。  
这与 $A$ 求得左端点是最大的性质矛盾。故得证。

然后需要做的事情，就是枚举每个区间，花费区间长度的时间代价求出每个答案，取最小值，输出。这个过程由上面是线性的。

总时间复杂度 $O(n\log n)$。

:::info[code]
```cpp
/*
Make Hefei Great Again!
Make ZKDFZ Great (Again???)!
*/
#include <bits/stdc++.h>
using namespace std;

// #define filename "interval8" 
#define FileOperations() freopen(filename".in", "r", stdin), freopen(filename".out", "w", stdout)
//#define multi_cases 1

#define inf 0x3f3f3f3f
#define Linf 0x3f3f3f3f3f3f3f3f
#define pii pair<int, int> 
#define ull unsigned long long
#define all(v) v.begin(), v.end()
#define upw(i, a, b) for(int i = (a); i <= (b); ++i)
#define dnw(i, a, b) for(int i = (a); i >= (b); --i)

template<class T> bool vmax(T &a, T b) { return b > a ? a = b, true : false; }
template<class T> bool vmin(T &a, T b) { return b < a ? a = b, true : false; }
template<class T> void clear(T &x) { T().swap(x); }

const int N = 1e6+2;

int n, f[N], v[N], c[N];

int last[N], t[N], mark[N];
int L[N];

struct node {
	node *l, *r;
	int mn, tag;
	void up() { mn = min(l->mn, r->mn); }
	void upd(int v) { mn += v, tag += v; }
	void down() { if(tag) l->upd(tag), r->upd(tag), tag = 0; }
} pool[N << 1], *tmp = pool;

node *newnode() {
	tmp->l = tmp->r = NULL;
	tmp->mn = 0, tmp->tag = 0;
	return tmp++;
}

struct Sgt {
	node *root;
	int l, r;
	void build(node *&p, int l, int r) {
		p = newnode();
		if(l == r) return;
		int mid = l + r >> 1;
		build(p->l, l, mid), build(p->r, mid+1, r);
	} void build(int l, int r) { this->l = l, this->r = r, build(root, l, r); }
	
	void update(node *p, int l, int r, int ql, int qr, int v) {
		if(l == ql && r == qr) return p->upd(v);
		int mid = l + r >> 1; p->down();
		if(mid >= qr) update(p->l, l, mid, ql, qr, v);
		else if(mid < ql) update(p->r, mid+1, r, ql, qr, v);
		else update(p->l, l, mid, ql, mid, v), update(p->r, mid+1, r, mid+1, qr, v);
		p->up();
	} void update(int ql, int qr, int v) { if(ql <= qr) update(root, l, r, ql, qr, v); }
	
	int find(node *p, int l, int r, int ql, int qr) {
		if(l == ql && r == qr) {
			if(p->mn > 0) return -1;
			if(l == r) return l;
		}
		int mid = l + r >> 1; p->down();
		if(mid >= qr) return find(p->l, l, mid, ql, qr);
		if(mid < ql) return find(p->r, mid+1, r, ql, qr);
		int t = find(p->r, mid+1, r, mid+1, qr);
		return (~t) ? t : find(p->l, l, mid, ql, mid);
	} int find(int ql, int qr) { return find(root, l, r, ql, qr); }
} tr;

pii range[N];
int tot;

void WaterM() {
	scanf("%d", &n);
	upw(i, 1, n) scanf("%d", &c[i]);
	upw(i, 1, n) scanf("%d", &v[i]);
	upw(i, 1, n) scanf("%d", &f[i]);
	
	upw(i, 1, n) last[i] = t[c[i]], t[c[i]] = i;
	upw(i, 1, n) t[c[i]] = 0;
	dnw(i, n, 1) {
		if(!t[c[i]]) mark[i] = 1;
		t[c[i]] = i;
	}
	//现在t[i]里面存的是i这种颜色第一次出现的位置
	
	// upw(i, 1, n) cerr << last[i] << ' ';
	// cerr << '\n';
	// upw(i, 1, n) cerr << mark[i] << ' ';
	// cerr << '\n';
	// return;
	
	upw(i, 1, n) L[i] = -1;
	tr.build(1, n);
	upw(i, 1, n) {
		if(!mark[i]) {
			//i这个右端点不合法
			tr.update(last[i] + 1, i, 1);
		}
		else {	//找最近的合法左端点
			tr.update(1, t[c[i]], -1);
			tr.update(t[c[i]] + 1, i, 1);
			L[i] = tr.find(1, i);
		}
	}
	// upw(i, 1, n) cerr << L[i] << ' ';
	// cerr << '\n';
	
	upw(i, 1, n) if(~L[i]) {
		if(!tot || L[i] > range[tot].first) {
			range[++tot] = pii(L[i], i);
		}
	}
//	 upw(i, 1, tot) cerr << range[i].first << ' ' << range[i].second << '\n';
	long long ans = Linf;
	upw(i, 1, tot) {
		int l = range[i].first, r = range[i].second;
		long long sum = 0;
		upw(j, l, r) sum += v[j] * f[j-l+1];
		vmin(ans, sum);
//		cerr << sum << '\n';
	}
	cout << ans << '\n';
}

signed main() {
#ifdef filename
	FileOperations();
#endif
	
	signed _ = 1;
#ifdef multi_cases
	scanf("%d", &_);
#endif
	while(_--) WaterM();
	return 0;
}

```
:::info
