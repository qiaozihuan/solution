### 思路：

考虑在一个合法局面下（即激光不会射到炮台）一个格子 $(x, y)$，其至多会分别被**上下**、**左右**这两个方向的一条光线穿过。

> **证明：**  
> 考虑**反证**法：
> - 若从左、右边**分别**有一个激光射过来穿过（上、下同理）。
> - 故从左边射过来的激光必会**沿着**右边射过来的路径倒着最后击中右边的炮台（右边同理沿着左边炮台的路径击中左边的炮台）。  
> - 否则若从左边射过来**两条**穿过，这两个激光必会在某个点**重合**后穿过该 $(x, y)$，考虑重合的那个点，必须是一个**镜子**才行（不是镜子的话那就可能造成一个激光击中了这个炮台），否则不会使得方向重合，但是由于另外一条激光也照射到了这个镜子上使得**方向改变**；故不可能存在两个激光**重合**后照射到 $(x, y)$ 的路径。  
> - 故命题得证。

然后考虑每个炮台的选择，枚举 $(i, j, op)$ 其中 $op$ 表示是横着放的还是竖着放的，然后使用 dfs 枚举激光发射的过程。

若会撞到其它炮台，则 $op$ 不合法，则状态应为 $op \oplus 1$；故建边 $id_{i, j} + op \times nm \to id_{i, j} + (op \oplus 1) \times nm$。

其中 $id_{i, j} = (i - 1)m + j$。

然后考虑枚举空地 $(i, j)$，然后再枚举两个合法的炮台 $(x, a), (y, b)$ 且满足这两个炮台都能穿过 $(i, j)$。

故要么 $(x, a)$ 成立要么 $(y, b)$ 成立，则建边 $x + (a \oplus 1) \times nm \to y + b \times nm, y + (b \oplus 1) \times nm \to x + a \times nm$。

若仅存在一个合法炮台 $(x, a)$ 可以穿过 $(i, j)$，则必须使得 $(x, a)$ 成立，建边 $x + (a \oplus 1) \times nm \to x + a \times nm$。

最后跑一遍 2-SAT 即可。

时间复杂度为 $O(TN^4)$。

[**提交记录**](https://www.luogu.com.cn/record/194117170)

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x, y) (x + y >= mod) ? (x + y - mod) : (x + y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define pii pair<ll, pair<ll, ll>>
#define iip pair<pair<ll, ll>, ll>
#define ppii pair<pair<ll, ll>, pair<ll, ll>>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define full(l, r, x) for(auto it = l; it != r; ++it) (*it) = x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i, l, r) for(register int i = l; i <= r; ++i)
#define _For(i, l, r) for(register int i = r; i >= l; --i)
#define tidy(a) memset(a, 0, sizeof(a))
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 51, M = 4 * N * N;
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
int T, n, m, cnt, top, ccnt;
int dfn[M], low[M], scc[M], stk[M], id[N][N], h[2][N][N];
bool ri[M], F[M], f[N][N], pt[N][N], g[2][N][N];
char s[N][N];
vector<int> E[M];
bool vis[N][N][4];
int dx[] = {0, -1, 1, 0}, dy[] = {1, 0, 0, -1};
inline void add(int u, int v){
	E[u].push_back(v);
}
inline void to(int x, int y, int now, int id, int p){
	if(x < 1 || x > n || y < 1 || y > m || s[x][y] == '#')
	  return ;
	if(vis[x][y][now])
	  return ;
	f[x][y] = 1;
	vis[x][y][now] = 1;
	if(pt[x][y]){
		ri[id + p * n * m] = 1;
		add(id + p * n * m, id + (p ^ 1) * n * m);
		return ;
	}
	if(s[x][y] == '/')
	  now ^= 1;
	if(s[x][y] == '\\')
	  now ^= 2;
	to(x + dx[now], y + dy[now], now, id, p);
}
inline void tarjan(int u){
	dfn[u] = low[u] = ++cnt;
	stk[++top] = u;
	F[u] = 1;
	for(auto v : E[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u] = min(low[u], low[v]);
		}
		else if(F[v])
		  low[u] = min(low[u], dfn[v]);
	}
	if(dfn[u] == low[u]){
		++ccnt;
		while(1){
			int x = stk[top--];
			scc[x] = ccnt;
			F[x] = 0;
			if(x == u)
			  break;
		}
	}
}
inline void solve(){
	cnt = top = ccnt = 0;
	n = read(), m = read();
	for(int i = 1; i <= 2 * n * m; ++i){
		E[i].clear();
		dfn[i] = low[i] = scc[i] = F[i] = ri[i] = 0;
	}
	for(int i = 1; i <= n; ++i){
		scanf("%s", s[i] + 1);
		for(int j = 1; j <= m; ++j){
			id[i][j] = (i - 1) * m + j;
			if(s[i][j] != '-' && s[i][j] != '|')
			  pt[i][j] = 0;
			else
			  pt[i][j] = 1;
			h[0][i][j] = h[1][i][j] = g[0][i][j] = g[1][i][j] = 0;
		}
	}
	for(int i = 1; i <= n; ++i){
		for(int j = 1; j <= m; ++j){
			if(!pt[i][j])
			  continue;
			tidy(f), tidy(vis);
			if(j > 1)
			  to(i, j - 1, 3, id[i][j], 0);
			if(j < m)
			  to(i, j + 1, 0, id[i][j], 0);
			if(!ri[id[i][j]]){
				for(int x = 1; x <= n; ++x)
				  for(int y = 1; y <= m; ++y)
				    if(f[x][y] && s[x][y] == '.')
				      (h[0][x][y] ? (h[1][x][y] = id[i][j], g[1][x][y] = 0) : (h[0][x][y] = id[i][j], g[0][x][y] = 0));
			}
			tidy(f), tidy(vis);
			if(i > 1)
			  to(i - 1, j, 1, id[i][j], 1);
			if(i < n)
			  to(i + 1, j, 2, id[i][j], 1);
			if(!ri[id[i][j] + n * m]){
				for(int x = 1; x <= n; ++x)
				  for(int y = 1; y <= m; ++y)
				    if(f[x][y] && s[x][y] == '.')
				      (h[0][x][y] ? (h[1][x][y] = id[i][j], g[1][x][y] = 1) : (h[0][x][y] = id[i][j], g[0][x][y] = 1));				
			}
			if(ri[id[i][j]] && ri[id[i][j] + n * m]){
				puts("IMPOSSIBLE");
				return ;
			}
		}
	}
	for(int i = 1; i <= n; ++i){
		for(int j = 1; j <= m; ++j){
			if(s[i][j] != '.')
			  continue;
			if(!h[0][i][j]){
				puts("IMPOSSIBLE");
				return ;
			}
			if(h[1][i][j]){
				add(h[0][i][j] + (g[0][i][j] ^ 1) * n * m, h[1][i][j] + g[1][i][j] * n * m);
				add(h[1][i][j] + (g[1][i][j] ^ 1) * n * m, h[0][i][j] + g[0][i][j] * n * m);
			}
			else
			  add(h[0][i][j] + (g[0][i][j] ^ 1) * n * m, h[0][i][j] + g[0][i][j] * n * m);
		}
	}
	for(int i = 1; i <= n; ++i){
		for(int j = 1; j <= m; ++j){
			if(!pt[i][j])
			  continue;
			if(!dfn[id[i][j]])
			  tarjan(id[i][j]);
			if(!dfn[id[i][j] + n * m])
			  tarjan(id[i][j] + n * m);
		}
	}
	for(int i = 1; i <= n; ++i){
		for(int j = 1; j <= m; ++j){
			if(!pt[i][j])
			  continue;
			if(scc[id[i][j]] == scc[id[i][j] + n * m]){
				puts("IMPOSSIBLE");
				return ;				
			}
		}
	}
	puts("POSSIBLE");
	for(int i = 1; i <= n; ++i){
		for(int j = 1; j <= m; ++j){
			if(pt[i][j]){
				if(scc[id[i][j]] > scc[id[i][j] + n * m])
				  putchar('|');
				else
				  putchar('-');
			}
			else
			  putchar(s[i][j]);
		}
		putchar('\n');
	}
}
bool End;
int main(){
	T = read();
	while(T--)
	  solve();
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
