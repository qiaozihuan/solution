### 思路：

考虑根号分治，若 $cnt_x < B$ 且 $cnt_y < B$ 或 $cnt_x \ge B$ 且 $cnt_y \ge y$ 时暴力记忆化计算。第一种情况复杂度为 $O(B)$，第二种情况最多有 $O(\frac{n^2}{B^2})$ 种，直接做时间复杂度为 $O(\frac{n^2}{B})$。

暴力即将 $x$ 与 $y$ 出现的位置归并起来，扫一遍维护前缀和，维护某个权值时的最小和即可线性。

现在只用考虑 $cnt_x \ge B$ 且 $cnt_y < B$ 情况，由于 $cnt_x \ge B$ 的 $x$ 最多只有 $\frac{n}{B}$ 个，故考虑对于每个暴力预处理出其它所有的答案。

如果你做过 [P4062 [Code+#1] Yazid 的新生舞会](https://www.luogu.com.cn/problem/P4062) 的线性做法，那你就应该会了。

考虑对于 $y$ 出现的每个位置，找到左边第一个未被标记的 $x$ 的位置后将 $x$ 标记；清空标记后再找右边第一个未被标记的 $x$ 的位置后将 $x$ 标记。

此时区间和可能为 $0$ 的贡献只可能对标记中的数有贡献，因为你考虑往左标记时没有标记到这个位置，那么从 $x$ 位置向右延申的前缀和肯定恒大于或恒小于 $0$；向右标记同理。

那么一个位置未被标记说明任何一个包含这个区间的 $c$ 的和肯定恒大于 $0$ 或恒小于 $0$，一定不会造成贡献。

我们需要支持维护上面找左边与右边第一个未被标记的点，需要支持撤销，于是只能使用 `set` 维护。

于是这部分时间复杂度为 $O(\frac{n}{B} n \log n) = O(\frac{n^2}{B} \log n)$，取 $B = \sqrt{n}$，总时间复杂度为 $O(N \sqrt{N} \log N)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 3e5 + 10, M = 1e6 + 10;
const ll INF = 1e18;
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
ll Ans;
int n, q, len, x, y, cnt;
int a[N], h[N], f[N], id[N], g[N], p[N];
ll ans[M], Min[N << 1], chk[N];
vector<int> now;
vector<int> V[N];
unordered_map<int, ll> mp[N];
vector<pair<int, int>> Q[N];
set<int> T, T1, T2;
inline ll get(){
	stack<int> T;
	Ans = -INF;
	ll vum = 0;
	int lst = 0, sum = 3e5;
	Min[sum] = 0;
	for(auto v : now){
		if(g[v] && g[v] != lst + 1){
			vum = 0, sum = 3e5;
			while(!T.empty()){
				int x = T.top();
				T.pop();
				Min[x] = INF;
			}
			Min[sum] = 0;
		}
		sum += f[v], vum += h[v];
		Ans = max(Ans, vum - Min[sum]);
		Min[sum] = min(Min[sum], vum);
		T.push(sum);
		if(g[v])
		  lst = g[v];
	}	
	while(!T.empty()){
		int x = T.top();
		T.pop();
		Min[x] = INF;
	}	
	return Ans;
}
inline void solve(int i){
	if((int)V[i].size() > len || V[i].empty() || !chk[i])
	  return ;
	reverse(V[i].begin(), V[i].end());
	for(auto v : V[i]){
		T.insert(v); 
		auto it = T2.upper_bound(v);
		if(it != T2.end()){
			T.insert(*it);
			T2.erase(*it);
		}
	}
	reverse(V[i].begin(), V[i].end());
	for(auto v : V[i]){
		auto it = T1.lower_bound(v);
		if(it != T1.begin()){
			--it;
			T.insert(*it);
			T1.erase(*it);
		}
	}
	for(auto v : T)
	  now.push_back(v);
	for(auto v : now){
		if(g[v]){
			f[v] = 1;
			T1.insert(v);
			T2.insert(v);
		}
		else
		  f[v] = -1;
	}
	chk[i] = get();
	T.clear(), now.clear();
}
bool End;
int main(){
//	open("A.in", "A.out");
	n = read(), q = read();
	len = sqrt(n);
	for(int i = 0; i < (N << 1); ++i)
	  Min[i] = INF;
	for(int i = 1; i <= n; ++i){
		a[i] = read();
		V[a[i]].push_back(i);
	}
	for(int i = 1; i <= n; ++i){
		h[i] = read();
		if((int)V[i].size() > len){
			p[++cnt] = i;
			id[i] = cnt;
		}
	}
	for(int i = 1; i <= q; ++i){
		x = read(), y = read();
		if(V[x].size() < V[y].size())
		  swap(x, y);
		if(((int)V[x].size() <= len && (int)V[y].size() <= len) || ((int)V[x].size() > len && (int)V[y].size() > len)){
			if(mp[x].count(y)){
				ans[i] = mp[x][y];
				continue;
			}
			auto it1 = V[x].begin(), it2 = V[y].begin();
			while(it1 != V[x].end() || it2 != V[y].end()){
				int t = 1e9;
				if(it1 != V[x].end())
				  t = min(t, *it1);
				if(it2 != V[y].end())
				  t = min(t, *it2);
				if(it1 != V[x].end() && (*it1) == t){
					f[t] = 1;
					++it1;
				}
				if(it2 != V[y].end() && (*it2) == t){
					f[t] = -1;
					++it2;
				}
				now.push_back(t);
			}
			mp[x][y] = ans[i] = get();
			now.clear();
		}
		else
		  Q[id[x]].push_back({i, y});
	}
	for(int tim = 1; tim <= cnt; ++tim){
		int x = p[tim], num = 0;
		for(auto v : V[x]){
			g[v] = ++num;
			T1.insert(v), T2.insert(v); 
		}
		for(auto t : Q[tim])
		  chk[t.se] = 1;
		for(int i = 1; i <= n; ++i)
		  if(i != p[tim])
		    solve(i);
		for(auto t : Q[tim])
		  ans[t.fi] = chk[t.se];
		for(auto t : Q[tim])
		  chk[t.se] = 0;
		x = p[tim];
		for(auto v : V[x])
		  g[v] = 0;
		T1.clear(), T2.clear();
	}
	for(int i = 1; i <= q; ++i){
		write(ans[i]);
		putchar('\n');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
