### 思路：

考虑只插入的话怎么做。

首先若前面已经有不合法的地方，显然还是不合法。

否则设我要插入 $[l, r]$，需要判断前面是否有线段与其相交。

容易发现只有 $l' \in [l + 1, r], r' > r$ 或者 $r' \in [l, r - 1], l' < l$ 时才会相交且不包含且不被包含。

故考虑维护 $t_{1, i}, t_{2, i}$ 分别表示当 $l_j = i$ 时最大的 $r_j$，当 $r_j = i$ 时最大的 $l_j$。

若存在某区间与 $[l, r]$ 有交且不包含且不被包含，当且仅当：

$$[\max_{i = l + 1}^r t_{1, i} > r] \vee [\min_{i = l}^{r - 1} t_{2, i} < l]$$

使用两个线段树维护区间最大值，单点修改即可。

但是现在有删除操作，看起来很不好做；注意到上面是单点修改，很容易进行撤销，故考虑线段树分治，转化为只插入，支持撤销。

时间复杂度为 $O(N \log N \log Q)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define mkp(x, y) make_pair(x, y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 2e5 + 10; 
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
	vector<pair<int, int>> V;
}X[N << 2];
int n, q, op, x, cnt;
int l[N], r[N], id[N], st[N], ed[N], t1[N], t2[N];
bool ans[N];
class Tree{
public:
	struct Node{
		int l, r;
		int Max, Min;
	}X[N << 2];
	inline void pushup(int k){
		X[k].Max = max(X[k << 1].Max, X[k << 1 | 1].Max);
		X[k].Min = min(X[k << 1].Min, X[k << 1 | 1].Min);
	}
	inline void build(int k, int l, int r, int* a){
		X[k].l = l, X[k].r = r;
		if(l == r){
			X[k].Max = X[k].Min = a[l];
			return ;
		}
		int mid = (l + r) >> 1;
		build(k << 1, l, mid, a);
		build(k << 1 | 1, mid + 1, r, a);
		pushup(k);
	}
	inline void update(int k, int i, int v){
		if(X[k].l == i && i == X[k].r){
			X[k].Max = X[k].Min = v;
			return ;
		}
		int mid = (X[k].l + X[k].r) >> 1;
		if(i <= mid)
		  update(k << 1, i, v);
		else
		  update(k << 1 | 1, i, v);
		pushup(k);
	}
	inline int queryMax(int k, int l, int r){
		if(X[k].l == l && r == X[k].r)
		  return X[k].Max;
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  return queryMax(k << 1, l, r);
		else if(l > mid)
		  return queryMax(k << 1 | 1, l, r);
		else
		  return max(queryMax(k << 1, l, mid), queryMax(k << 1 | 1, mid + 1, r)); 
	}
	inline int queryMin(int k, int l, int r){
		if(X[k].l == l && r == X[k].r)
		  return X[k].Min;
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  return queryMin(k << 1, l, r);
		else if(l > mid)
		  return queryMin(k << 1 | 1, l, r);
		else
		  return min(queryMin(k << 1, l, mid), queryMin(k << 1 | 1, mid + 1, r)); 
	}
}T1, T2;
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r)
	  return ;
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
}
inline void update(int k, int l, int r, pair<int, int> v){
	if(X[k].l == l && r == X[k].r){
		X[k].V.push_back(v);
		return ;
	}
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  update(k << 1, l, r, v);
	else if(l > mid)
	  update(k << 1 | 1, l, r, v);
	else{
		update(k << 1, l, mid, v);
		update(k << 1 | 1, mid + 1, r, v);
	}
}
inline void Back(stack<pair<int, int>>&S1, stack<pair<int, int>>&S2){
	while(!S1.empty()){
		auto h = S1.top();
		S1.pop();
		t1[h.fi] = h.se;
		T1.update(1, h.fi, h.se);
	}
	while(!S2.empty()){
		auto h = S2.top();
		S2.pop();
		t2[h.fi] = h.se;
		T2.update(1, h.fi, h.se);
	}	
}
inline void dfs(int k){
	stack<pair<int, int>> S1, S2;
	for(auto t : X[k].V){
		int l = t.fi, r = t.se;
		if(r - l + 1 == 1)
		  continue;
		if(T1.queryMax(1, l + 1, r) > r){
			Back(S1, S2);
			return ;
		}
		if(T2.queryMin(1, l, r - 1) < l){
			Back(S1, S2);		
			return ;
		}
		if(r > t1[l]){
			S1.push({l, t1[l]});
			t1[l] = r;
			T1.update(1, l, r);
		}
		if(l < t2[r]){
			S2.push({r, t2[r]});
			t2[r] = l;
			T2.update(1, r, l);
		}
	}
	if(X[k].l == X[k].r){
		ans[X[k].l] = 1;
		Back(S1, S2);
		return ;
	}
	dfs(k << 1);
	dfs(k << 1 | 1);
	Back(S1, S2);
}
int main(){
	n = read(), q = read();
	for(int i = 1; i <= q; ++i){
		op = read();
		if(op == 1){
			++cnt;
			l[cnt] = read(), r[cnt] = read();
			st[cnt] = i;
			id[i] = cnt;
		}
		else{
			x = read();
			ed[id[x]] = i - 1;
		}
	}
	build(1, 1, q);
	for(int i = 1; i <= cnt; ++i){
		if(!ed[i])
		  ed[i] = q;
		update(1, st[i], ed[i], mkp(l[i], r[i]));
	}
	for(int i = 1; i <= n; ++i){
		t1[i] = 0;
		t2[i] = n + 1;
	}
	T1.build(1, 1, n, t1);
	T2.build(1, 1, n, t2);
	dfs(1);
	for(int i = 1; i <= q; ++i)
	  puts(ans[i] ? "Yes" : "No");
	return 0;
}
```
