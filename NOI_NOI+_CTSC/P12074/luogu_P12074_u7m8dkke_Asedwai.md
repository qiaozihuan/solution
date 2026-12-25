## 思路
注意到每个 $x$ 对于答案的贡献要么是 $x$ 要么是 $-x$。考虑将每个 $x$ 选择一个符号，记 $+$ 为 $+1$，$-$ 为 $-1$。容易发现，符号序列最后合法，当且仅当任意后缀和都属于 $[0,n]$。  

于是我们考虑从后往前枚举，贪心地钦定每个 $x$ 的符号。具体来说：若 $x\ge 0$，则让 $x$ 的符号为正；否则让其符号为负。仅仅这样做无法保证正确性，若当前后缀和脱离了 $[0,n]$ 的范围，则其不合法。  

考虑维护这一过程。当前后缀和 $>n$ 和 $<0$ 实际上对称，故只对当前后缀和 $>n$ 的部分讨论，此时枚举的 $x_i\ge 0$。这意味着，我们需要找到一个之前钦定符号为 $+1$ 的位置 $j$，将其符号变为 $-1$。此操作会在原先基础上使 $[1,j]$ 的后缀和全部减去 $2$。因为我们要保持序列合法，所以位置 $j$ 必须满足所有 $[i,j]$ 的后缀和都 $\ge 0$。记位置 $k$ 上后缀和为 $s_k$，则该限制等价于 $\min_{k=i}^js_k\ge 2$。显然所有符合此条件的位置 $j$ 为一段连续的区间，则我们可以线段树维护 $s$ 使用二分找出这段区间的两端，记为 $l$ 和 $r$。  

我们要在 $[l,r]$ 中将某个正的贡献变为负的，于是贪心地选择 $x$ 最小的位置进行变化；若有多个最小值，则任选其一，不会对我们后续的贪心造成负影响。随后将其符号钦定为负。  

上述过程容易使用线段树维护。最后还原符号序列，统计答案是 $+$ 则加 $x$，是 $-$ 则减 $x$ 即可。时间复杂度 $O(\sum m\log^2m)$，精细实现可以做到单 $\log$。  
::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define LOCAL
#ifdef LOCAL
#define debug(format, args...) fprintf(stderr,\
"[\tLOG](Func:%s(), Line:%d): "   \
, __FUNCTION__, __LINE__);       \
fprintf(stderr, format"\r\n", ##args)
#else
#define debug(format, args...)  do {} while (0)
#endif
//#define endl "\n"
#define LL long long
#define fer(i, a, b, args...) for(int i = (a), ##args; i <= (b); i ++)
#define fel(i, a, b, args...) for(int i = (a), ##args; i >= (b); i --)
const int N = 3e5 + 10; 
#define INF 0x3f3f3f3f
int T; 
int n, m; 
int a[N]; 
struct tree_Segment {
	struct Tree_node {
		int l, r; 
		int mxp, mnp; //分别存储当前位置的后缀和的最大值与最小值
		pair<int, int> mx, mn; //分别存储当前位置负数的最大值及位置和正数的最小值及位置
		int lz; 
	} s[N * 4]; 
#define Ls(i) (i << 1)
#define Rs(i) ((i << 1) | 1)
	inline void push_up(int i) {
		s[i].mxp = max(s[Ls(i)].mxp, s[Rs(i)].mxp); 
		s[i].mnp = min(s[Ls(i)].mnp, s[Rs(i)].mnp); 
		s[i].mx = max(s[Ls(i)].mx, s[Rs(i)].mx); 
		s[i].mn = min(s[Ls(i)].mn, s[Rs(i)].mn); 
	}
	inline void a_lazy(int i, int lz) {
		s[i].mxp += lz; 
		s[i].mnp += lz; 
		s[i].lz += lz; 
	}
	inline void push_down(int i) {
		if(s[i].lz) {
			a_lazy(Ls(i), s[i].lz); 
			a_lazy(Rs(i), s[i].lz); 
			s[i].lz = 0; 
		}
	}
	inline void build(int i, int l, int r) {
		s[i].l = l, s[i].r = r; 
		s[i].mxp = s[i].mnp = 0; 
		s[i].mx = {-INF, i}; s[i].mn = {INF, i}; 
		s[i].lz = 0; 
		if(l == r) 
			return ; 
		int mid = l + r >> 1; 
		build(Ls(i), l, mid); 
		build(Rs(i), mid + 1, r); 
		push_up(i); 
	}
	inline int querymxp(int i, int l, int r) {
		if(s[i].l >= l && s[i].r <= r) 
			return s[i].mxp; 
		push_down(i); 
		int ans = -INF; 
		if(s[Ls(i)].r >= l) ans = max(ans, querymxp(Ls(i), l, r)); 
		if(s[Rs(i)].l <= r) ans = max(ans, querymxp(Rs(i), l, r)); 
		return ans; 
	}
	inline int querymnp(int i, int l, int r) {
		if(s[i].l >= l && s[i].r <= r) 
			return s[i].mnp; 
		push_down(i); 
		int ans = INF; 
		if(s[Ls(i)].r >= l) ans = min(ans, querymnp(Ls(i), l, r)); 
		if(s[Rs(i)].l <= r) ans = min(ans, querymnp(Rs(i), l, r)); 
		return ans; 
	}
	inline pair<int, int> querymxval(int i, int l, int r) {
		if(s[i].l >= l && s[i].r <= r) 
			return s[i].mx; 
		push_down(i); 
		pair<int, int> ans = {-INF, -INF}; 
		if(s[Ls(i)].r >= l) ans = max(ans, querymxval(Ls(i), l, r)); 
		if(s[Rs(i)].l <= r) ans = max(ans, querymxval(Rs(i), l, r)); 
		return ans; 
	}
	inline pair<int, int> querymnval(int i, int l, int r) {
		if(s[i].l >= l && s[i].r <= r) 
			return s[i].mn; 
		push_down(i); 
		pair<int, int> ans = {INF, INF}; 
		if(s[Ls(i)].r >= l) ans = min(ans, querymnval(Ls(i), l, r)); 
		if(s[Rs(i)].l <= r) ans = min(ans, querymnval(Rs(i), l, r)); 
		return ans; 
	}
	inline void add(int i, int l, int r, int v) {
		if(s[i].l >= l && s[i].r <= r) {
			a_lazy(i, v); 
			return ; 
		}
		push_down(i); 
		if(s[Ls(i)].r >= l) add(Ls(i), l, r, v); 
		if(s[Rs(i)].l <= r) add(Rs(i), l, r, v); 
		push_up(i); 
	}
	inline void change(int i, int x, int c, int v) {
		if(s[i].l == s[i].r) {
			if(c < 0) {//opt:-
				s[i].mx = {v, x}; 
				s[i].mn = {INF, x}; 
			} else {//opt:+
				s[i].mx = {-INF, x}; 
				s[i].mn = {v, x}; 
			}
			return ; 
		}
		push_down(i); 
		if(s[Ls(i)].r >= x) change(Ls(i), x, c, v); 
		else change(Rs(i), x, c, v); 
		push_up(i); 
	}
#undef Ls
#undef Rs
} s; 
signed main() { 
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr); 
	cin >> T; 
	while(T --) {
		cin >> n >> m; 
		fer(i, 1, m) cin >> a[i]; 
		int cs = 0; 
		LL ans = 0; 
		s.build(1, 1, m); 
		fel(i, m, 1) {
			if(a[i] >= 0) {
				ans += a[i]; 
				cs ++; 
				s.add(1, 1, i, 1); 
				s.change(1, i, 1, a[i]); 
				if(cs <= n) continue; 
				cs -= 2; 
				int l = i, r = m, mid, cl = -1, cr = -1; 
				while(l <= r) {
					mid = l + r >> 1; 
					if(s.querymnp(1, i, mid) >= 2) {
						cr = mid; 
						l = mid + 1; 
					} else r = mid - 1; 
				}
				l = i, r = cr; 
				while(l <= r) {
					mid = l + r >> 1; 
					if(s.querymnp(1, i, mid) >= 2) {
						cl = mid; 
						r = mid - 1; 
					} else l = mid + 1; 
				}
				int t = s.querymnval(1, cl, cr).second; 
				s.add(1, 1, t, -2); 
				s.change(1, t, -1, a[t]); 
				ans -= 2 * a[t]; 
			} else {
				ans -= a[i]; 
				cs --; 
				s.add(1, 1, i, -1); 
				s.change(1, i, -1, a[i]); 
				if(cs >= 0) continue; 
				cs += 2; 
				int l = i, r = m, mid, cl = -1, cr = -1; 
				while(l <= r) {
					mid = l + r >> 1; 
					if(s.querymxp(1, i, mid) <= n - 2) {
						cr = mid; 
						l = mid + 1; 
					} else r = mid - 1; 
				}
				l = i, r = cr; 
				while(l <= r) {
					mid = l + r >> 1; 
					if(s.querymxp(1, i, mid) <= n - 2) {
						cl = mid; 
						r = mid - 1; 
					} else l = mid + 1; 
				}
				int t = s.querymxval(1, cl, cr).second; 
				s.add(1, 1, t, 2); 
				s.change(1, t, 1, a[t]); 
				ans += 2 * a[t]; 
			}
		}
		cout << ans << endl; 
	}
	return 0; 
}
```
::::
