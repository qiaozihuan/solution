小分讨，场切了。

### 思路：

显然你发现切两条上面的特殊边对下面不会造成任何影响，所以你至少要切一条链上的边。

分讨一下。

#### Case 1：切一条链上的边

设切了 $(i, i + 1)$，然后还要切一个特殊边，如果切了 $(i, i + 1)$ 后原图依然连通的话贡献是 $0$，那么此时你要切一个特殊边使得原图不连通。

于是 $(i, i + 1)$ 只有被恰好一个特殊边跨过时，切它和跨过它的边才会得到贡献 $i(n - i)$。

#### Case 2：切两条链上的边

#### Case 2.1：切两条割边

显然，如果切了一条割边，另外一条不切割边是不优的。

而如果切了一个 $(i, i + 1)$ 的割边，会得到 $i(n - i)$ 的贡献，而割边之间贡献是独立的，所以直接找最大和次大的即可。

如何判定是不是割边？可以转化为被 $0$ 个特殊边跨过，于是前面区间加用差分维护下即可。

#### Case 2.2：切两条非割边

此时显然如果图连通没有贡献，所以肯定要求把图分割开，你思考一下形式，如果切 $(i, i + 1), (j, j + 1)$ 的话，那么一定是 $[i + 1, j]$ 是连通的，外面不连通。

于是你可以暴力枚举 $[l, r]$ 切满足其内单独连通，左右两边分别连通，此时贡献是 $len(n - len)$，显然当 $len$ 接近 $\frac{n}{2}$ 时最优，即我们要让 $r - l + 1$ 尽可能接近 $\frac{n}{2}$。

先考虑如何快速判定 $[l, r]$ 满足限制，如果不满足限制，说明存在一个特殊边与 $[l, r]$ 有交，且**只交了一个端点**，于是想到维护与每个相交的线段集合 $f_x = \{ i | a_i \le x < b_i\}$，那么只要 $f_{l - 1} = f_r$ 则合法。

集合相等直接和哈希，离散化即可；然后对所有 $f$ 相同的拿出来单独处理，可以走指针或者二分找距离 $i + \frac{n}{2}, i - \frac{n}{2}$ 最近的点。

------

时间复杂度为 $O(n \log n)$，可以用哈希表与走指针做到线性。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) (x) & (-(x))
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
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
mt19937_64 R(time(0));
ll ans, ans2;
int n, m, a, b, cnt;
int d[N];
ull f[N], h[N];
vector<int> V[N];
ll get(ll x){
	return x * (n - x);
}
long long findEdges(int N, std::vector<int> A, std::vector<int> B){
    n = N, m = A.size();
	for(int i = 0; i < m; ++i){
		a = A[i], b = B[i];
		if(a > b)
		  swap(a, b);
		++d[a], --d[b];
		ll w = R();
		f[a] += w, f[b] -= w;
	}
	for(int i = 0; i < n; ++i){
		if(i)
		  f[i] += f[i - 1];
		h[++cnt] = f[i];
	}
	sort(h + 1, h + cnt + 1);
	cnt = unique(h + 1, h + cnt + 1) - (h + 1);
	for(int i = 0; i < n; ++i){
		f[i] = lower_bound(h + 1, h + cnt + 1, f[i]) - h;
		V[f[i]].push_back(i);
	}
	for(int i = 1; i <= cnt; ++i){
		if((int)V[i].size() <= 1)
		  continue;
//		cerr << "now: " << i << '\n';
		for(auto v : V[i]){
//			cerr << v << ' ';
			auto it = lower_bound(V[i].begin(), V[i].end(), v + (n >> 1));
			if(it != V[i].end())
			  ans = max(ans, get((*it) - v));
			if(it != V[i].begin())
			  ans = max(ans, get((*prev(it)) - v));
			it = lower_bound(V[i].begin(), V[i].end(), v - (n >> 1));
			if(it != V[i].end())
			  ans = max(ans, v - get((*it)));
			if(it != V[i].begin())
			  ans = max(ans, v - get((*prev(it))));
		}
//		cerr << '\n';
	}
//	cerr << ans << '\n';
	ll mx = 0, _mx = 0;
	for(int i = 1; i < n; ++i){
		d[i] += d[i - 1];
		if(!d[i]){
			ll w = get(i);
			if(w >= mx){
				_mx = mx;
				mx = w;
			}
			else if(w > _mx)
			  _mx = w;
		}
		else if(d[i] == 1){
			ans2 = max(ans2, get(i));
//			cerr << "solve: " << i << '\n';
		}
	}
//	cerr << mx << ' ' << _mx << ' ' << ans2 <<'\n';
	ans = max({ans, mx + _mx, ans2});
    return (ans << 1);
}
```
