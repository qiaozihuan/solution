## 简要题意

有一个 $n$ 个点 $m$ 条边的无向图，有 $k$ 种颜色，你可以对每个点染成 $k$ 种颜色中的任意一种，输出本质不同的染色方案个数。两个方案本质相同，当且仅当存在一个对图重新标号的方案，使得重新标号后这两张图染色方案相同。

答案对 $10007$ 取模。

$1\leq n\leq 10,1\leq m \leq 45,1\leq k\leq 30$

## 思路

看到要对本质不同的染色方案计数，自然想到 Burnside 引理。

考察 Burnside 引理，则本题中的群 $G$ 表示合法的重标号方案，一个重标号方案显然是可以用 $n$ 次置换描述的。所以这里的 $G$ 是 $n$ 次置换群的一个子群。考察怎样的置换存在于这个子群中，记这个置换为 $p$，则在子群中的充要条件应该是对于原图中的每一条边 $(i,j)$，$(p_i,p_j)$ 是原图中的边。

但是这样子让人不太放心，你怎么可以确定这个子群真的是一个群（换句话说，每个置换存在逆元且运算封闭）呢？

- 运算封闭性证明：假设是 $p\times q$，则 $(p_i,p_j)$ 变成了 $(p_{q_i},p_{q_j})$，这条边仍然存在，因为 $(p_i,p_j)$ 边存在，所以满足进入子群的充要条件，所以运算封闭。
- 存在逆元证明：发现置换的逆元需要将 $(p_i,p_j)$ 变成 $(i,j)$，这也是边到边的关系，同样符合进入子群的充要条件，所以存在逆元。

然后考察 $|X^g|$ 如何计算，也就是在重标号后本质不变的方案数，我们考虑令置换环的个数为 $c$，则同一个置换环内必须染成同一个颜色，不同的置换环内的点染色互相不影响，所以 $|X^g|$ 就是 $k^c$。数置换环最好的方法是直接 dfs，但是我图省事写的是并查集。

然后你就做完了。这道题 $n$ 太小了，不需要考虑减少置换数量，直接枚举全排列一个一个判断就好了。

时间复杂度期望 $O((m+n)\cdot n!)$ 可以通过本题。

## 代码

为什么大家都跑得这么快啊，我不理解。在这里放一个写得比较丑的代码。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 15, M = 45, mod = 10007;

bool g[N][N];
int n, m, k, p[N], fa[N], g2[M][2], kpow[N];
int ans, cnt, gcnt;

int find(int x){ return fa[x] == x ? x : fa[x] = find(fa[x]); }
int fastpow(int a, int b){
	int res=1;
	for(;b;a=1ll*a*a%mod,b>>=1) if(b&1) res=1ll*a*res%mod;
	return res;
}
int Add(int x, int y){return (x + y > mod ? x + y - mod : x + y);}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin >> n >> m >> k;
	for(int i=1,u,v;i<=m;i++){
		cin >> u >> v;
		g[u][v] = g[v][u] = 1;
		g2[i][0] = u;g2[i][1] = v;
	}
	kpow[0] = 1;
	for(int i=1;i<=n;i++) kpow[i] = kpow[i - 1] * k % mod;
	for(int i=1;i<=n;i++) p[i] = i;
	do{
		bool flag = 0;
		for(int i=1;i<=m;i++){
			if(!g[p[g2[i][0]]][p[g2[i][1]]]){
				flag = 1;
				break;
			}
		}
		if(flag) continue;
		for(int i=1;i<=n;i++) fa[i] = i;
		for(int i=1;i<=n;i++) fa[find(i)] = find(p[i]);
		cnt = 0;gcnt++;
		for(int i=1;i<=n;i++){
			if(find(i) == i) cnt++;
		}
		ans = Add(kpow[cnt], ans);
	} while(next_permutation(p + 1, p + n + 1));
	cout << ((1ll * ans * fastpow(gcnt, mod - 2)) % mod);
	return 0;
}
```
