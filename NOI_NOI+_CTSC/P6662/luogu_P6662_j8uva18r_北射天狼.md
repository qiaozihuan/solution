# 目录



### subtask #1

### subtask #2

### subtask #3

### subtask #4

### 完整代码

----
[题目链接](https://www.luogu.com.cn/problem/P6662)

本题解主要借鉴了大佬 [7KByte](https://www.luogu.com.cn/user/119261) 的博客。


### subtask#1

观察到 $n,k\le 8$，可以并入 subtask#2 或者 subtask#3，在这里不做讨论。

### subtask#2

观察到 $n\le 15$，考虑枚举每一个点的颜色，由于点数较少，考虑状态压缩。

设当前状态为集合 $S$，用来表示图中每一个点有没有在集合中。若有状态集合 $K$，满足 $K \subseteq S$，且 $K$ 不为空集，其内部点也没有连边，则说明我们可以将 $S$ 中所有在 $K$ 中节点填上一种新的颜色。考虑预处理出所有像这样的 $K$，以方便进行状态转移。

显然我们可以用 $n$ 位二进制表示 $S$ 和 $K$。也就是对 $\forall_{1\le i \le n}$，有 $S$ 或 $K$ 的第 $i$ 位为 $1$，则说明点 $i$ 在 $S$ 或 $K$ 中。

考虑用数组 $check_{i}$ 维护节点 $i$ 能通过一条边能到达的点（不包括点 $i$，也同样用二进制表示）。显然，如果有状态 $K$ 对于任意节点 $i$ 有：```(K>>i) & 1```，则说明 $K$ 中包含点 $i$。此时如果 $K$ 又满足```(check[i] & k) == 1```，则说明 $K$ 中包含节点 $i$ 能一步到达的点，并且 $K$ 内部还有 $i$ 这个节点，说明其内部有点与 $i$ 连边。由上文可知，这样的 $K$ 明显是不符合要求的，用 ```vis[k] = 1```标记。


给出判断 $K$ 的代码：
```
for (int i=0;i<(1<<n);i++){//显然为 K 的值域
    for (int j=0;j<n-1;j++){ // 对节点数减去一方便进行二进制操作。
	    if (((i >> j) & 1) && (check[j] & i))//见上
	    vis[i] = 1;
	}
}
```

用数组 $f[i][S]$ 表示填了 $i$ 种颜色，当前状态为 $S$ 时的方案总数。

对于所有符合要求的状态 $K$，如果要将这些属于 $K$ 的点改变颜色，则就相当于求剩下的点的方案，由于 $K \subseteq S$，则去掉 $K$ 中的 $1$，也就是去掉属于 $K$ 的节点的 $S$，其结果显然为 $ K\oplus S$。因为 $S$ 中去掉 $K$ 后，填的颜色肯定也少一种。则我们得到了状态转移方程：

$$f[i][S] = \sum f[i-1][K \oplus S]$$

特别的 $f[0][0] = 1$。

那最后的答案是多少呢？

考虑枚举选择的颜色数 $j$，显然就有 $C_k^j$ 种选择方案。答案即为：

$$ans = \sum_{j=1}^n \space C^j_k \times f[j][2^n-1]$$

其中 $2^n - 1$ 为最终状态。

给出部分核心代码：
```
    void main(){
		f[0][0] = 1;
		for (int i=1,u,v;i<=m;i++){
			u = read(); v = read();
			u--,v--;
			check[u] |= (1 << v);
			check[v] |= (1 << u);
		}
		for (int i=0;i<(1<<n);i++){
			for (int j=0;j<n-1;j++){
				if (((i >> j) & 1) && (check[j] & i))//k has a circle inside
				    vis[i] = 1;
			}
		}
		for (int i=1;i<=n;i++){
			for (int j=1;j<(1<<n);j++){//非空子集
				for (int k = j;k;k = (k-1)&j){
					if (!vis[k]) f[i][j] = (f[i][j] + f[i - 1][j ^ k]) % Mod;
				}
			}
		}
		while (T--){
			int x,ans = 0;x = read();
			for (int i=1;i<=n;i++){
				ans = (ans + c(x,i) * f[i][(1 << n) - 1] % Mod) % Mod;
			}
			printf("%lld\n",ans);
		}
	}
```

总时间复杂度约为 $O(n3^n + Tn^2)$。

* Q.为什么枚举子集的复杂度为 $n3^n$ 次方？

* A.由[这篇讨论](https://www.luogu.com.cn/discuss/643825)可知，对于每一个 $n$ 位二进制数，枚举他的子集。假设它**有** $i$ 位是 $1$，他就有 $C_n^i$ 种情况，他的子集也就有 $2^i-1$ 种情况（空集不被计算在内），枚举了 $n$ 次。则最后的复杂度为 $O(n\sum_{i=1}^n C_n^i \times 2^i) = O(n(2+1)^n) = O(n3^n)$。枚举空集的复杂度可以忽略不计，所以不被计算在内。

---
### subtask3

观察到 $m\le 24$，则边就比较小，比较容易想到 $O(2^n)$ 的做法。

枚举每一条边的两个节点的状态是否相同，计算出不符合题目要求的方案数，用总方案减去即可。

但如果仅仅是这样做容易重复，考虑容斥原理。设有 $i$ 个点**及以上**不符合题目的方案为集合 $A_i$。

显然 $\vert A_i\vert = c_{n-i} \times k^{n-i}$，其中 $c_{n-i}$ 是有 $i$ 个点不合法的方案数。除了这 $i$ 个点其余点什么颜色都可以（注意看 $A$ 的定义），所以乘上 $k^{n-i}$。

如果你实在是不理解，建议可以看一下 [OI-WIKI](https://oiwiki.org/math/combinatorics/inclusion-exclusion-principle/)。

最后的结论是这样的：

$$\vert \bigcup_{i=1}^n A_i  \vert = \sum_{j=1}^n(-1)^{j-1} \vert A_{j}\vert$$

加了绝对值的集合表示集合的大小。

显然最后的答案是 $k^n - \vert \bigcup_{i=1}^{\min\{m,n\}} A_i  \vert$，因为总方案数是 $k^n$，不符合题目的总数是 $\vert \bigcup_{i=1}^{\min\{m,n\}} A_i  \vert$。即若 $n\ge m$，就不可能会有 $m+1$ 个点不符合题意（每条边至多产生一个不符合题意点点）。

将其化简：
$k^n - \vert \bigcup_{i=1}^{\min\{m,n\}} A_i  \vert$

$ =\vert \bigcup_{i=0}^{\min\{m,n\}} A_i  \vert$

$= \sum_{i=0}^{\min\{m,n\}}(-1)^ic_{n-i}\times k^{n-i}$

递归遍历每一条边，分为两端节点相同或不相同两种情况递归，如果最后遍历了偶数次，说明改变了偶数条边，由上可知要加方案数，否则减去方案数。

预处理出 $c_i$ 即可。

考虑使用可撤销并查集维护每一个点的相同状态，在递归每一条边的时候，如果这条边的两个端点已经是同一种颜色了，则直接返回，因为没有什么需要更新的了，是一种重复的情况。

如果不为空，则我们用可撤销并查集连边，表示这两个点是同种颜色，进行递归，再回滚回历史状态，再次递归即可预处理出 $c_i$。

注意，千万不可以写路径压缩，写一个见祖宗。

* Q.为什么不能写啊？

* A.因为我们要维护这个并查集树的结构，想一想，如果我们进行回滚历史状态操作时，发现有一些父亲为 $x$ 的节点，因为路径压缩，父亲节点变成了 $y$ ，无法维护 $x$ 所在的联通块不变，回滚历史状态操作自然也就错了。

递归代码：

```
	void dfs(int x,int cnt,int op){
    //x为边，cnt为下标，op就是把上面的公式正负号滚到下面了。
		if (x == m+1){
			c[cnt] += op;
			return ;
		}
		int fatheru = find(edge[x].u);
		int fatherv = find(edge[x].v);
		if (fatheru == fatherv){
		    return ;
		} else {
			dfs(x+1,cnt,op);
			f[fatheru] = fatherv;//ji fu ou zheng
			dfs(x+1,cnt-1,-op);
			f[fatheru] = fatheru;
		}
	}
```

---

### subtask 4#

观察一下，发现图变成了一堆环。

这不就好做了吗？统计每一个环的大小和个数，相乘即可。

假设这个长度为 $n$ 的环有 $f[n]$ 种填法，显然有：

$$f[3] = k(k-1)(k-2)$$

假如第 $1$ 个点和第 $n-1$ 个点颜色相同，第 $n$ 个点有 $k-1$ 种选法，则第 $2$ 个点的颜色和第 $1$，$n-1$ 个点不同。相当于把 $1$，$n-1$ 这两个点去掉后点环，因此方案数为 $(k-1)\times 
f[n-2]$。

假如第 $1$ 个点的颜色和第 $n-1$ 个点的颜色不同。则 $n$ 有 $k-2$ 种取值。相当于一个长度为 $n-1$ 的环。即 $(k-2)\times f[n-1]$。

综上：

$$f[n] = (k-1)f[n-2] +(k-2)f[n-1]$$

构造

$$f[n]+xf[n-1]=y(f[n-1]+xf[n-2])$$

所以： $y - x = k-2,yx = k-1$

用眼睛都能看出来：$x = 1,y = k-1$

所以 $\{f[n] +f[n-1]\}$ 为等比数列，公比为 $k-1$，第三项为 $(k-1)^3 -(k-1)$。

不妨用手推出 $f[4]$。若第 $1$ 点和 $3$ 颜色相同，则点 $4$ 和点 $2$ 各有 $k-1$ 种取法，为 $k\times(k-1)^2$，若不同，则各有 $k-2$ 种取法，化简知：

$f[4] = k\times(k-1)^2+(k-2)^2\times k\times (k-1)$

$= k\times(k-1)(k^2-4\times k + 4 + k-1)$

$=(k-1)(k^3-3k^2+3k -1) +(k-1)$

$= (k-1)^4 + (k-1)$

若 $n$ 是偶数：

$f[n] = -f[3] + \sum_{i=4}^{n} (-1)^i\times(f[i]  +f[i-1]) $

不难看出公比是 $1-k$，由等比数列求和公式：

$f[n] = -f[3] + (f[3]+f[4])\times \frac{1 - (1-k)^{n-3}}{1-(1-k)}$

$=-(k-1)^3+(k-1) + ((k-1)^3 +(k-1)^4)\times  \frac{1 - (1-k)^{n-3}}{k}$

$=-(k-1)^3+(k-1) + (k-1)^3k\times  \frac{1 + (k-1)^{n-3}}{k}$

$=-(k-1)^3+(k-1) + (k-1)^3 + (k-1)^{n}$

$=(k-1)^n + (k-1)$


当 $n$ 是奇数：

$f[n] = f[3] + \sum_{i=3}^{n-1} (-1)^i\times(f[i]  +f[i+1]) $

不难看出公比是 $1-k$，由等比数列求和公式：

$f[n] = f[3] -(f[3]+f[4])\times \frac{1 - (1-k)^{n-3}}{1-(1-k)}$

$=(k-1)^3-(k-1) - ((k-1)^3 +(k-1)^4)\times  \frac{1 - (1-k)^{n-3}}{k}$

$=(k-1)^3-(k-1) - (k-1)^3k\times  \frac{1 - (k-1)^{n-3}}{k}$

$=(k-1)^3-(k-1) - (k-1)^3 + (k-1)^{n}$

$=(k-1)^n - (k-1)$

综上：

$$f[n] = (k-1)^n + (-1)^n(k-1)$$

用一遍 dfs 统计出各个环的个数，代入计算即可。


### 完整代码
```
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int Mod = 1e9 + 7;
const int N = 1e5 + 5;
inline int read(){
	int s = 0,f = 1;char c = getchar();
	while (!isdigit(c)){if (c == '-')f = -1;c = getchar();}
	while (isdigit(c)){s = (s << 3) + (s << 1) + (c ^ 48);c = getchar();}
	return s*f;
}
int T,n,m;
namespace task1{
	int check[23];
	int vis[1 << 15];
	int f[16][1 << 15];
	int qpow(int x,int y){
		int res = 1;
		for (;y;y>>=1,x = x * x % Mod)
		    if (y & 1)
		        res = res * x % Mod;
		return res;
	}
	int c(int x,int y){
		if (x < y)
		    return 0;
		int sum = 1;
		for (int i=1;i<=y;i++){//y!/x! * (y - x)!
			sum = sum * (x-i+1) % Mod * qpow(i,Mod-2) % Mod;
		}
		return sum;
	}
	void main(){
		f[0][0] = 1;
		for (int i=1,u,v;i<=m;i++){
			u = read(); v = read();
			u--,v--;
			check[u] |= (1 << v);
			check[v] |= (1 << u);
		}
		for (int i=0;i<(1<<n);i++){
			for (int j=0;j<n-1;j++){
				if (((i >> j) & 1) && (check[j] & i))//k has a circle inside
				    vis[i] = 1;
			}
		}
		for (int i=1;i<=n;i++){
			for (int j=1;j<(1<<n);j++){
				for (int k = j;k;k = (k-1)&j){
					if (!vis[k]) f[i][j] = (f[i][j] + f[i - 1][j ^ k]) % Mod;
				}
			}
		}
		while (T--){
			int x,ans = 0;x = read();
			for (int i=1;i<=n;i++){
				ans = (ans + c(x,i) * f[i][(1 << n) - 1] % Mod) % Mod;
			}
			printf("%lld\n",ans);
		}
	}
}
namespace task2{
	int f[N],c[N];
	struct node{
		int u,v;
	}edge[N<<1];
	int qpow(int x,int y){
		int res = 1;
		for (;y;y>>=1,x = x * x % Mod)
		    if (y & 1)
		        res = res * x % Mod;
		return res;
	}
	int find(int x){
		if (x == f[x])
            return f[x];
        return find(f[x]);
	}
	void dfs(int x,int cnt,int op){
		if (x == m+1){
			c[cnt] += op;
			return ;
		}
		int fatheru = find(edge[x].u);
		int fatherv = find(edge[x].v);
		if (fatheru == fatherv){
		    return ;
		} else {
			dfs(x+1,cnt,op);
			f[fatheru] = fatherv;//ji fu ou zheng
			dfs(x+1,cnt-1,-op);
			f[fatheru] = fatheru;
		}
	}
	void main(){
		for (int i=1;i<=m;i++)
		    edge[i].u = read(),edge[i].v = read();
		for (int i=1;i<=n;i++)
		    f[i] = i;
		dfs(1,n,1);
		while (T--){
			int x,ans = 0;
			x = read();
			for (int i=0;i<=min(n,m);i++)
			    ans = (ans + c[n - i] * qpow(x,n - i) % Mod + Mod) % Mod;
			printf("%lld\n",(ans + Mod) % Mod);
		}
	}
}
namespace task3{
	struct node{
		int v,next;
	}tree[N<<1];
	int head[N],cnt,c[N],q[N],top=0;
	int vis[N];
	int qpow(int x,int y){
		int res = 1;
		for (;y;y>>=1,x = x * x % Mod)
		    if (y & 1)
		        res = res * x % Mod;
		return res;
	}
	int dfs(int u){
		vis[u] = 1;
		int sz = 1;
		for (int i=head[u];i;i=tree[i].next){
			int v = tree[i].v;
			if (vis[v])
			    continue;
			sz += dfs(v);
		}
		return sz;
	}
	int calc(int x,int y){
		return (qpow(x-1,y) + ((y&1)?-1:1) * (x-1)) % Mod;
	}
	void add(int u,int v){
		tree[++cnt].next = head[u];
		tree[cnt].v = v;
		head[u] = cnt;
	}
	void main(){	
		for (int i=1,u,v;i<=m;i++){
			u = read();v = read();
			add(u,v);
			add(v,u);
		}
		for (int i=1;i<=n;i++){
			if (!vis[i])
				c[dfs(i)]++;
		}
		for (int i=1;i<=n;i++)
			if (c[i])
			    q[++top] = i;
		while (T--){
			int x,ans = 1;
			x = read();
			for (int i=1;i<=top;i++){
				ans = ans * qpow(calc(x,q[i]),c[q[i]]) % Mod;
			}
			printf("%lld\n",(ans + Mod) % Mod);
		}
	}
}
signed main()
{
    n = read(); m = read(); T = read();
    if (n <= 15)
        task1::main();
    else if (m <= 24)
        task2::main();
    else 
	    task3::main();
	return 0;
}
```
