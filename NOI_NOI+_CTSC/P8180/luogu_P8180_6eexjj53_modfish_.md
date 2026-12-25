虽然我并没有想到笛卡尔树，但是经过仔细思考，我发现我建的好像就是笛卡尔树……

## 思路
本人在体育课上对着单杠瞪了一整节课，终于想出了这道题的做法（虽然十分抽象且复杂）。

首先，记 $cl_x$ 表示 $x$ 在 $l_i$ 中的出现次数，$cr_x$ 表示 $x$ 在 $r_i$ 中的出现次数。

让我们尝试往这个序列中放入最大值 $n$。容易发现，假设我们在位置 $i$ 上放了 $n$，则应有：

- $cl_i=cr_i=0$

- $cl_{i-1}>0,cr_{i+1}>0$

第一条是显然的，因为不存在任何 $a_j$ 会比 $n$ 还大，所以 $n$ 不会作为 $l_j$ 或 $r_j$ 出现。

第二条也是显然的，因为 $a_{i-1}<n,a_{i+1}<n$，所以必定有 $l_i=i-1,r_i=i+1$。

放入后，我们惊喜地发现：在这之后，$n$ 对其他元素都没有影响了。所以，我们可以直接把位置 $i$ 删掉。

接着，问题变成了一个子问题。于是我们可以对这个子问题继续求解。如果可以把这个序列删完，说明方案是存在的，否则不存在。

这个过程可以用一个栈来维护。详见代码。

实际上，在进行的过程中，我们可以唯一确定每一个位置会对应的 $l_i$ 和 $r_i$（在将数填到位置 $x$ 上时，当前序列上它左边相邻的位置一定是 $l_i$，右边相邻的位置一定是 $r_i$）。并且容易发现，所有开区间 $(l_i,r_i)$ 两两之间要么完全包含，要么不交。

于是，我们可以考虑对这些区间关系建成一棵树。每一个区间向最短的、包含它的区间连边。最后拉一个虚点 $0$，将所有根连到它上面。

建树过程也可以用一个栈来维护，详见代码。

回到我们最初的假设：不停地将序列的最大值放进去，然后删掉那个位置。事实上，如果 $(l_i,r_i)$ 包含 $(l_j,r_j)$，那么必须先删掉 $j$ 才能删掉 $i$。这是容易推导的。

也就是说，在删掉父亲前，要先删掉所有儿子。

于是，问题转换为了：有一棵树，每次可以删掉一个叶子，问有多少种删除方案？

设 $dp_x$ 表示将 $x$ 及其子树全部删掉的方案数。

实际上，一个方案实质上是 $x$ 子树内所有点编号的一个排列 $p_{x,i}$。只要这个排列中，元素的相对位置不发生改变，那么这个方案就是合法的。

考虑从 $x$ 的儿子 $j$ 转移。我们不妨先令 $p_{x,i}$ 为空，然后不断把 $p_{j,i}$ 合并上来。每次合并时，我们可以在不打乱 $p_{x,i}$ 和 $p_{j,i}$ 内部元素的顺序的情况下，任意地将 $p_{j,i}$ 中的元素插入 $p_{x,i}$。不难发现这总共有 $\binom{now}{siz_j}$ 种方案。其中，$now$ 表示算上 $j$，当前处理过的所有儿子的子树大小之和。

于是这么转移就可以了。复杂度 $O(n)$。

其实这棵树本质上就是笛卡尔树。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 1e6 + 5, p = 998244353;

int cl[maxn], cr[maxn], lt[maxn], rt[maxn];
int st[maxn], tp = 0, st2[maxn], tp2 = 0;
int head[maxn], nxt[maxn], to[maxn], cnt = 0, siz[maxn];
ll dp[maxn], fac[maxn], infa[maxn];

ll qpow(ll a, ll x){
	ll res = 1;
	while(x){
		if(x & 1) res = res * a % p;
		a = a * a % p;
		x >>= 1;
	}
	return res;
}
ll C(int n, int m){
	return fac[n] * infa[m] % p * infa[n - m] % p;
}
void match(int u, int v){
	nxt[++ cnt] = head[u], to[cnt] = v, head[u] = cnt;
}
void dfs(int x){
	siz[x] = dp[x] = 1;
	for(int i = head[x]; i; i = nxt[i]){
		int j = to[i];
		dfs(j);
		siz[x] += siz[j];
		dp[x] = dp[x] * dp[j] % p * C(siz[x] - 1, siz[j]) % p;
	}
}

int main(){
	int n;
	scanf("%d", &n);
	fac[0] = infa[0] = 1;
	for(int i = 1; i <= n; i ++) fac[i] = fac[i - 1] * i % p;
	infa[n] = qpow(fac[n], p - 2);
	for(int i = n - 1; i >= 1; i --) infa[i] = infa[i + 1] * (i + 1) % p;
	for(int i = 1; i <= n; i ++){
		int l;
		scanf("%d", &l);
		cl[l] ++; 
	}
	for(int i = 1; i <= n; i ++){
		int r;
		scanf("%d", &r);
		cr[r] ++; 
	}
	bool fl = false;
	for(int i = 1; i <= n; i ++){
		st[++ tp] = i;
		while(tp && cl[st[tp]] == 0 && cr[st[tp]] == 0){
			int x = st[tp --];
			lt[x] = st[tp], rt[x] = i + 1;
			if(cl[lt[x]]) cl[lt[x]] --;
			else fl = true;
			if(cr[rt[x]]) cr[rt[x]] --;
			else fl = true;
			if(fl) break;
			while(tp2 && lt[x] <= lt[st2[tp2]] && rt[st2[tp2]] <= rt[x]) match(x, st2[tp2 --]);
			st2[++ tp2] = x;
		}
		if(fl) break;
	}
	if(fl){
		printf("0\n");
		return 0;
	}
	dfs(st2[tp2]);
	printf("%lld\n", dp[st2[tp2]]);
	return 0;
}
```
