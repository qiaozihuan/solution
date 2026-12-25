**本题解提供详细部分分讲解和代码。**

### 思路：

首先容易想到 $f_{l, r, k}$ 表示 $(l, r, k)$ 是否满足，可以刷表转移，即枚举一个 $i$ 使得 $T_{[r + 1, i]}$ 是某个 $S_i$ 的前缀，则：
$$
dp_{l, i, k + 1} = dp_{l, i, k + 1} \operatorname{or} dp_{l, r, k} [T_{[r + 1, i]} \ is \ good]
$$
然后考虑优化下状态，注意到**空串**也是好的，则若 $f_{l, r, k}$ 满足，可以在后面添加一个空串使得 $f_{l, r, k + 1}$ 也满足；即满足的 $k$ 是一段后缀。

则令 $f_{l, r}$ 表示使得 $(l, r, k)$ 满足的最小的 $k$，考虑从小到大枚举 $r$，从大到小枚举 $l$，转移：
$$
f_{l, r} = 1 + \min\limits_{i = l + 1}^{r + 1} f_{i, r} [T_{[l, i - 1]} \ is \ good]
$$
即枚举一个 $i$，使得 $T_{[l, i - 1]}$ 是某个 $S_i$ 的前缀；其中 $f_{r + 1, r} = 0$，代表选的是一个空串。

然后继续优化，注意到对于每个 $l$，满足 $T_{[l, r]}$ 是好的 $r$ 是一段前缀，故可以求出 $nxt_i$ 表示最大的 $j$ 使得 $T_{[i, j]}$ 是好的（可以使用二分求 $nxt_i$，时间复杂度为 $O(|T|n \log |T|)$，故状态转移方程可以变为：
$$
f_{l, r} = 1 + \min\limits_{i = l + 1}^{\min(nxt_l, r) + 1} f_{i, r}
$$
现在我们需要支持进行若干个强制在线的左端点单调递减的区间最小值的询问，使用单调栈和二分或者直接上线段树。

就可以做到 $O(|T|^2 \log |T|)$ 的时间复杂度。

该部分的 [Code](https://www.luogu.com.cn/record/189922612)（这个代码被卡哈希了请注意，可以使用双哈希）。

发现题目给了个 $K$ 很小的部分分，考虑从 $K$ 入手；容易发现使得 $(l, r, k)$ 合法的 $r$ 是一段前缀，那么更新下状态令 $dp_{l, k}$ 表示使得 $(l, r, k)$ 合法的最大的 $r$，则有转移方程;
$$
dp_{i, k} = \max\limits_{j = i}^{dp_{i, k - 1} + 1} nxt_j
$$
维护区间最大值可以用 ST 表或线段树，时间复杂度为 $O(|T|K)$，答案为：
$$
\sum_{i = 1}^n \sum_{k = 1}^K dp_{i, k} - i + 1 = \sum_{i = 1}^n \sum_{k = 1}^K dp_{i ,k} + nK - \sum_{i = 1}^n Ki = \sum_{i = 1}^n \sum_{k = 1}^K dp_{i ,k} + nK - \frac{n(n + 1)}{2}K
$$

该部分的 [Code](https://www.luogu.com.cn/record/190031795)。

继续考虑优化，设 $nxt_j = dp_{l, k - 1}$，则容易发现 $[1, j - 1]$ 范围内的点的 $nxt$ 值是不会造成贡献的；只有 $[j, dp_{l, k - 1}( = nxt_j) + 1]$ 范围内的点的 $nxt$ 才会造成影响。

故考虑令 $t_i$ 表示 $[i, nxt_i + 1]$ 范围内使得 $nxt_j$ 最大的那个 $j$。

则每次转移，令 $g_{i, k}$ 表示使得 $nxt_j = dp_{i, k}$ 的 $j$，则：
$$
g_{i, k} = t_{g_{i, k - 1}} \\
dp_{i ,k} = nxt_{g_{i, k}}
$$
则考虑建 $t_i \to i$ 的有向边构成一棵树，每次转移相当于由当且节点跳到了父亲节点，每个点的权值是 $nxt_i$。

那么我们若要求 $s_i = \sum\limits_{k = 1}^K dp_{i, k}$ 的话，相当于从 $i$ 开始，往上跳 $K - 1$ 个节点，算所有这些点的权值之和；直接树上倍增做即可。

然后再来看第二问，每次相当于在 $[l, dp_{l, k}]$ 范围内加上一个首项为 $dp_{l, k} - l + 1$ 公差为 $-1$ 的等差数列；经过二阶差分后，$dp_{l, k}$ 的贡献相当于以下几个操作：

- $d_l \gets d_l + dp_{l, k} - l + 1$。
- $d_{l + 1} \gets d_{l + 1} - dp_{l, k} + l - 2$。
- $d_{dp_{l, k} + 2} \gets d_{dp_{l, k} + 2}  + 1$。

即可以得到：
$$
d_l \gets d_l -lK + K + \sum_{k = 1}^K dp_{l, k} = d_l - lK + K + s_l \\
d_{l + 1} \gets d_{l + 1} + lK - 2K - \sum_{k = 1}^K dp_{l, k} = d_{r + 1} + lK - 2K - s_i \\
$$
然后还需要给 $i$ 节点和其上面 $K - 1$ 个父亲节点的权值 $+2$ 处都增加 $1$（这个树上差分解决要增加多少次）。

此时就解决了这两个问题。

总时间复杂度为 $O(|T| n \log |T| + |T| \log |T|)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define lowbit(x) x&(-x)
#define mkp(x, y) make_pair(x, y)
#define pi pair<ll,ll>
#define pii pair<ll,pair<ll,ll>>
#define iip pair<pair<ll,ll>,ll>
#define ppii pair<pair<ll,ll>,pair<ll,ll>>
#define fi first
#define se second
#define full(l,r,x) for(auto it = l; it != r; ++it) (*it)=x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1,s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i,l,r) for(register int i = l; i <= r; ++i)
#define _For(i,l,r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10, M = 22, base1 = 127, mod1 = 2045000011, base2 = 17, mod2 = 1e9 + 7;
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
struct Node{
	int v, id;
	bool operator<(const Node&rhs)const{
		if(v ^ rhs.v)
		  return v < rhs.v;
		return id > rhs.id;
	}
};
ll ans;
ll d[N];
int n, m, K;
int a[N], t[N], w[N], nxt[N], dp[N], sd[N], dep[N], FA[N], poww1[N], poww2[N];
int fa[M][N];
ll sum[M][N];
Node F[M][N];
int p1[11][N], p2[11][N];
vector<int> E[N];
char s[N];
bool f[N];
inline void add(int u, int v){
	E[u].push_back(v);
}
inline void init(){
	poww1[0] = poww2[0] = 1;
	for(int i = 1; i < N; ++i){
		poww1[i] = 1ll * base1 * poww1[i - 1] % mod1;
		poww2[i] = 1ll * base2 * poww2[i - 1] % mod2;
	}
}
inline pair<int, int> gethash(int l, int r){
	return {(p1[0][r] - 1ll * p1[0][l - 1] * poww1[r - l + 1] % mod1 + mod1) % mod1, (p2[0][r] - 1ll * p2[0][l - 1] * poww2[r - l + 1] % mod2 + mod2) % mod2};
}
inline void Hash(int id = 0){
	int m = strlen(s + 1);
	for(int i = 1; i <= m; ++i){
		p1[id][i] = (1ll * p1[id][i - 1] * base1 % mod1 + s[i]) % mod1;
		p2[id][i] = (1ll * p2[id][i - 1] * base2 % mod2 + s[i]) % mod2;
	}
}
inline Node query(int l, int r){
	int k = log2(r - l + 1);
	return max(F[k][l], F[k][r - (1 << k) + 1]);
}
inline void add(int l, int r, int v){
	d[l] += v;
	d[l + 1] += -v - 1;
	d[r + 2] ++;
}
inline void dfs(int u, int pre){
	f[u] = 1;
	sum[0][u] = w[u];
	fa[0][u] = pre;
	for(int i = 1; i < M; ++i){
		fa[i][u] = fa[i - 1][fa[i - 1][u]];
		sum[i][u] = sum[i - 1][u] + sum[i - 1][fa[i - 1][u]];
	}
	for(auto v : E[u]){
		if(f[v])
		  continue;
		FA[v] = FA[u];
		dep[v] = dep[u] + 1;
		dfs(v, u);
	}
}
inline void dfs2(int u){
	f[u] = 1;
	for(auto v : E[u]){
		if(f[v])
		  continue;
		dfs2(v);
		sd[u] += sd[v];
	}
}
bool End;
int main(){
//	open("A.in", "A.out");
	init();
	read(), n = m = read(), K = read();
	for(int i = 1; i <= m; ++i){
		scanf("%s", s + 1);
		Hash(i);
	}
	scanf("%s", s + 1);
	n = strlen(s + 1);
	Hash();
	for(int i = 1; i <= n; ++i){
		nxt[i] = i - 1;
		int l = i, r = n;
		while(l <= r){
			bool F = 0;
			int mid = (l + r) >> 1;
			auto now = gethash(i, mid);
			int len = mid - i + 1;
			for(int j = 1; j <= m; ++j){
				if(mkp(p1[j][len], p2[j][len]) == now){
					F = 1;
					break;
				}
			}
			if(F){
				nxt[i] = mid;
				l = mid + 1;
			}
			else
			  r = mid - 1;
		} 
		F[0][i] = {nxt[i], i};
		w[i] = nxt[i];
	}
	nxt[n + 1] = n, F[0][n + 1] = {n, n + 1};
	for(int j = 1; j < M; ++j)
	  for(int i = 1; i <= n + 1 && i + (1 << j) - 1 <= n + 1; ++i)
	    F[j][i] = max(F[j - 1][i], F[j - 1][i + (1 << (j - 1))]);
	for(int i = 1; i <= n; ++i){
		t[i] = query(i, nxt[i] + 1).id;
		add(t[i], i);
	}
	for(int i = n; i >= 1; --i){
		if(f[i])
		  continue;
		FA[i] = i;
		dfs(i, i);
	}
	for(int i = 1; i <= n; ++i){
		ll s = 0;
		int x = i;
		for(int j = M - 1; j >= 0; --j){
			if((K >> j) & 1){
				s += sum[j][x];
				x = fa[j][x];
			}
		}
		ans += s;
		d[i] += K + s - 1ll * i * K;
		d[i + 1] += 1ll * i * K - 2ll * K - s;
		++sd[i];
		if(dep[i] <= K - 1)
		  d[w[FA[i]] + 2] += (K - 1 - dep[i]);
		else
		  --sd[x];
	}
	for(int i = n; i >= 1; --i)
	  f[i] = 0;
	for(int i = n; i >= 1; --i){
		if(f[i])
		  continue;
		dfs2(i);
	}
	for(int i = 1; i <= n; ++i)
	  d[w[i] + 2] += sd[i];
	write(ans + 1ll * K * n - (1ll * n * (n + 1) >> 1) * K);
	putchar('\n');
	for(int i = 1; i <= n; ++i)
	  d[i] += d[i - 1];
	for(int i = 1; i <= n; ++i){
		d[i] += d[i - 1];
		write(d[i]);
		putchar(' ');
	}
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
