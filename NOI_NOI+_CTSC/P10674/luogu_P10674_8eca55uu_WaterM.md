首先肯定是钦定一个 $T$ 集合，然后找找符合条件的 $S$ 集有多少个。

然后这里点双的经典性质，圆方树缩一缩，转化为：
> 计算选择圆方树上任意圆点集合，其两两路径并上的方点的权值乘积的和。

这里妙妙地将方点权值设为 $2^{deg-1}$，圆点权值设为 $1$。然后一个 $T$ 集就对应一个圆方树上圆点的选集，$S$ 集的个数发现就是权值乘积乘 $2$。（每有两个方点共用一个圆点，就有重复，但是这里设置权值为 $2^{deg-1}$ 然后最外面乘 $2$ 就可以避免这件事）

然后 DP 算权值和。

这里设 $f_u$ 表示所有圆点的选集在 $u$ 的子树内，且 LCA 为 $u$ 的方案数。转移的时候可以记录一个辅助数组 $sum$，每往上一层就乘上对应权值即可。

时间复杂度 $O(n+m)$。

有些注意事项：
- DP 的时候要注意，DP 到一个方点的时候，可以认为这个点必须被选；而 DP 到一个圆点的时候，他可以被选入 $T$，也可以不被选入。  
  但同时要注意钦定 LCA 的限制。
- 更新 $sum$ 数组的时候也要注意上面的事情。
- 最后答案并不只是 $2\sum_{u是圆点} f_u+1$，方点同样可以作为 LCA。特殊处理一下就好。

```cpp
/*
Make Hefei Great Again!
Make ZKDFZ Great (Again???)!
*/
#include <bits/stdc++.h>
using namespace std;

//#define filename "xxx" 
#define FileOperations() freopen(filename".in", "r", stdin), freopen(filename".out", "w", stdout)
//#define multi_cases 1

#define inf 0x3f3f3f3f
#define Linf 0x3f3f3f3f3f3f3f3f
#define pii pair<int, int> 
#define ull unsigned long long
#define all(v) v.begin(), v.end()
#define upw(i, a, b) for(int i = (a); i <= (b); ++i)
#define dnw(i, a, b) for(int i = (a); i >= (b); --i)

template<class T> bool vmax(T &a, T b) { return b > a ? a = b, true : false; }
template<class T> bool vmin(T &a, T b) { return b < a ? a = b, true : false; }
template<class T> void clear(T &x) { T().swap(x); }

const int N = 1e6+2;

const int P = 998244353;
void vadd(int &a, int b) { a += b; if(a >= P) a -= P; }

int n, m;
vector<int> G[N];

int dfn[N], low[N], num;
stack<int> st;
vector<int> tr[N];
int knum;

void Tarjan(int u) {
	dfn[u] = low[u] = ++num;
	st.push(u);
	for(auto v : G[u]) {
		if(!dfn[v]) {
			Tarjan(v), vmin(low[u], low[v]);
			if(low[v] == dfn[u]) {
				++knum;
				while(!st.empty()) {
					int x = st.top();
					tr[x].push_back(knum), tr[knum].push_back(x);
					st.pop();
					if(x == v) break;
				}
				tr[u].push_back(knum), tr[knum].push_back(u);
			}
		}
		else vmin(low[u], dfn[v]);
	}
}

int pw[N];
int f[N], sum[N], ans;
void DFS(int u, int fa) {
	int a = u <= n ? 1 : pw[(int)tr[u].size() - 1];	//权值
	// cerr << u << ' ' << a << '\n';
	int prod = 1, s = 0;
	for(auto v : tr[u]) if(v != fa) {
		DFS(v, u);
		prod = 1ll * prod * (sum[v] + 1) % P;
		vadd(s, sum[v]);
	}
	if(u <= n) {	//圆点
		//两种钦定方法，钦定选或不选
		f[u] = (0ll + prod + prod - s - 1 + P) % P;
		sum[u] = (f[u] + 1ll * s * a) % P;
	}
	else {
		f[u] = 1ll * (prod - 1 + P) * a % P;
		sum[u] = f[u];
	}
}

void DFS2(int u, int fa) {
	int prod = 1, s = 0, a = u <= n ? 1 : pw[(int)tr[u].size() - 1];
	for(auto v : tr[u]) if(v != fa) {
		DFS2(v, u);
		prod = 1ll * prod * (sum[v] + 1) % P;
		vadd(s, sum[v]);
	}
	if(u > n) {
		vadd(ans, 2ll * (prod - s - 1 + P) * a % P);
	}
}

void WaterM() {
	cin >> n >> m;
	upw(i, 1, m) {
		int u, v;
		cin >> u >> v;
		G[u].push_back(v), G[v].push_back(u);
	}
	knum = n;
	upw(i, 1, n) if(!dfn[i]) Tarjan(i), st.pop();
	
	// upw(i, n+1, knum) {
		// cerr << i << ": ";
		// for(auto v : tr[i]) cerr << v << ' ';
		// cerr << '\n';
	// }
	
	pw[0] = 1;
	upw(i, 1, knum) pw[i] = pw[i-1] * 2 % P;
	DFS(1, 0);
	ans = 1;
	upw(i, 1, n) vadd(ans, 2 * f[i] % P);
	DFS2(1, 0);
	cout << ans << '\n';
}

signed main() {
#ifdef filename
	FileOperations();
#endif
	
	signed _ = 1;
#ifdef multi_cases
	scanf("%d", &_);
#endif
	while(_--) WaterM();
	return 0;
}


```
