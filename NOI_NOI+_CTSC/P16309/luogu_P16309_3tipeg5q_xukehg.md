考虑 $O(n^2)$ 怎么做：设 $f_{u,i}$ 表示以 $u$ 为根的子树目前有一个大小为 $i$ 的连通块未处理（$i = 0$ 就是 $u$ 以内的子树已经处理完毕），合并就是直接树上背包，处理完后记得在 $f_{u,0}$ 加上 $f_{u,k} + f_{u,k + 1}$。

接下来考虑优化：首先需要知道一个 ~~广为人知的~~ 结论：容量为 $k$ 的树上背包，时间复杂度为 $O(nk)$。

由于作者太菜，证明部分由 deepseek 完成。

:::info[AI 的证明]
## 约定

- 树有 $n$ 个节点，以 $1$ 为根。
- $K$ 表示背包容量上限。
- $siz[u]$ 表示以 $u$ 为根的子树大小。
- 对于节点 $u$，其子节点依次为 $v_1,v_2,\dots,v_m$。
- 设子节点 $v_t$ 的子树大小为 $s_t=siz[v_t]$。
- 在合并第 $t$ 个子节点时，$u$ 已经合并了前 $t-1$ 个子节点，当前已合并大小为：

$$
S_{t-1}=1+\sum_{l=1}^{t-1}s_l
$$

注意这里加 $1$ 是因为 $u$ 自身也被计入。

---

## 单次合并代价

合并 $u$ 和子节点 $v$ 时，枚举满足：

$$
0\le i\le \min(S,K)
$$

$$
0\le j\le \min(T,K-i)
$$

其中 $S$ 是当前已合并大小，$T=siz[v]$。

因此单次合并的枚举次数为：

$$
C(S,T)=\sum_{i=0}^{\min(S,K)}\left(\min(T,K-i)+1\right)
$$

忽略常数项 $+1$，主要部分为：

$$
C(S,T)\asymp \sum_{i=0}^{\min(S,K)}\min(T,K-i)
$$

总时间复杂度就是所有合并操作的 $C(S,T)$ 之和。

---

## 核心证明

将所有子节点分成两类：

1. 大子节点：$siz[v] \ge K$
2. 小子节点：$siz[v] < K$

分别分析这两类子节点带来的总代价。

---

### 一、大子节点：$siz[v] \ge K$

设当前子节点 $v$ 的子树大小 $T \ge K$。

此时对于任意 $0 \le i \le K$，都有：

$$
K-i\le K\le T
$$

所以：

$$
\min(T,K-i)=K-i
$$

于是单次合并代价为：

$$
C(S,T)\le \sum_{i=0}^{K}(K-i)=O(K^2)
$$

也就是说，每次合并一个大小至少为 $K$ 的子节点，代价不超过 $O(K ^ 2)$。

接下来看这样的子节点最多有多少个。

所有大小至少为 $K$ 的子树彼此不相交，它们都是整棵树的一部分。  
因此，整棵树中大小至少为 $K$ 的子树数量最多为：

$$
\frac{n}{K}
$$

所以这一类合并的总代价为：

$$
O\left(\frac{n}{K}\cdot K^2\right)=O(nK)
$$

---

### 二、小子节点：$siz[v] < K$

设当前子节点 $v$ 的子树大小 $T < K$。

对于任意 $i$，都有：

$$
\min(T,K-i)\le T
$$

所以单次合并代价满足：

$$
C(S,T)\le \sum_{i=0}^{\min(S,K)}T \le (K+1)T=O(KT)
$$

也就是说，合并一个大小为 $T$ 的小子节点，代价为 $O(KT)$。

所有小子节点的子树大小之和不超过 $n$，因为它们彼此不相交，并且都包含在整棵树中。  
因此这一类合并的总代价为：

$$
O\left(K\sum T\right)=O(nK)
$$

---

#### 三、总代价

两类合并的总代价相加：

$$
O(nK)+O(nK)=O(nK)
$$

所以，容量上限为 $K$ 的树上背包，在利用 $siz$ 限制循环上界后，总时间复杂度为：

$$
\boxed{O(nK)}
$$

---

#### 为什么不是 $(O(n^2))$

如果每次合并都无脑枚举：

$$
i=0\dots K,\qquad j=0\dots K
$$

那么单次合并就是 $O(K^2)$，总复杂度会变成 $O(nK^2)$。

但实际代码中加入了两个限制：

1. $i\le siz[u]$
2. $j\le siz[v]$，且 $i+j\le K$

这两个限制使得大量无效枚举被跳过。  
再结合上面的“大子节点 / 小子节点”分类讨论，就能把总复杂度压到 $O(nK)$。

---

#### 特殊转移的影响

代码最后有一句类似：

$$
f[u][0]=f[u][0]+f[u][k]+f[u][k+1]
$$

这是每个节点只做一次的 $O(1)$ 转移。  
整棵树共有 $n$ 个节点，因此这部分总代价为：

$$
O(n)
$$

相对于 $O(nK)$ 可以忽略。

---

#### 代入本题

本题中容量上限为：

$$
K=k+1
$$

当取：

$$
k=\sqrt n
$$

时，

$$
K=\sqrt n+1
$$

于是总时间复杂度为：

$$
O(nK)=O\big(n(\sqrt n+1)\big)=O(n\sqrt n)
$$

因此该代码在 $k=\sqrt n$ 时的时间复杂度是：

$$
\boxed{O(n\sqrt n)}
$$

---

:::

有了这个结论后，我们容易想到对 $k$ 比较小的时候直接跑树上背包。

那 $k$ 比较大怎么做呢？观察到当 $k$ 比较大的时候，所有的合法方案中 $k$ 的数量是唯一的，证明就考虑同余方程即可，并且 $k$ 的数量是 $\sqrt n$ 级别的，所以我们可以考虑以此设计 dp。

我们设 $f_{u,i}$ 表示所有的以 $u$ 为根，大小为 $k + 1$ 的数量为 $i$ 的 **暂时合法**（即允许根还未划分，但不能已经无解）的方案数。

在合并两个连通块时，我们容易计算两个连通块的根所在的连通块的大小，如果两个连通块加起来小于 $k$，那么直接合并即可；如果大于 $k + 1$，我们直接无视；但如果恰好等于 $k$ 或者 $k + 1$，由于取模的问题，我们不能直接合并（不然会搞出 $k$ 与 $2$ 合并生成 $2$ 的错误情况）。

我们需要额外开一个 $sp1_u,sp2_u$ 表示根所在连通块大小为 $k$ 与 $k + 1$ 的方案数。容易写出以下转移（带 `'` 指的是旧版本）：

$$
p = siz_i - 1,p' = siz_i' - 1\\

sp1_u = sp1'_u \times f_{v,i}[p \equiv 0 \pmod k]
\\
sp2_u = sp2'_u \times f_{v,i}[p \equiv 0 \pmod k] + sp1'_u \times f_{v,i'}[p \equiv 1 \pmod k]
$$

以及合并子树的转移：

$$
p1 = siz_i - 1 \pmod k,p2 = siz_j - 1 \pmod k
\\
sp1_u \leftarrow \sum_{i}\sum_{j}f_{u,i} \times f_{v,j}[p1 + p2 = k]
\\
sp2_u \leftarrow \sum_{i}\sum_{j}f_{u,i} \times f_{v,j}[p1 + p2 = k + 1]
$$

但这样是存在一个问题的：我们有可能在合并时将 **已经处理的** 根所在连通块大小为 $1$ 与根所在连通块大小为 $k$ 的情况漏掉。所以特判一下 $p1 = 1,p2 = 0$ 的情况，补上一个 $sp1_u \leftarrow f_{u,i} \times sp1_u$ 的情况即可。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
using namespace std;
const int N = 1e5 + 5,K = 460,mod = 998244353;

bool bst;
int n,k;
vector<int> e[N];
int siz[N];
int f[N][K],tmp[N];
inline void dfs1(int u,int fa){
	siz[u] = 1;
	f[u][1] = 1;
	for (int v : e[u]){
		if (v == fa) continue;
		dfs1(v,u);
		for (int i = 0;i <= min(siz[u],k + 1);i++) 
			tmp[i] = f[u][i],f[u][i] = 0;
		for (int i = 0;i <= min(siz[u],k + 1);i++)
			for (int j = 0;j <= siz[v] && i + j <= k + 1;j++)
				f[u][i + j] = (f[u][i + j] + tmp[i] * f[v][j] % mod) % mod;
		siz[u] += siz[v];
	}f[u][0] = (f[u][0] + f[u][k] + f[u][k + 1] % mod) % mod;
}	
int sp1[N],sp2[N];
inline void dfs2(int u,int fa){
	siz[u] = 1;
	f[u][0] = 1;
	for (int v : e[u]){
		if (v == fa) continue;
		dfs2(v,u);
		for (int i = 0;i * k <= siz[u];i++) tmp[i] = f[u][i],f[u][i] = 0;
		int lst1 = sp1[u],lst2 = sp2[u];sp1[u] = sp2[u] = 0;
		for (int j = 0;j * k <= siz[v];j++){
			int num = (siz[v] - j) % k;
			if (num == 1) sp2[u] = (sp2[u] + lst1 * f[v][j] % mod) % mod;
			if (num == 0){
				sp1[u] = lst1 * f[v][j] % mod;
				sp2[u] = (sp2[u] + lst2 * f[v][j] % mod) % mod; 
			}
		}
		for (int i = 0;i * k <= siz[u];i++){
			for (int j = 0;j * k <= siz[v];j++){
				int num1 = (siz[u] - i) % k,num2 = (siz[v] - j) % k;
				if (num1 + num2 < k) f[u][i + j] = (f[u][i + j] + tmp[i] * f[v][j] % mod) % mod;	
				else if (num1 + num2 == k) sp1[u] = (sp1[u] + tmp[i] * f[v][j] % mod) % mod;
				else if (num1 + num2 == k + 1) sp2[u] = (sp2[u] + tmp[i] * f[v][j] % mod) % mod;
				if (num1 == 1 && num2 == 0) sp2[u] = (sp2[u] + tmp[i] * sp1[v] % mod) % mod;
			}
		}
		siz[u] += siz[v];
	}int num1 = siz[u] / k,num2 = siz[u] % k;
	if (num1 >= num2) f[u][num2] = (f[u][num2] + sp1[u] + sp2[u]) % mod;
}
bool bed;
void solve(){
	cin >> n >> k;
	for (int i = 1;i <= n;i++) e[i].clear(),sp1[i] = sp2[i] = 0;
	for (int i = 1,u,v;i < n;i++){
		cin >> u >> v;
		e[u].push_back(v);e[v].push_back(u);
	}
	for (int i = 1;i <= n;i++){
		for (int j = 0;j < K;j++){
			f[i][j] = 0;
		}
	}
	if (k <= 459){
		dfs1(1,0);
		cout << f[1][0] << "\n";	
	}
	else{
		dfs2(1,0);
		int num1 = siz[1] / k,num2 = siz[1] % k;
		if (num1 >= num2) cout << f[1][num2] << "\n";
		else cout << 0 << "\n";
	}
}
signed main(){
//	cerr << (&bst - &bed) / 1024.0 / 1024.0 << "\n"; 
	freopen("partition.in","r",stdin);
	freopen("partition.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin >> T;while (T--) solve();
	return 0;
}
```
