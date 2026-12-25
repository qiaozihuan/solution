板子题。

### 思路：

先考虑全局的时候怎么做？

考虑扫描线，对于 $[a_i, b_i]$，可以在 $a_i$ 处加入一个 $i$，到 $b_i$ 处删掉；于是扫描线过程中我们维护的是当前需要 $+1$ 或者已经到了目标（到 $b_i$ 了）的那些数，如果当前 $S$ 中全都都需要 $+1$，就无解，因为总会剩下一个；否则存在一个到达目的的数，其它该 $+1$ 的一定可以 $+1$ 到下一个位置考虑。

于是你可以得到充要条件是，对于 $x \in [a_i, b_i]$，一定要存在一个 $b_j = x$，不然一定存在一个要去 $>x$ 的地方的 $i$ 卡在 $x$ 这上不去；于是首先如果存在 $b_i - a_i \ge n$ 就无解。

于是只要满足：

$$\bigcup_{l \le i \le r} \{b_i\} = \bigcup_{l \le i \le r} \{x \in \mathbb{Z} \mid a_i \le x \le b_i\}$$

因为显然前者包含于后者，所以此时只要两者大小相等，就满足条件，即：

$$|\bigcup_{l \le i \le r} \{b_i\}| = |\bigcup_{l \le i \le r} \{x \in \mathbb{Z} \mid a_i \le x \le b_i\}|$$

于是可以转化成区间数颜色数（P1972），和区间的线段的并（P8512）。

前者是简单的，区间线段并考虑离线下来扫描线，扫到 $i$ 的时候把 $[a_i, b_i]$ 赋值为 $i$，那么 $[l, r]$ 的贡献是扫到 $r$ 时全局 $\ge l$ 的数量。

看起来不太好做，其实可以颜色段均摊，颜色段删除和新加时对每个时间的贡献是可以算的，树状数组维护即可。

时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcountll(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 2.5e5 + 10;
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
ll all = 0;
int n, q;
int a[N], b[N];
int ans1[N], ans2[N];
vector<pair<int, int>> Q[N];
unordered_map<int, int> pre;
namespace Tree{
	ll a[N];
    inline void init(){
        for(int i = 0; i <= n + 1; ++i)
          a[i] = 0;
    }
	inline void add(int x, ll v){
        ++x;
		all += v;
		for(int i = x; i <= n + 1; i += lowbit(i))
		  a[i] += v;
	}
	inline ll ask(int x){
        ++x;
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
vector<int> array_operation(vector<int> A, vector<int> B, vector<int> L, vector<int> R){
    n = A.size(), q = L.size();
    for(int i = 1; i <= n; ++i)
      a[i] = A[i - 1], b[i] = B[i - 1];
    for(int i = 1; i <= q; ++i){
        int l = L[i - 1] + 1, r = R[i - 1] + 1;
        Q[r].push_back({l, i});
    }
	Duo_Tree::S.insert({1, (int)1e9, 0, 0});
	for(int i = 1; i <= n; ++i){
		Duo_Tree::assign(a[i], b[i], 1, i);
		for(auto t : Q[i])
		  ans2[t.se] = all - Tree::ask(t.fi - 1);
	}
    Tree::init();
    for(int i = 1; i <= n; ++i){
        Tree::add(pre[b[i]], 1);
        pre[b[i]] = i;
        for(auto t : Q[i])
          ans1[t.se] = Tree::ask(t.fi - 1) - (t.fi - 1);
    }
    vector<int> ans;
    for(int i = 1; i <= q; ++i)
      ans.push_back(ans1[i] == ans2[i]);
    return ans;
}
// int main(){
//     auto t = array_operation({1, 2, 1, 2, 1}, {2, 3, 1, 4, 2}, {0}, {4});
//     for(auto v : t){
//         write(v);
//         putchar(' ');
//     }
//     return 0;
// }
```
