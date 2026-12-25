[双倍经验](https://www.luogu.com.cn/problem/CF802N)，[三倍经验](https://www.luogu.com.cn/problem/CF802O)。

[或许更好的阅读体验。](https://www.cnblogs.com/rgw2010/p/19107606)

### 思路：

先考虑费用流建模：

- 从源点向每天 $A$ 场建立流量为 $1$ 费用为 $a_i$ 的边。

- 从每天的 $B$ 场向汇点建立流量为 $1$ 费用为 $b_i$ 的边。

- 从每天的 $A$ 场向在那之后（包括那天）的 $B$ 场建立流量为 $1$ 费用为 $0$ 的边。

然后求的就是流量为 $k$ 的时候的最小费用，考虑 EK 朴素增广，每次增广一定只会增广 $1$ 的流量，增广 $k$ 次即可。

容易发现源汇边不会退流（即 $k = i$ 的最优选法是 $k = i + 1$ 的最优选法的子集，但是其匹配关系可能不一样），只可能在中间退流。

发现退流特别不好维护，考虑转化为新加入两个权值和最小的点使得这些点之间依然存在两两匹配，显然，可以将 $A$ 工厂看作左括号，$B$ 工厂看作右括号，若存在着括号匹配则有解。

我们知道，将左括号看作 $+1$，右括号看作 $-1$，令 $S$ 为其的前缀和数组，那么其存在括号匹配的充要条件是 $S$ 恒为非负数且 $S_n = 0$。

于是我们考虑新加的两个位置 $i, j$，有两种情况：

- $i \le j$：`....(....)...`，新加之后会将 $S$ 的 $[i, j)$ 增加 $1$；那么如果原来合法，那么此时必然也合法。

- $i > j$：`....)....(...`，新加之后会将 $S$ 的 $[j, i)$ 减少 $1$；那么需要满足之前 $S$ 的 $[j, i)$ 全部非 $0$ 才行。

发现这个非 $0$ 不太好做，因为你需要支持区间加减的操作，于是考虑扩充到 $[0, n]$，然后 $S$ 的 $[j, i)$ 都不是区间最小值即可合并了。

具体的，考虑线段树，维护：

- $mna, mnb$ 表示 $[l, r]$ 中 $a, b$ 的最小值**位置**。

- $mn$ 表示 $[l, r]$ 中 $S$ 的最小值。

- $la, lb$ 分别表示 $[l, r]$ 中 $a$ 值最小的位置满足 $[l, la)$ 中的 $S$ 都严格大于 $mn$；$b$ 值最小的位置满足 $[lb, r]$ 中的 $S$ 都严格大于 $mn$。

- $ans_1$ 表示 $l \le i \le j \le r$ 的 $a_i + b_j$ 最小值。

- $ans_2$ 表示 $l \le j \le i \le r$ 的 $a_i + b_j$ 最小值。

- $ans_3$ 表示 $l \le j \le i \le r$ 的 $a_i + b_j$ 最小值且满足 $S$ 中 $[j, i)$ 都严格大于 $mn$。

- 对 $S$ 区间加的 $tag$。

合并时考虑左右区间的最小值关系，看其附加的限制合并即可。

时间复杂度为 $O(n + k \log n)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
typedef unsigned int uint;
bool Begin;
const int N = 5e5 + 10, inf = 2e9; 
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
ll ans;
int n, k;
uint a[N], b[N];
struct node{
	int x, y;
	inline bool operator<(const node&rhs)const{
		return a[x] + b[y] < a[rhs.x] + b[rhs.y];
	}
};
struct Node{
	int l, r;
	int mna, mnb, mn, la, lb, tag;
	node ans1, ans2, ans3;
}X[N << 2];
inline void pushup(int k){
	X[k].mna = a[X[k << 1].mna] < a[X[k << 1 | 1].mna] ? X[k << 1].mna : X[k << 1 | 1].mna;
	X[k].mnb = b[X[k << 1].mnb] < b[X[k << 1 | 1].mnb] ? X[k << 1].mnb : X[k << 1 | 1].mnb;
	X[k].mn = min(X[k << 1].mn, X[k << 1 | 1].mn);
	X[k].ans1 = min({X[k << 1].ans1, X[k << 1 | 1].ans1, node{X[k << 1].mna, X[k << 1 | 1].mnb}});
	X[k].ans2 = min({X[k << 1].ans2, X[k << 1 | 1].ans2, node{X[k << 1 | 1].mna, X[k << 1].mnb}});
	X[k].ans3 = min(X[k << 1].ans3, X[k << 1 | 1].ans3);
	if(X[k << 1].mn > X[k << 1 | 1].mn){
		X[k].la = a[X[k << 1].mna] < a[X[k << 1 | 1].la] ? X[k << 1].mna : X[k << 1 | 1].la;
		X[k].lb = X[k << 1 | 1].lb;
		X[k].ans3 = min({X[k].ans3, node{X[k << 1 | 1].la, X[k << 1].mnb}, X[k << 1].ans2});
	}
	else if(X[k << 1].mn < X[k << 1 | 1].mn){
		X[k].la = X[k << 1].la;
		X[k].lb = b[X[k << 1 | 1].mnb] < b[X[k << 1].lb] ? X[k << 1 | 1].mnb : X[k << 1].lb;
		X[k].ans3 = min({X[k].ans3, node{X[k << 1 | 1].mna, X[k << 1].lb}, X[k << 1 | 1].ans2});
	}
	else{
		X[k].la = X[k << 1].la;
		X[k].lb = X[k << 1 | 1].lb;
		X[k].ans3 = min(X[k].ans3, node{X[k << 1 | 1].la, X[k << 1].lb});
	}
}
inline void add(int k, int v){
	X[k].mn += v;
	X[k].tag += v;
}
inline void push_down(int k){
	if(X[k].tag){
		add(k << 1, X[k].tag);
		add(k << 1 | 1, X[k].tag);
		X[k].tag = 0;
	}
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		X[k].lb = X[k].mn = 0;
		X[k].mna = X[k].mnb = X[k].la = l;
		X[k].ans1 = X[k].ans2 = {l, l};
		X[k].ans3 = {0, 0};
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void update(int k, int i){
	if(X[k].l == i && i == X[k].r)
	  return ;
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(i <= mid)
	  update(k << 1, i);
	else
	  update(k << 1 | 1, i);
	pushup(k); 
}
inline void update(int k, int l, int r, int v){
	if(l > r)
	  return ;
	if(X[k].l == l && r == X[k].r){
		add(k, v);
		return ;
	}
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  update(k << 1, l, r, v);
	else if(l > mid)
	  update(k << 1 | 1, l, r, v);
	else{
		update(k << 1, l, mid, v);
		update(k << 1 | 1, mid + 1, r, v);
	}
	pushup(k);
}
bool End;
int main(){
	n = read(), k = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	for(int i = 1; i <= n; ++i)
	  b[i] = read();
	a[0] = b[0] = inf;
	build(1, 0, n);
	while(k--){
		int x, y, v;
		if(X[1].ans1 < X[1].ans3)
		  x = X[1].ans1.x, y = X[1].ans1.y, v = 1;
		else
		  x = X[1].ans3.x, y = X[1].ans3.y, v = 0 - 1;
		ans += a[x] + b[y];
//		cerr << ans << '\n';
		a[x] = inf, b[y] = inf;
		update(1, x);
		if(x != y) update(1, y);
		update(1, min(x, y), max(x, y) - 1, v);
	}
	write(ans);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
