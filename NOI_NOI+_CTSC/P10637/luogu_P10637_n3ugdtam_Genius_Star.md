**不依赖数据随机。**

### 思路：

容易转化为差分问题，现在我们要求：

$$\sum_{l = l_1}^{r_1} \sum_{r = 1}^{r'} W(l, r)$$

考虑离线，单调栈维护更新 $W$ 的贡献，经典 trick。

现在我们需要支持区间加，区间历史和查询，多维护一个历史加法标记和即可。

时间复杂度为 $O((N + Q) \log N)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e5 + 10;
const int mod = 1e9;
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
	int l, r, len;
	ll sum, ans;
	ll add, addh;
	int tim;
}X[N << 2];
int n, q, top, l1, r1, l2, r2, fst = 1023, sec = 1025;
int a[N], T[N];
ll ans[N];
vector<pair<pair<int, int>, int>> E[N];
vector<pair<pair<int, int>, pair<int, int>>> Q[N];
inline void pushup(int k){
	X[k].sum = X[k << 1].sum + X[k << 1 | 1].sum;
	X[k].ans = X[k << 1].ans + X[k << 1 | 1].ans;
}
inline void add(int k, ll v){
	X[k].sum += v * X[k].len;
	X[k].add += v;
}
inline void addh(int k, int tim, ll v){
	X[k].tim += tim;
	X[k].ans += X[k].sum * tim + v * X[k].len;
	X[k].addh += X[k].add * tim + v;
}
inline void push_down(int k){
	addh(k << 1, X[k].tim, X[k].addh);
	addh(k << 1 | 1, X[k].tim, X[k].addh);
	add(k << 1, X[k].add);
	add(k << 1 | 1, X[k].add);
	X[k].tim = X[k].addh = X[k].add = 0;
}
inline void build(int k, int l, int r){
	X[k].len = r - l + 1;
	X[k].l = l, X[k].r = r;
	if(l == r)
	  return ;
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
}
inline void update(int k, int l, int r, int v){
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
inline ll ask(int k, int l, int r){
	if(X[k].l == l && r == X[k].r)
	  return X[k].ans;
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  return ask(k << 1, l, r);
	else if(l > mid)
	  return ask(k << 1 | 1, l, r);
	else
	  return ask(k << 1, l, mid) + ask(k << 1 | 1, mid + 1, r);
}
bool End;
int main(){
	q = read();
	for(int i = 1; i <= q; ++i){
		l1 = read(), r1 = read(), l2 = read(), r2 = read();
		Q[r2].push_back({{l1, r1}, {i, 1}});
		Q[l2 - 1].push_back({{l1, r1}, {i, -1}});
		n = max({n, r1, r2}); 
	}
	for(int i = 1; i <= n; ++i){
		a[i] = fst ^ sec;
		fst = 1ll * fst * 1023 % mod;
		sec = 1ll * sec * 1025 % mod;
	}
	a[n + 1] = 2e9, top = 0;;
	for(int i = 1; i <= n + 1; ++i){
		while(top && a[T[top]] < a[i]){
			int l = T[top], r = i - 1;
			E[l].push_back({{T[top - 1] + 1, T[top]}, a[T[top]]});
			E[r + 1].push_back({{T[top - 1] + 1, T[top]}, -a[T[top]]});
			--top;
		}
		T[++top] = i;
	}
	a[n + 1] = 0, top = 0;
	for(int i = 1; i <= n + 1; ++i){
		while(top && a[T[top]] > a[i]){
			int l = T[top], r = i - 1;
			E[l].push_back({{T[top - 1] + 1, T[top]}, -a[T[top]]});
			E[r + 1].push_back({{T[top - 1] + 1, T[top]}, a[T[top]]});
			--top;
		}
		T[++top] = i;
	}
	build(1, 1, n);
	for(int i = 1; i <= n; ++i){
		for(auto t : E[i])
		  update(1, t.fi.fi, t.fi.se, t.se);
		addh(1, 1, 0);
		for(auto t : Q[i])
		  ans[t.se.fi] += t.se.se * ask(1, t.fi.fi, t.fi.se);
	}
	for(int i = 1; i <= q; ++i){
		write(ans[i]);
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
