竞选最诡异的做法：**差分约束**。

首先我们显然可以去掉所有 $C_i=0$ 的区间，那么我们只有形如“区间 $[l_i,r_i]$ 内至少要放一个点”的限制，以及“总点数为 $k$”的限制。为了方便，我们将 $n$ 修改为未被 $C_i=0$ 区间覆盖的位置数量，$m$ 修改为 $C_i=1$ 的区间数量。

设 $d_i(0\leq i\leq n)$ 表示前 $i$ 个位置总共放置了多少个点。那么显然有：$0\leq d_i-d_{i-1}\leq 1$。

对于区间 $[l_i,r_i]$，有限制：$d_{r_i}-d_{l_i-1}\geq 1$。

由于点数为 $k$，因此有限制：$k\leq d_n-d_0\leq k$。

考虑建出差分约束图，结点 $i$ 代表 $d_i$。那么以上限制可以看作下列连边：

- $i\to i+1$，边权为 $1$。
- $i+1\to i$，边权为 $0$。
- $r_i\to l_{i-1}$，边权为 $-1$。
- $0\to n$，边权为 $k$。
- $n\to 0$，边权为 $-k$。

由于题目保证了有解，因此这张图中一定没有负环。

考虑怎么判断 $p$ 这个位置必须放置一个点，这等价于禁止 $p$ 放点之后就无解，也就是把 $p-1\to p$ 的边权改从 $1$ 改为 $0$ 之后会出现负环。

注意到存在负环等价于存在简单负环，因为如果是复杂环，我们可以把它拆成两个环，一定有一个是负的。因此以下“负环”均指“简单负环”。

那么我们可以观察一些性质：

**性质 1**：如果强行断掉 $0\to n$ 边权为 $k$ 和 $n\to 0$ 边权为 $-k$ 的边，则图中唯一可能的负环是 $i\to i+1\to i$，费用为 $-1$。

原因：假设我们从 $u$ 出发，往后（也就是往编号大的方向）走到了 $v$，然后 $v$ 需要走一条前向边。

- 如果走回 $u$：那么只有 $v=u+1$ 时费用为 $-1$，其余情况费用均为非负整数。
- 如果走到了 $u$ 以前的点 $x$：
    - 如果我们接下来从 $x$ 直接向后走到 $u$，同理，费用一定是非负的。
    - 如果 $x$ 之后又往前跳到了点 $y$，则点 $y$ 再也回不到 $u$ 了，否则就不是简单环了。

**性质 2**：如果强制走 $n\to 0$ 费用为 $-k$ 的边，则唯一可能的负环是 $0\to 1\to\dots\to n\to 0$，费用为 $-1$，此时 $n=k$。

这个应该比较显然。

---

那么我们只剩下强制走 $0\to n$ 这条边的情况了。

我们发现，“将 $p-1\to p$ 的边权改为 $0$ 之后出现负环”，等价于“原图中存在一个包含 $p-1\to p$ 的零环”。由于我们钦定了必须走 $0\to n$，那么这个零环一定形如：$0\to n\rightsquigarrow p-1\to p\rightsquigarrow 0$。

**性质 3**：$n\rightsquigarrow p-1$ 的路径一定不会走正向边（$i\to i+1$ 的边），$p\rightsquigarrow 0$ 同理。

原因：如果路径包含 $u\to v\to v+1$（其中 $u\gt v$），则其费用至少为 $0$，一定不如从 $u$ 每次往前走一步走到 $v+1$。

这样，我们可以直接用 DP 求出 $f_i$ 和 $g_i$ 两个数组，分别表示 $i\to 0$ 且只能往前走的最短路，和 $n\to i$ 每次只能往前走的最短路。

那么综合以上信息，我们可以得到必选点的三个条件：

- 如果存在 $i\to i-1$ 的权值为 $-1$ 的边，则 $i$ 必选。
- 如果 $n=k$，则所有点都必选。
- 如果 $k+1+f_{i-1}+g_i=0$，则 $i$ 必选。

时间复杂度 $O(n+m)$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 1e5 + 5;
int N,k,M,n,m;
int l[MAXN],r[MAXN];
int radd[MAXN];
int cnt[MAXN],rid[MAXN];
bool ok[MAXN];
int mxl[MAXN],mnr[MAXN];
int f[MAXN],g[MAXN];

int main(){
	scanf("%d%d%d",&N,&k,&M);
	for (int i = 1;i <= M;i ++){
		int l,r,v;
		scanf("%d%d%d",&l,&r,&v);
		if (v){
			::l[++m] = l;
			::r[m] = r;
		}else{
			radd[l] ++;
			radd[r + 1] --;
		}
	}
	for (int i = 1;i <= N;i ++)radd[i] += radd[i - 1];
	for (int i = 1;i <= N;i ++){
		cnt[i] = cnt[i - 1] + !radd[i];
		if (!radd[i])rid[cnt[i]] = i;
	}
	n = cnt[N];
	memset(mxl,0xc0,sizeof(mxl));
	memset(mnr,0x3f,sizeof(mnr));
	for (int i = 1;i <= m;i ++){
		l[i] = cnt[l[i] - 1] + 1;
		r[i] = cnt[r[i]];
		// printf("%d %d\n",l[i],r[i]);
		if (l[i] == r[i])ok[l[i]] = true;
		l[i] --;
		mxl[r[i]] = max(mxl[r[i]],l[i]);
		mnr[l[i]] = min(mnr[l[i]],r[i]);
	}
	if (n == k){
		for (int i = 1;i <= n;i ++)printf("%d\n",rid[i]);
		return 0;
	}
	f[0] = 0;
	for (int i = 1;i <= n;i ++){
		f[i] = f[i - 1];
		if (mxl[i] >= 0)f[i] = max(f[i],f[mxl[i]] + 1);
	}
	g[n] = 0;
	for (int i = n - 1;i >= 0;i --){
		g[i] = g[i + 1];
		if (mnr[i] <= n)g[i] = max(g[i],g[mnr[i]] + 1);
	}
	vector<int> ans;
	// for (int i = 0;i <= n;i ++)printf("i %d f %d g %d\n",i,f[i],g[i]);
	for (int i = 1;i <= n;i ++){
		if (ok[i] || f[i] + g[i - 1] == k + 1){
			ans.push_back(i);
			// printf("%d ok\n",i);
		}
	}
	if (ans.empty()){
		printf("-1\n");
		return 0;
	}
	for (auto it : ans)printf("%d\n",rid[it]);
	return 0;
}
```
::::
