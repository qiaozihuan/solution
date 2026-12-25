### 思路：

观察一下性质，什么时候才是好的数组，我们枚举一个 $k$，若其是合法的，当且仅当：

- 对于所有 $x = a_i \subseteq k$，其 $\operatorname{OR}$ 等于 $k$。

- 对于其他的 $y = a_i$，都要满足 $k \subset a_i$，其 $\operatorname{AND}$ 等于 $k$。

容易发现，满足第一个条件的 $a_i$ 是一定小于满足第二个条件的 $a_i$，所以可以将整个数组排序，若存在一个断点使得前缀 $\operatorname{OR}$ 等于后缀 $\operatorname{AND}$，那么就是好的。

考虑区间询问怎么做？感觉很难拓展啊。但是注意到不仅会满足 $x < y$，且会满足 $\operatorname{popcount}(x) < \operatorname{popcount}(y)$。

考虑若 $\operatorname{popcount}(\operatorname{OR}) = \operatorname{popcount}(\operatorname{AND}) = k$，那么 $\operatorname{popcount}(a_i) < k$ 的必须全选到 $\operatorname{OR}$ 集合，$\operatorname{popcount}(a_i) > k$ 的必须全部选到 $\operatorname{AND}$ 集合，且所有 $\operatorname{popcount}(a_i) = k$ 的 $a_i$ 必须全部相同。

故我们使用线段树维护区间每个 $\operatorname{popcount}$ 的元素是否全部相同，且维护 $\operatorname{popcount}(a_i) < x$ 与 $\operatorname{popcount}(a_i) > x$ 的 $\operatorname{OR}$ 与 $\operatorname{AND}$ 即可。

询问时依次枚举 $k$ 判断即可，时间复杂度为 $O(N \log N \log W)$。

还有很多小细节，例如还需要维护目前左边右边是否有数；对当前 $k$ 的数量为 $0, 1, > 1$ 要进行特判，具体看代码吧。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e5 + 10, M = 31, INF = (1 << 30) - 1;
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
struct St{
	pair<int, int> data[M];
	int OR[M], AND[M];
};
struct Node{
	int l, r;
	St infor;
}X[N << 2];
int n, q, l, r;
int a[N], h[N];
inline pair<int, int> merge(pair<int, int> x, pair<int, int> y){
	if(x.fi == -2 || y.fi == -2) return {-2, 0};
	if(x.fi == -1) return y;
	if(y.fi == -1) return x;
	if(x.fi == y.fi) return {x.fi, x.se + y.se};
	return {-2, 0};
}
inline int ORmerge(int x, int y){
	if(x == -1) return y;
	if(y == -1) return x;
	return x | y;
}
inline int ANDmerge(int x, int y){
	if(x == -1) return y;
	if(y == -1) return x;
	return x & y;
}
inline St merge(St X, St Y){
	St ans;
	for(int i = 0; i < M; ++i){
		ans.data[i] = merge(X.data[i], Y.data[i]);
		ans.OR[i] = ORmerge(X.OR[i], Y.OR[i]);
		ans.AND[i] = ANDmerge(X.AND[i], Y.AND[i]);
	}
	return ans;
}
inline void pushup(int k){
	X[k].infor = merge(X[k << 1].infor, X[k << 1 | 1].infor);
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		for(int i = 0; i < M; ++i){
			X[k].infor.data[i] = {-1, 0};
			if(i >= h[l])
			  X[k].infor.OR[i] = a[l];
			else
			  X[k].infor.OR[i] = -1;
			if(i <= h[l])
			  X[k].infor.AND[i] = a[l];
			else
			  X[k].infor.AND[i] = -1;
		}
		X[k].infor.data[h[l]] = {a[l], 1};
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline St ask(int k, int l, int r){
	if(X[k].l == l && r == X[k].r)
	  return X[k].infor;
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  return ask(k << 1, l, r);
	else if(l > mid)
	  return ask(k << 1 | 1, l, r);
	else
	  return merge(ask(k << 1, l, mid), ask(k << 1 | 1, mid + 1, r)); 
}
bool End;
int main(){
	n = read(), q = read();
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		h[i] = popcnt(a[i]);
	}
	build(1, 1, n);
	while(q--){
		bool flag = 0;
		l = read(), r = read();
		auto now = ask(1, l, r);
		for(int i = 0; i < M; ++i){
			if(now.data[i].fi == -2)
			  continue;
			int L, R;
			if(!i) L = -1;
			else L = now.OR[i - 1];
			if(i == M - 1) R = -1;
			else R = now.AND[i + 1];
//			cerr << L << ' ' << R << '\n';
			if(now.data[i].fi == -1){
				if(L == R && L != -1 && R != -1){
					flag = 1;
					break;
				}
				continue;
			}
			if(now.data[i].se == 1){
				if((ORmerge(L, now.data[i].fi) == R && R != -1) || (L != -1 && L == ANDmerge(R, now.data[i].fi))){
					flag = 1;
					break;
				}
				continue;
			}
			if(ORmerge(L, now.data[i].fi) == ANDmerge(R, now.data[i].fi) && ANDmerge(R, now.data[i].fi) !=-1){
				flag = 1;
				break;
			}
		}
		puts(flag ? "YES" : "NO");
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
