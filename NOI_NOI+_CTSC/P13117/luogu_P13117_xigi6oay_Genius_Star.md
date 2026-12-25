[**或许更好的阅读体验。**](https://www.cnblogs.com/rgw2010/p/19525731)

[**前置知识。**](https://www.luogu.com.cn/article/dv07cla2)

### 题意：

给定 $n$ 组 $(x_i, y_i)$，求一个 $(p, q)$ 对于任意 $i < n$ 满足 $x_i p + y_iq < x_{i + 1} p + y_{i + 1}q$ 且在此基础上 $p$ 最小时 $q$ 也要最小。

### 思路：

令 $a_i = x_{i + 1} - x_i, b_i = y_{i + 1} - y_i$，那么式子变为对于所有 $i < n$ 满足：

$$a_i p + b_i q > 0$$

分讨 $a_i$ 的正负：

- $a_i > 0$：$\frac{p}{q} > -\frac{b_i}{a_i}$。

- $a_i < 0$：$\frac{p}{q} < -\frac{b_i}{a_i}$。

- $a_i = 0$：要求 $b_i > 0$。

那么可以写成 $L < \frac{p}{q} < R$ 的形式，若 $L \ge R$ 则无解。

然后问题转化为 [P5179 Fraction](https://www.luogu.com.cn/problem/P5179)，使用 Stern-Brocot 树即可解决，相关算法可以看我这题的 [sol](https://www.luogu.com.cn/article/8ji9brq5)；这题因为可能会只有 $>\frac{a}{b}$ 或者 $<\frac{c}{d}$ 这种情况，特判一下即可。

时间复杂度为 $O(T(n + \log w))$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define mkp(x, y) make_pair(x, y)
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 11;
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
inline pair<int, int> getLR(vector<pair<char, int>> s){
	int len = s.size();
	int m = 0, n = 1, m_ = 1, n_ = 0;
	for(int i = 0; i < len; ++i){
		if(s[i].fi == 'L')
			m_ = s[i].se * m + m_, n_ = s[i].se * n + n_;
		else
			m = m + s[i].se * m_, n = n + s[i].se * n_;
	}
	return mkp(m + m_, n + n_);
}
inline vector<pair<char, int>> backLR(int m, int n){
	vector<pair<char, int>> ans;
	while(m && n && m != n){
		if(m < n){
			if(n % m == 0)
				ans.push_back({'L', n / m - 1});
			else
				ans.push_back({'L', n / m});
			n = n % m;
		}
		else{
			if(m % n == 0)
				ans.push_back({'R', m / n - 1});
			else
				ans.push_back({'R', m / n});
			m = m % n;
		}
	}
	return ans;
}
inline pair<int, int> getkfa(int m, int n, int k){
	auto V = backLR(m, n);
	int sum = 0, len = V.size();
	for(int i = 0; i < len; ++i)
		sum += V[i].se;
	if(sum < k)
		return mkp(-1, -1);
	vector<pair<char, int>> fa;
	for(int i = 0; i < len; ++i){
		if(!k)
			break;
		if(V[i].se <= k){
			fa.push_back(V[i]);
			k -= V[i].se;
		}
		else{
			fa.push_back(mkp(V[i].fi, k));
			k = 0;
		}
	}
	return getLR(fa);
}
inline pair<pair<int, int>, pair<int, int>> range(int p, int q){
	auto s = backLR(p, q);
	int len = s.size();
	int m = 0, n = 1, m_ = 1, n_ = 0;
	for(int i = 0; i < len; ++i){
		if(s[i].fi == 'L')
			m_ = s[i].se * m + m_, n_ = s[i].se * n + n_;
		else
			m = m + s[i].se * m_, n = n + s[i].se * n_;
	}
	return mkp(mkp(m, n), mkp(m_, n_));
}
inline pair<int, int> getlca(int a, int b, int c, int d){
	auto A = backLR(a, b), B = backLR(c, d);
	int s1 = 0, s2 = 0;
	for(auto v : A)
		s1 += v.se;
	for(auto v : B)
		s2 += v.se;
	if(s1 < s2){
		swap(a, c), swap(b, d);
		swap(A, B);
	}
	vector<pair<char, int>> lca;
	int j = 0;
	for(int i = 0; i < (int)A.size(); ++i){
		int s = A[i].se;
		while(j < (int)B.size() && s){
			if(B[j].fi != A[i].fi)
				break;
			if(B[j].se <= s){
				s -= B[j].se;
				++j;
			}
			else{
				B[j].se -= s;
				s = 0;
			}
		}
		if(j == (int)B.size() || s){
			lca.push_back(mkp(A[i].fi, A[i].se - s));
			break;
		}
		lca.push_back(A[i]);
	}
	return getLR(lca);
}
inline int getdep(int m, int n){
	int sum = 0;
	auto V = backLR(m, n);
	for(auto t : V)
		sum += t.se;
	return sum;
}
inline pair<int, int> closest(int a, int b, int c, int d){
	int d1 = __gcd(a, b), d2 = __gcd(c, d);
	a /= d1, b /= d1, c /= d2, d /= d2;
//	cerr << a << ' ' << b << ' ' << c << ' ' << d << '\n';
	if(c == 2e9 && d == 1)
		return mkp(max(a / b + 1, 1ll), 1);
	if(!a && b){
		auto V = backLR(c, d);
		if(V.empty())
		  return mkp(1, 2);
		else if(V[0].fi == 'L'){
			if((int)V.size() == 1)
			  ++V[0].se;
			else{
				while((int)V.size() > 1)
				  V.pop_back();
			}
			return getLR(V);
		}
		else
		  return mkp(1, 1);
	}
	auto t = getlca(a, b, c, d);
	int depa = getdep(a, b), depb = getdep(c, d);
	if(t.fi == c && t.se == d){
		if(depb + 1 == depa){
			auto V = backLR(a, b);
			V.push_back(mkp('R', 1));
			t = getLR(V);			
		}
		else{
			auto V = backLR(c, d);
			V.push_back(mkp('L', 1));
			t = getLR(V);
			if(1ll * t.fi * b < 1ll * a * t.se){
				int x = 0;
				if(V.size() == 1 || (V[V.size() - 2].fi == 'R'))
					x = V.size();
				else
					x = V.size() - 1;
				V = backLR(a, b);
				if((int)V.size() == x + 1)
					V.push_back(mkp('R', 1));
				else{
					while((int)V.size() > x + 1)
						V.pop_back();						
				}
				t = getLR(V);
				
			}
		}
	}
	else if(t.fi == a && t.se == b){
		if(depa + 1 == depb){
			auto V = backLR(c, d);
			V.push_back(mkp('L', 1));
			t = getLR(V);
		}
		else{
			auto V = backLR(a, b);
			V.push_back(mkp('R', 1));
			t = getLR(V);
			if(1ll * t.fi * d > 1ll * c * t.se){
				int x = 0;
				if(V.size() == 1 || (V[V.size() - 2].fi == 'L'))
					x = V.size();
				else
					x = V.size() - 1;
				V = backLR(c, d);
				if((int)V.size() == x + 1)
					V.push_back(mkp('L', 1));
				else{
					while((int)V.size() > x + 1)
						V.pop_back();						
				}
				t = getLR(V);					
			}
		}
	}
	return t;
}
int T, n;
int x[N], y[N], a[N], b[N];
inline void solve(){
	n = read();
	for(int i = 1; i <= n; ++i)
		x[i] = read(), y[i] = read();
	int La = 0, Lb = 1, Ra = 2e9, Rb = 1;
	for(int i = 1; i < n; ++i){
		a[i] = x[i + 1] - x[i];
		b[i] = y[i + 1] - y[i];
		swap(a[i], b[i]);
//		cerr << a[i] << ' ' << b[i] << '\n';
		if(!a[i]){
			if(b[i] <= 0){
				puts("IMPOSSIBLE");
				return ;
			}
			continue;
		}
		if(a[i] > 0){
			if(b[i] >= 0)
				continue;
			if(1ll * (-b[i]) * Lb > 1ll * La * a[i])
				La = -b[i], Lb = a[i];
			continue;
		}
		if(a[i] < 0){
			if(b[i] <= 0){
				puts("IMPOSSIBLE");
				return ;				
			}
			if(1ll * b[i] * Rb < 1ll * Ra * (-a[i]))
				Ra = b[i], Rb = -a[i];
			continue;
		}
	}
	if(1ll * La * Rb >= 1ll * Ra * Lb){
		puts("IMPOSSIBLE");
		return ;	
	}
//	swap(La, Ra), swap(Lb, Rb);
//	swap(La, Lb), swap(Ra, Rb);
	auto t = closest(La, Lb, Ra, Rb);
	write(t.se);
	putchar(' ');
	write(t.fi);
	putchar('\n');
}
signed main(){
	T = read();
	for(int now = 1; now <= T; ++now){
		printf("Case #%lld: ", now);
		solve();
	}
	return 0;
}
```
