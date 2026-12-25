模拟赛题，场切了。

### 思路：

容易想到状态是 $dp_r$ 表示干掉第 $r$ 只怪物后最多剩下多少钱；转移考虑枚举 $(l, r]$ 表示这是最后一把剑干掉的怪物区间。

于是我们首先要求干掉一个区间的怪至少要多少钱，肯定有限制 $r - l \le k$，对于 $i \in (l, r]$，干掉 $i$ 的剑肯定选择 $s_j \ge h_i$ 且 $c_j$ 最小的，我们设是 $w_i$，于是干掉这个区间的怪显然要买区间中所有 $w$ 中最大的那个，即 $\max\limits_{l < i \le r} w_i$。

于是有转移（其中 $s$ 是 $r$ 的前缀和数组）：

$$dp_r = \max\limits_{\begin{subarray}{c} r - l \le k \\ \max\limits_{l < i \le r} w_i \le dp_l \end{subarray}}\left( dp_l - \max\limits_{l < i \le r} w_i + s_r - s_l\right)$$

直接做是 $O(nk)$ 的，无法通过。

感觉不太好分析性质，应该是直接上数据结构进行优化？看到转移和区间 $\max$ 相关，一眼分治；设当前转移了 $[L, mid]$ 内部的贡献，现在考虑 $[L, mid]$ 向 $[mid + 1, R]$ 的贡献。

设 $a_i$ 表示 $i$ 到中间的 $w$ 最大值，于是状态转移可以变成：

$$dp_r = \max\limits_{\begin{subarray}{c} r - l \le k \\ \max(a_{l + 1}, a_r) \le dp_l \end{subarray}}\left( dp_l - \max(a_{l + 1}, a_r) + s_r - s_l\right)$$

直接枚举 $r \in [mid + 1, R]$ 然后考虑 $l$ 在 $[L, mid]$ 中给它的贡献的话，你分讨 $a_{l + 1}, a_r$ 的大小后你发现是三维偏序的限制，再套一个 cdq 直接就是 $O(n \log^3 n)$ 的？那咋办？

你发现上面的限制主要都是在 $l$ 处的，即 $\max(a_{l + 1}, a_r) \le dp_l$，而 $dp_l$ 不一定有单调性什么的，这导致枚举 $r$ 的时候不太好优化；于是这里我们枚举 $l$，首先如果 $a_{l + 1} > dp_l$ 那么不可能有贡献。

它会给 $[mid + 1, l + k]$ 内的 $r$ 可能造成贡献，然后分讨一下 $a_{l + 1}$ 和 $a_r$ 的大小，因为 $a$ 是左右分别单调的，所以 $\max(a_{l + 1}, a_r) = a_{l + 1}$ 的是一段前缀 $[mid + 1, pre]$（会直接造成 $dp_l - a_{l + 1} - s_l$ 的贡献），剩下的 $(pre, l + k]$ 中是取 $a_r$ 更大，要求 $a_r \le dp_l$，满足这个条件是也是一段前缀（因为 $dp_l$ 不是单调的，所以只能二分去找），与 $(pre, l + k]$ 取交得到的 $[l', r']$ 就是取 $a_r$ 更大的合法区间，于是 $l$ 会给这个区间带来 $dp_l - s_l$ 的贡献。

所以你相当于需要支持对右边区间的区间两种贡献的 chkmax，可以直接上线段树，但是没必要，直接扫描线加对顶堆常数更小。

时间复杂度为 $O(n \log^2 n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first

#define se second

#define lowbit(x) ((x) & (-(x)))

using namespace std;
typedef long long ll;
const int N = 5e5 + 10;
const ll inf = 1e16; 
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
		x = -x;
		putchar('-');
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
class pqeueu{
public:
	priority_queue<ll> P, Q;
	inline void fix(){
		while(!P.empty() && !Q.empty() && P.top() == Q.top())
		  P.pop(), Q.pop();
	}
	inline void ins(ll x){
		P.push(x);
	}
	inline void del(ll x){
		Q.push(x);
	}
	inline bool empty(){
		fix();
		return P.empty();
	}
	inline ll top(){
		fix();
		return P.empty() ? -inf : P.top();
	}
	inline void clear(){
		while(!P.empty())
		  P.pop();
		while(!Q.empty())
		  Q.pop();
	}
}X, Y;
struct Node{
	int s, c;
	inline bool operator<(const Node&rhs)const{
		if(s ^ rhs.s)
		  return s < rhs.s;
		return c < rhs.c;
	}
}A[N];
int n, m, k, x;
int h[N], suf[N], w[N], a[N];
ll s[N], f[N];
vector<pair<ll, bool>> In[N], Del[N];
inline void solve(int L, int R){
	if(L == R)
	  return ;
	int mid = (L + R) >> 1;
	solve(L, mid);
//	cout << "now: " << L << ' ' << R << '\n';
//	for(int i = L; i <= mid; ++i){
//		cerr << "data: " << i << ' ' << f[i] << '\n';
//		if(f[i] < 0){
//			puts("No");
//			exit(0);
//		}
//	}
	a[mid] = w[mid], a[mid + 1] = w[mid + 1];
	for(int i = mid - 1; i >= L; --i)
	  a[i] = max(w[i], a[i + 1]);
	for(int i = mid + 2; i <= R; ++i)
	  a[i] = max(w[i], a[i - 1]);
	for(int r = mid + 1; r <= min(mid + k, R); ++r)
	  if(a[r] <= f[mid])
	    f[r] = max(f[r], s[r] + f[mid] - s[mid] - a[r]);
	int head = mid;
	for(int l = mid - 1; l >= L; --l){
		if(a[l + 1] > f[l] || l + k < mid + 1)
		  continue;
		while(head + 1 <= R && a[head + 1] < a[l + 1])
		  ++head;
		// [mid + 1, l + k]
		int ql = mid + 1, qr = min(head, l + k); // a[r] < a[l + 1], f[r] = max(f[r], s[r] + max(f[l] - a[l + 1] - s[l]))
		if(ql <= qr){
//			cout << ql << ' ' << qr << '\n';
			In[ql].push_back({f[l] - a[l + 1] - s[l], 0});
			Del[qr].push_back({f[l] - a[l + 1] - s[l], 0});
		}
		ql = min(head, l + k) + 1, qr = 0; // a[l + 1] <= a[r] <= f[l], f[r] = max(f[r], s[r] - a[r] + max(f[l] - s[l]))
		int ll = mid + 1, rr = min(l + k, R);
		while(ll <= rr){
			int mid = (ll + rr) >> 1;
			if(f[l] >= a[mid])
			  qr = mid, ll = mid + 1;
			else
			  rr = mid - 1;
		}
//		assert(qr);
		if(ql <= qr){
//			cout << ql << ' ' << qr << '\n';
			In[ql].push_back({f[l] - s[l], 1});
			Del[qr].push_back({f[l] - s[l], 1});			
		}
	}
	X.clear(), Y.clear();
	for(int r = mid + 1; r <= R; ++r){
		for(auto t : In[r]){
			if(t.se)
			  Y.ins(t.fi);
			else
			  X.ins(t.fi);
		}
		if(!X.empty())
		  f[r] = max(f[r], s[r] + X.top());
		if(!Y.empty())
		  f[r] = max(f[r], s[r] - a[r] + Y.top());
//		if(r == 3053)
//		  cerr << f[r] << ' ' << X.top() << ' ' << Y.top() << '\n';
		for(auto t : Del[r]){
			if(t.se)
			  Y.del(t.fi);
			else
			  X.del(t.fi);
		}
		In[r].clear(), Del[r].clear();
	}
	solve(mid + 1, R);
}
int main(){
//	freopen("genshin_sample6.in", "r", stdin);
//	freopen("std.out", "w", stdout);
	n = read(), m = read(), k = read(), x = read();
	for(int i = 1; i <= n; ++i){
		f[i] = -inf;
		h[i] = read();
		s[i] = s[i - 1] + read();
	}
	for(int i = 1; i <= m; ++i)
	  A[i] = {(int)read(), (int)read()};
	sort(A + 1, A + m + 1);
	for(int i = m; i >= 1; --i)
	  suf[i] = (i == m) ? A[i].c : min(A[i].c, suf[i + 1]);
	for(int i = 1; i <= n; ++i){
		if(A[m].s < h[i]){
			puts("No");
			return 0;
		}
		int l = 1, r = m, ans = 0;
		while(l <= r){
			int mid = (l + r) >> 1;
			if(A[mid].s >= h[i])
			  ans = mid, r = mid - 1;
			else
			  l = mid + 1;
		}
		w[i] = suf[ans];
//		cout << i << ' ' << w[i] << '\n';
	}
	f[0] = x;
	solve(0, n);
//    for(int i = 0; i <= n; ++i){
//    	cout << i << ' ' << f[i] << '\n';
//	} 
	puts(f[n] >= 0 ? "Yes" : "No");
	return 0;
}
/*
genshin.exe < genshin_sample1.in > genshin_sample1.ans
genshin.exe < genshin_sample2.in > genshin_sample2.ans
genshin.exe < genshin_sample3.in > genshin_sample3.ans
genshin.exe < genshin_sample4.in > genshin_sample4.ans
genshin.exe < genshin_sample5.in > genshin_sample5.ans
genshin.exe < genshin_sample6.in > genshin_sample6.ans
genshin.exe < genshin_sample7.in > genshin_sample7.ans
genshin.exe < genshin_sample8.in > genshin_sample8.ans
genshin.exe < genshin_sample9.in > genshin_sample9.ans
genshin.exe < genshin_sample10.in > genshin_sample10.ans
genshin.exe < genshin_sample11.in > genshin_sample11.ans

wan.exe < genshin_sample11.in > genshin_sample11.ans

fc genshin_sample1.ans genshin_sample1.out
fc genshin_sample2.ans genshin_sample2.out
fc genshin_sample3.ans genshin_sample3.out
fc genshin_sample4.ans genshin_sample4.out
fc genshin_sample5.ans genshin_sample5.out
fc genshin_sample6.ans genshin_sample6.out
fc genshin_sample7.ans genshin_sample7.out
fc genshin_sample8.ans genshin_sample8.out
fc genshin_sample9.ans genshin_sample9.out
fc genshin_sample10.ans genshin_sample10.out
fc genshin_sample11.ans genshin_sample11.out
*/
```
