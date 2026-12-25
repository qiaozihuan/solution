### 思路：

模拟赛题。

设 $p'_u = p_u - x_u(0 \le x_u \le p_u)$，则对于边 $(u, v, w)$ 有：

$$p_u - x_u + p_v - x_u = w_u$$

即：

$$x_u + x_v = p_u + p_v - w$$

故对于一个连通块，随便钦定其中的一个点为根 $rt$，若 $x_{rt}$ 是确定的，则连通块内的所有 $x$ 都确定了（但是可能有无解）。

对于这个连通块内的其它点都可以表示为 $x_i = a_i x_{rt} + b_i$，其中 $a_i \in \{1, -1 \}$，可以搜一遍得到。

然后考虑一个 $x_i$ 可能有多种表达形式（因为可以由多条边更新过来），若 $x_i = a_i x_{rt} + b_i = a_i'x_{rt} + b_{i'}$，则分讨一下：

- 若 $a_i = a_i'$，则想要使得 $x_{rt}$ 有解，只能 $b_i = b_i'$。

- 若 $a_i \ne a'_i$，则 $x_{rt} = \frac{b_i - b_i'}{-2a_i}$，因为 $x_{rt}$ 为整数，所以 $b_i - b_i'$ 必须为偶数；此时可以得到 $x_{rt}$ 只能为这个数。

因为有 $0 \le x_u \le p_u$，则 $0 \le a_ux_{rt} + b_u \le p_u$，这样可以解出若干个 $x_{rt}$ 的范围 $[l_i, r_i]$。

注意到一个连通块的贡献：

$$\sum x_u = x_{rt} \sum a_u + \sum b_u$$

故我们要找到 $x_{rt}$ 的最大值与最小值，即前面 $x_{rt}$ 的范围的交集的左右端点。

时间复杂度为 $O(N)$。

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
const int N = 5e5 + 10, INF = 2e9;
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
ll sa, sb, ans1, ans2;
int n, m, u, v, w, Min, Max;
int a[N], b[N], p[N];
bool f[N];
vector<pair<int, int>> E[N];
inline void add(int u, int v, int w){
	E[u].push_back({v, w});
	E[v].push_back({u, w});
}
inline void dfs(int u, int fa){
	sa += a[u], sb += b[u];
	f[u] = 1;
    if(a[u] < 0){
    	Min = max(Min, b[u] - p[u]);
    	Max = min(Max, b[u]);
	}
    else {
    	Min = max(Min, -b[u]);
    	Max = min(Max, p[u] - b[u]);
	}	
	if(Min > Max){
		puts("NIE");
		exit(0);
	}
	for(auto t : E[u]){
		int v = t.fi, w = t.se;
		if(v == fa)
		  continue;
		int h = w - b[u];
		if(f[v]){
			if(a[u] == a[v]){
				if((b[v] - h) & 1){
					puts("NIE");
					exit(0);
				}
				Min = max(Min, (b[v] - h) / (-2 * a[u]));
				Max = min(Max, (b[v] - h) / (-2 * a[u]));
				if(Min > Max){
					puts("NIE");
					exit(0);
				}				
			}
			else if(h != b[v]){
				puts("NIE");
				exit(0);
			}
		}
		else{
			a[v] = -a[u];
			b[v] = h;
			dfs(v, u);
		}
	}
}
bool End;
int main(){
	n = read(), m = read();
	for(int i = 1; i <= n; ++i)
	  p[i] = read();
	while(m--){
		u = read(), v = read(), w = read();
		add(u, v, p[u] + p[v] - w);
	}
	for(int i = 1; i <= n; ++i){
		if(f[i])
		  continue;
		Max = INF, Min = -INF;
		sa = sb = 0;
		a[i] = 1, b[i] = 0;
		dfs(i, 0);
//		cerr << Min << ' ' << Max << '\n';
		ans1 += min(Min * sa + sb, Max * sa + sb);
		ans2 += max(Min * sa + sb, Max * sa + sb);
	}
	write(ans1);
	putchar(' ');
	write(ans2);
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
