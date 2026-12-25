### 思路：

你会发现时限达到了惊人的 40s，故考虑分块。

仿照线段树维护历史最大值，对于每个块，我们维护一个 $tag_i, htag_i$ 表示 $i$ 这个块实际要加的和过程中历史最大的加法标记即可。

现在我们的问题是查询区间当前 $<x$ 的历史最大值，考虑对于每个块预先排序，查询的时候二分找即可。

时间复杂度为 $O(N \sqrt{N} \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define mkp(x, y) make_pair(x, y)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10, M = sqrt(N) + 10;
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
int n, m, op, l, r, x, t, k;
int id[N], L[M], R[M];
ll a[N], ha[N], tag[M], htag[M];
pair<ll, ll> h[N];
inline void push_down(int k){
	for(int i = L[k]; i <= R[k]; ++i){
		ha[i] = max(ha[i], a[i] + htag[k]);
		a[i] += tag[k];
	}
	tag[k] = htag[k] = 0;
}
inline void build(int k){
	for(int i = L[k]; i <= R[k]; ++i)
	  h[i] = {a[i], ha[i]};
	sort(h + L[k], h + R[k] + 1);
	for(int i = L[k] + 1; i <= R[k]; ++i)
	  h[i].se = max(h[i - 1].se, h[i].se);
}
inline void update(int l, int r, ll v){
	int x = id[l], y = id[r];
	if(x == y){
		push_down(x);
		for(int i = l; i <= r; ++i){
			a[i] += v;
			ha[i] = max(ha[i], a[i]);
		}
		build(x);
	}
	else{
		push_down(x), push_down(y);
		for(int i = l; i <= R[x]; ++i){
			a[i] += v;
			ha[i] = max(ha[i], a[i]);
		}
		for(int i = L[y]; i <= r; ++i){
			a[i] += v;
			ha[i] = max(ha[i], a[i]);
		}
		build(x), build(y);
		for(int i = x + 1; i <= y - 1; ++i){
			tag[i] += v;
			htag[i] = max(htag[i], tag[i]);
		}
	}
}
inline void ask(int l, int r, ll v){
	ll ans = -1e18;
	int x = id[l], y = id[r];
	if(x == y){
		for(int i = l; i <= r; ++i)
		  if(a[i] + tag[x] < v)
			ans = max({ans, ha[i], a[i] + htag[x]});
	}
	else{
		for(int i = l; i <= R[x]; ++i)
		  if(a[i] + tag[x] < v)
			ans = max({ans, ha[i], a[i] + htag[x]});
		for(int i = L[y]; i <= r; ++i)
		  if(a[i] + tag[y] < v)
			ans = max({ans, ha[i], a[i] + htag[y]});
		for(int k = x + 1; k <= y - 1; ++k){
			if(h[L[k]].fi >= v - tag[k])
			  continue;
			auto it = lower_bound(h + L[k], h + R[k] + 1, mkp(v - tag[k], (ll)-1e18)) - (h + 1);
			ans = max({ans, h[it].se, h[it].fi + htag[k]});
		}
	}
	if(ans > (ll)-1e18){
		write(ans);
		putchar('\n');
	}
	else
	  puts("-inf");
}
bool End;
int main(){
	n = read(), m = read();
	t = sqrt(n), k = (n + t - 1) / t;
	for(int i = 1; i <= n; ++i){
		id[i] = (i - 1) / t + 1;
		a[i] = ha[i] = read();
	}
	for(int i = 1; i <= k; ++i){
		L[i] = (i - 1) * t + 1;
		R[i] = i * t;
	}
	R[k] = n;
	for(int i = 1; i <= k; ++i)
	  build(i);
	while(m--){
		op = read(), l = read(), r = read(), x = read();
		if(op == 1)
		  update(l, r, x);
		else
		  ask(l, r, x);
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
