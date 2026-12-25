### 思路：

由于 $x \ge y$，那么一个点 $(x, y)$ 的贡献应该是到 $(x, x)$ 的距离。

请看图：

![](https://cdn.luogu.com.cn/upload/image_hosting/jxmrmp98.png)

对于一次矩形查，我们考虑找到图中那个棕色的分界线 $mid$，使得左边向下挂的点都**越界**了，分界线右边第一个点没有越界。

令 $ans_i$ 表示 $x = i$ 时 $x - y$ 的最小值，那么答案就是 $\min\limits_{i = mid}^{r} ans_i$，这是因为对于分界线右侧至少有一个合法点，显然这个合法点的贡献是比所有非合法点更优的，

故我们使用线段树维护区间 $\min ans_i$ 与向上挂的最大的点即区间最大的 $y$，在线段树上二分找分界线即可；对于每个位置，使用 `multiset` 维护所有的权值，即可支持插入删除。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10;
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
struct Node{
	int l, r;
	int ans, data;
}X[N << 2];
bool F;
char op;
int n, q, i, x, y, now, ans;
int a[N], b[N];
multiset<int> S[N];
inline char get(){
	char c = getchar();
	while(c != 'U' && c != 'Q')
	  c = getchar();
	return c;
}
inline void pushup(int k){
	X[k].ans = min(X[k << 1].ans, X[k << 1 | 1].ans);
	X[k].data = max(X[k << 1].data, X[k << 1 | 1].data);
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		if(S[l].empty())
		  X[k].ans = 1e9, X[k].data = -1e9;
		else
		  X[k].ans = *S[l].begin(), X[k].data = l - *S[l].begin();
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void update(int k, int i){
	if(X[k].l == i && i == X[k].r){
		if(S[i].empty())
		  X[k].ans = 1e9, X[k].data = -1e9;
		else
		  X[k].ans = *S[i].begin(), X[k].data = i - *S[i].begin();
		return ;
	}
	int mid = (X[k].l + X[k].r) >> 1;
	if(i <= mid)
	  update(k << 1, i);
	else
	  update(k << 1 | 1, i);
	pushup(k);
}
inline int query(int k, int l, int r){
	if(X[k].l == l && r == X[k].r)
	  return X[k].ans;
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  return query(k << 1, l, r);
	else if(l > mid)
	  return query(k << 1 | 1, l, r);
	else
	  return min(query(k << 1, l, mid), query(k << 1 | 1, mid + 1, r));
}
inline int getmax(int k, int l, int r){
	if(X[k].l == l && r == X[k].r)
	  return X[k].data;
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  return getmax(k << 1, l, r);
	else if(l > mid)
	  return getmax(k << 1 | 1, l, r);
	else
	  return max(getmax(k << 1, l, mid), getmax(k << 1 | 1, mid + 1, r));	
}
inline int ask(int k, int v){
	if(X[k].l == X[k].r)
	  return X[k].l;
	if(X[k << 1].data >= v)
	  return ask(k << 1, v);
	else
	  return ask(k << 1 | 1, v);
}
inline void ask(int k, int l, int r, int v){
	if(F)
	  return ;
	if(X[k].l == l && r == X[k].r){
		if(X[k].data >= v){
			F = 1;
			now = ask(k, v);
		}
		return ;
	}
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  ask(k << 1, l, r, v);
	else if(l > mid)
	  ask(k << 1 | 1, l, r, v);
	else{
		ask(k << 1, l, mid, v);
		ask(k << 1 | 1, mid + 1, r, v);
	}
}
bool End;
int main(){
	n = read(), q = read();
	for(int i = 1; i <= n; ++i){
		a[i] = read(), b[i] = read();
		S[a[i]].insert(a[i] - b[i]);
	}
	build(1, 1, n);
	while(q--){
		op = get();
		if(op == 'U'){
			i = read() ^ ans, x = read() ^ ans, y = read() ^ ans;
			S[a[i]].erase(S[a[i]].find(a[i] - b[i]));
			update(1, a[i]);
			a[i] = x, b[i] = y;
			S[a[i]].insert(a[i] - b[i]);
			update(1, a[i]);
		}
		else{
			x = read() ^ ans, y = read() ^ ans;
			if(getmax(1, x, y) < x){
				write(ans = 0);
				putchar('\n');
				continue;
			}
			now = F = 0;
			ask(1, x, y, x);
			write(ans = query(1, now, y));
			putchar('\n');
		}
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
