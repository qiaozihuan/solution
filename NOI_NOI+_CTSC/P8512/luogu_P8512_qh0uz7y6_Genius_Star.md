### 思路：

观察到没有强制在线，且是由乃 OI 题，那么就肯定考虑离线~~毕竟以 lxl 的做事风格，有在线的做法就肯定会开强追在线的~~。

考虑扫描线，将询问挂到右端点，扫到 $i$ 时将 $[l_i, r_i]$ 赋值为 $(w_i, i)$，这里是双关键字，维护当前点的权值和赋值上这个权值的时间。

那么扫到 $r$ 时需要询问赋值时间 $\ge l$ 的权值的和，看上去可能要树套树做到 $\log^2$，但是由于这全都是赋值操作，总段数为 $O(N)$ 级别，故使用 ODT 维护即可；然后修改的时候加入 BIT 中。

时间复杂度为 $O(N \log N)$。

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
ll all;
int n, m, q, l, r;
int L[N], R[N], W[N];
ll ans[N];
vector<pair<int, int>> Q[N];
namespace Tree{
	ll a[N];
	inline void add(int x, ll v){
		if(!x)
		  return ;
		all += v;
		for(int i = x; i <= n; i += lowbit(i))
		  a[i] += v;
	}
	inline ll ask(int x){
		ll sum = 0;
		for(int i = x; i; i -= lowbit(i))
		  sum += a[i];
		return sum;
	}
}
namespace Duo_Tree{
	struct Node{
		int l, r, v, tim;
		inline bool operator<(const Node&rhs)const{
			return l < rhs.l;
		}
	};
	set<Node> S; 
	inline void split(int l, int r){
		auto it = --S.upper_bound({l, l, 0, 0});
		if((*it).l != l){
			auto t = *it;
			S.erase(it);
			S.insert({t.l, l - 1, t.v, t.tim});
			S.insert({l, t.r, t.v, t.tim});
		}
		it = --S.upper_bound({r, r, 0, 0});
		if((*it).r != r){
			auto t = *it;
			S.erase(it);
			S.insert({t.l, r, t.v, t.tim});
			S.insert({r + 1, t.r, t.v, t.tim});
		}
	}
	inline void assign(int l, int r, int v, int tim){
		split(l, r);
		auto it = S.lower_bound({l, l, 0, 0});
		for(;it != S.end() && (*it).r <= r; ++it)
		  Tree::add((*it).tim, -1ll * ((*it).r - (*it).l + 1) * (*it).v);
		S.erase(S.lower_bound({l, l, 0, 0}), S.upper_bound({r, r, 0, 0}));
		S.insert({l, r, v, tim});
		Tree::add(tim, 1ll * (r - l + 1) * v);
	}
};
bool End;
int main(){
	n = read(), m = read(), q = read();
	for(int i = 1; i <= n; ++i)
	  L[i] = read(), R[i] = read(), W[i] = read();
	for(int i = 1; i <= q; ++i){
		l = read(), r = read();
		Q[r].push_back({l, i});
	}
	Duo_Tree::S.insert({1, m, 0, 0});
	for(int i = 1; i <= n; ++i){
		Duo_Tree::assign(L[i], R[i], W[i], i);
		for(auto t : Q[i])
		  ans[t.se] = all - Tree::ask(t.fi - 1);
	}
	for(int i = 1; i <= q; ++i){
		write(ans[i]);
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
