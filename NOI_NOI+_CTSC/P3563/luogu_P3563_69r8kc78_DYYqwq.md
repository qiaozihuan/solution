### [P3563 [POI2013] POL-Polarization](https://www.luogu.com.cn/problem/P3563)

有两问。一问是问最小是多少。

我们无法规避的就是一条边相连的两个点，这肯定是一对了（也就是说，最小值下界就是 $n-1$），能不能构造使得没有一个点能走出去两条边？也就是，对于 $u \rightarrow v$，$v$ 的所有边都是和 $u$ 类似对顶的？

到这里已经构造出来了。考虑按深度分层（假设 $1$ 为根）。

![](https://cdn.luogu.com.cn/upload/image_hosting/5m5mrvga.webp)

如图所示，奇数层向下指，偶数层向上指，我们由此实现了“对顶”。并且达到了理论下界。

考虑最大怎么算。

类似树上求对数的题，我们都要考虑在树的直径，直径中点，树的重心等等特殊点的性质。比如这个题，我们能感受到一定是让重心当作中介点，剩下的 $n-1$ 个点尽可能平分的互相指向（显然，非重心更难凑出平分的效果）。

![](https://cdn.luogu.com.cn/upload/image_hosting/jsb2of3v.png)

如图所示，$1$ 节点为重心。

显然它拥有许多子树，每个子树都可以选择是指向重心或是被重心指向。

我们现在要做的是尽量让指向重心的子树大小之和于被重心指向的子树大小之和几乎相等。

于是变成 0/1 背包问题。

但是考虑一个菊花图，自然如果针对每一个子树作为一个物品，直接炸掉。

经典 trick，考虑可以把两个子树合在一起，这样就变成了类似多重背包的操作（视相同体积为一种物品）。

因此可以进行二进制优化以及 `bitset` 优化。

考虑到这东西其实本质不劣，因为体积大小是公差为 $1$ 的等差数列，所以没有 `bitset` 最差就是 $O(n\sqrt{n})$，于是有一个 $\frac{1}{32}$ 的常数自然能过。

其实还是很简单嘛，下次不要做不出来了噢 qwq

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node
{
	int to , nxt;
}e[500010];
int n , tot , head[250010] , root , ans , sz[250010] , mxsz[250010] , cnt[250010];
bitset<250010> dp;
void add(int u , int v)
{
	++ tot;
	e[tot].to = v;
	e[tot].nxt = head[u];
	head[u] = tot;
}
void dfs(int u , int fa)
{
	mxsz[u] = 0 , sz[u] = 1;
	for(int i = head[u] ; i != 0 ; i = e[i].nxt)
	{
		int v = e[i].to;
		if(v == fa) continue;
		dfs(v , u);
		sz[u] += sz[v] , mxsz[u] = max(mxsz[u] , sz[v]);
	}
	mxsz[u] = max(mxsz[u] , n - sz[u]);
	if(root == 0 || mxsz[u] < mxsz[root]) root = u;
}
signed main()
{
	scanf("%lld" , &n);
	for(int i = 1 , u , v ; i < n ; i ++) scanf("%lld%lld" , &u , &v) , add(u , v) , add(v , u);
	dfs(1 , 0) , dfs(root , 0);
//	printf("root:%lld" , root);
	ans = -sz[root];
	for(int i = 1 ; i <= n ; i ++) ans += sz[i];
	for(int i = head[root] ; i != 0 ; i = e[i].nxt) cnt[sz[e[i].to]] ++;
	for(int i = 1 ; i <= n / 2 ; i ++) while(cnt[i] > 2) cnt[i] -= 2 , cnt[i << 1] ++;
	dp[0] = 1;
	for(int i = 1 ; i <= n ; i ++) while(cnt[i] --) dp |= (dp << i);
	int pos;
	for(int i = n / 2 ; i >= 0 ; i --) if(dp[i]){pos = i;break;}
//	printf("pos:%lld\n" , pos);
	printf("%lld %lld" , n - 1 , ans + pos * (n - pos - 1));
	return 0;
}
```
