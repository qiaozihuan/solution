:::info[生活小技巧]
碰到区间包含类型的问题可以试图转换成树。
:::

## 思路

我们可以试图把本题转换成森林：把分手的 CP 俩的座位连成线段，看成一段区间，再把直接包含关系的两个区间连边，如图。

:::align{center}
![](https://cdn.luogu.com.cn/upload/image_hosting/owo5xciv.png)
:::

考虑使用容斥原理统计答案。我们先允许分手的 CP 复合。如上图，我们可以用类似括号序列的思想，枚举所有人，如果是男生，加入一个东西中，如果是女生，从中选出一个男生。显然对于每一位女生来说，她能选的男友数就是当前节点的深度[^1]（默认根的深度为 $1$），那么总的答案就是所有节点的深度的乘积。

[^1]: 为什么感觉有点炸裂？？？

别忘了题目不允许分手又复合的情况出现。我们令 $c_u$ 表示 $u$ 的祖先中的没有复合的 CP 数量，答案当然也是 $\prod\limits_{i=1}^{n} c_i$。我们使用树上 DP，设 $f_{u,i}$ 为当 $u$ 的祖先中有 $i$ 对复合的 CP 时，以 $u$ 为根的子树的答案数。我们令 $v \in \operatorname{son}u$。转移的话，分两种情况，$v$ 是否复合：如果 $v$ 复合，对 $u$ 的贡献就是 $-f_{v,i}$（因为我们要减去 CP 复合的情况），否则就是 $f_{v,i+1}\times i$（参考前面允许复合的统计）。

总答案就是 $\prod\limits_{r} f_{r,1}$，其中 $r$ 表示森林中每棵树的根。

## ACCode

```cpp
#include <cstdio>
#include <algorithm>
#include <vector>
#include <cstring>
#include <stack>
using namespace std;
typedef long long ll;
#ifdef __unix__
#define getchar getchar_unlocked
#endif 

int read() {
	int x = 0; char c = getchar();
	while (c < '0' || c > '9')
		c = getchar();
	while (c >= '0' && c <= '9') {
		x = (x<<1)+(x<<3)+(c^'0'); 
		c = getchar();
	} 
	return x;
}

const int maxn = 3e3+5;
const ll mod = 1e9+7;

vector<int> G[maxn];
bool isr[maxn]; 
ll f[maxn][maxn],tmp[maxn];
int col[maxn<<1];

void ddd(int u, int d) {
	for (int v : G[u]) ddd(v,d+1);
	for (int i = 1; i <= d+1; i++) tmp[i] = 1;
	for (int v : G[u])
		for (int i = 1; i <= d+1; i++)
			tmp[i] = tmp[i]*f[v][i]%mod;
	for (int i = 1; i <= d; i++) 
		f[u][i] = ((tmp[i+1]*i%mod-tmp[i])%mod+mod)%mod;
}

int mian() {
	int n = read();
	for (int i = 1; i <= n; i++)
		col[read()] = col[read()] = i;
	stack<int> s;
	for (int p = 1; p <= (n<<1); p++) {
		// 类似括号序列建树 
		if (s.empty()) {
			s.push(col[p]);
			isr[col[p]] = 1;
			// 如果是根就标记 
		} else if (s.top() != col[p]) {
			G[s.top()].push_back(col[p]);
			s.push(col[p]);
		} else s.pop();
	}
	ll ans = 1;
	for (int r = 1; r <= n; r++)
		if (isr[r]) {
			ddd(r,1);
			ans = ans*f[r][1]%mod;
		}
	printf("%lld\n",ans);
	return n;
}

int main() {
	int T = read();
	while (T--) {
		int n = mian();
		for (int i = 1; i <= n; i++) {
			col[i] = isr[i] = 0;
			G[i].clear();
		} // 多测不清空，__________ 
	}
	return 0;
}
```
