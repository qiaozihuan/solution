### 思路：

容易发现具有单调性，故考虑二分答案。

我们令 $(i, j)$ 表示第 $i$ 个炮台的第 $j$ 个炮弹，则 $(i, j)$ 能打到第 $k$ 个入侵者，当且仅当：

$$j \frac{T_1}{60} + (j - 1)T2 + \frac{\operatorname{dis}(X_i, Y_k)}{V} \le mid$$

此时建立 $k \to (i, j)$ 的边。

那么目前形成了一个二分图，左部点有 $nm$ 个，右部点有 $m$ 个，判断是否存在一个完美匹配，即最大匹配数位 $m$。

直接跑匈牙利算法即可，时间复杂度为 $O(N^5 \log W)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e4 + 10;
const db eps = 1e-7;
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
struct Point{
	db x, y;
}a[N], b[N];
db n, m, t1, t2, v;
int my[N], f[N];
vector<int> E[N];
inline db dis(Point A, Point B){
	return sqrt((A.x - B.x) * (A.x - B.x) + (A.y - B.y) * (A.y - B.y));
}
inline void add(int u, int v){
	E[u].push_back(v);
}
inline bool dfs(int u){
	for(auto v : E[u]){
		if(f[v])
		  continue;
		f[v] = 1;
		if(!my[v] || dfs(my[v])){
			my[v] = u;
			return 1;
		}
	}
	return 0;
}
inline bool check(db x){
	for(int i = 1; i <= m; ++i)
	  E[i].clear();
	for(int i = 1; i <= n; ++i){
		for(int k = 1; k <= m; ++k){
		    for(int j = 1; j <= m; ++j){
			    if(j * t1 + (j - 1) * t2 + dis(a[i], b[k]) / v <= x)
			      add(k, (i - 1) * m + j);
			    else
			      break;
			}		
		}
	}
	memset(my, 0, sizeof(my));
	for(int i = 1; i <= m; ++i){
		memset(f, 0, sizeof(f));
		if(!dfs(i))
		  return 0;
	}
	return 1;
}
bool End;
int main(){
	n = read(), m = read(), t1 = read(), t2 = read(), v = read();
	t1 /= 60.0;
	for(int i = 1; i <= m; ++i)
	  b[i] = {(db)read(), (db)read()};
	for(int i = 1; i <= n; ++i)
	  a[i] = {(db)read(), (db)read()};
	db l = 1, r = 1000000;
	while(r - l > eps){
		db mid = (l + r) / 2.0;
//		cerr << mid << ' ' << check(mid) << '\n';
		if(check(mid))
		  r = mid;
		else
		  l = mid;
	}
	printf("%.6lf\n", l);
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
