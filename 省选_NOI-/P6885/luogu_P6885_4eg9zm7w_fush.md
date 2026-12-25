我们先钦定 $x$ 在最长的那个子序列中，如果知道怎么统计两个答案，那么最后取 max 即可。

对于第一个答案。  
我们考虑把子序列拆成两部分，$x$ 的左边一部分，右边一部分。     
显然，右边递增，左边递减。我们需要维护以 $x$ 开始的最长上升子序列和最长下降子序列。

接下来是第二个答案。  
我们在维护第一个答案的时候，顺便维护方案数。  
如果转移的时候，长度相等，方案数相加即可。  
对于不在子序列的数，我们不在意它放在左或右，所以最终答案乘上 $2^{n - len}$。
```
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define FL(a,b,c) for(int a=(b),a##end=(c);a<=a##end;++a)
#define FR(a,b,c) for(int a=(b),a##end=(c);a>=a##end;--a)
#define lowbit(x) ((x)&-(x))
#define eb emplace_back
#define int long long
#define vt vector
#define ar(x) array<int,x>
#define PII pair<int, int>
#define max(a, b)({auto b5k5u7=(a);auto tmd67v8=(b);b5k5u7<tmd67v8?tmd67v8:b5k5u7;})
#define cmax(a, b)({auto tmd67v8=(b);(tmd67v8>a)&&(a=tmd67v8);})
#define min(a, b)({auto b5k5u7=(a);auto tmd67v8=(b);b5k5u7>tmd67v8?tmd67v8:b5k5u7;})
#define cmin(a, b)({auto tmd67v8=(b);(tmd67v8<a)&&(a=tmd67v8);})
constexpr int N = 2e5 + 10, mod = 1e9 + 7;
int n, a[N], b[N];
struct BIT{
	PII w[N];
	BIT(){FL(i, 1, N - 1)w[i] = {0, 1};}
	void g(PII&x, PII&y){
		if(y.first > x.first)x.first = y.first, x.second = 0;
		if(y.first == x.first)(x.second += y.second) %= mod;
	}
	void add(int x, PII&y){for(; x < N; x += lowbit(x))g(w[x], y);}
	void query(int x, PII&ans){
		for(; x; x -= lowbit(x))g(ans, w[x]);
		if(!ans.first)ans.second = 1;
	};
}c1, c2;
PII dp1[N], dp2[N];
int qpow(int a, int b = mod - 2, int ans = 1){
	for(;b;(a *= a) %= mod, b >>= 1)if(b & 1)(ans *= a) %= mod;
	return ans;
}
int32_t main(){
	cin.tie(0)->sync_with_stdio(0);
	cin >> n;
	FL(i, 1, n)cin >> a[i], b[i] = a[i];
	int m = (sort(b + 1, b + 1 + n), unique(b + 1, b + 1 + n) - b - 1);
	FL(i, 1, n)a[i] = lower_bound(b + 1, b + 1 + m, a[i]) - b;
	FR(i, n, 1){
		c1.query(m - a[i], dp1[i]), c2.query(a[i] - 1, dp2[i]);
		dp1[i].first++, dp2[i].first++;
		c1.add(m + 1 - a[i], dp1[i]), c2.add(a[i], dp2[i]);
	}
	int len = 0, ans = 0;
	FL(i, 1, n){
		int l = dp1[i].first + dp2[i].first - 1;
		if(l > len)len = l, ans = 0;
		if(len == l)(ans += dp1[i].second * dp2[i].second % mod) %= mod;
	}
	cout << len << " " << qpow(2, n - len, ans) << endl;
	return 0;
}
```
