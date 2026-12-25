不妨先假设我们一直删并删完了所有能删的边，可以发现什么性质？注意到最后一定只会剩下一条 $1\leadsto n$ 的路径 $\mathcal{P}$。这是因为如果剩下两条路径 $\mathcal{P,P^{\prime}}$，那么 $\mathcal{P^{\prime}}$ 上的边 $e\not\in \mathcal{P}$ 就一定会因为有 $\mathcal{P}$ 的保障而被删掉。

回到原问题，就是从始至终都有一条 $1\leadsto n$ 的路径 $\mathcal{P}$，在这条路径上的操作边都不被删掉，其余操作边都会被删掉。离线下来，考察最后剩下的这条路径 $\mathcal{P}$ 是什么。

由于连通性的限制是越来越紧的，因此重复删除一条边没有用，如果第一次没有成功，后面也一定不会成功。由此可以考虑令 $T_e$ 表示边 $e$ 第一次被尝试删除的时间戳。容易发现此时 $T_e$ 是互不相同的。

可以发现 $\mathcal{P}$ 上的 $\min\limits_{e\in \mathcal{P}} T_e$ 一定是所有路径中最大的。因为边会按照 $T_e=1,2,\dots$ 的顺序依次断掉，如果不取最大的那么实际最大的那条路径 $\mathcal{P}^{\prime}$ 一定比 $\mathcal{P}$ 更晚删除。同理分析可以得到，**$\mathcal{P}$ 一定是 $1\leadsto n$ 的所有路径中，将经过的 $T_e$ 排序后字典序最大的。**

其实可以进一步简化，将每条边的权值赋为 $w_e=2^{Q-T_e}$ 后，我们要求 $1\leadsto n$ 的最短路，这不是我们的 [The Classic Problem](https://www.luogu.com.cn/problem/CF464E) 吗，只不过这题性质更优秀，因为所有 $T_e$ 互异，可以直接用主席树维护哈希值做到 $O(\log Q)$ 比大小，再套 dij 可以做到 $O(m\log n\log Q)$，不是很优秀。

考虑如何用上此题边权的特殊性质。考察 dij 的本质，我们要每次从当前的扩展点集 $S$ 中找到 $\min\limits_{u\in S}\min\limits_{(u,v,w)\in E} \set{dis_u+w}$ 并扩展过去。我们声称，在本题的特殊限制中，**我们并不关注 $dis_u$ 的具体值，只需要找到扩展边权 $w_e$ 最小的那条边扩展即可**，也就是在 dij 的过程中我们将 $w_e$ 作为权重进行拓展。

为什么是对的？考虑归纳证明：

:::info[证明过程]
初始条件 $S=\set{1}$ 显然满足。

**归纳：** 假设现在有 $a,b\in S$，分别扩展出 $(a,*,w_e)$ 和 $(b,*,w_f)$ 两条边，若 $dis_a=dis_b$ 显然只依赖于 $w$ 的关系，因此不妨钦定 $dis_a<dis_b$。由于 dij 会按照 $dis$ 从小到大进行扩展，此时 $b\in S$ 已经被扩展出来，但是点 $a$ 可以扩展到的 $dis_a+w_e$ 还没有没被加入，因此要满足 $dis_a+w_e>dis_b$。我们需要说明：$(dis_a+w_e)$ 与 $(dis_b+w_f)$ 的大小关系，依赖且仅依赖于 $w_e$ 和 $w_f$ 的大小关系，分别证明：

- 若 $w_e<w_f$，我们需要证明 $dis_a+w_e<dis_b+w_f$，将 $dis_a<dis_b$ 与 $w_e<w_f$ 相加即可得证。
- 若 $w_e\ge w_f$，我们需要证明 $dis_a+w_e\ge dis_b+w_f$。考虑利用 $dis_a<dis_b$ 和 $dis_a+w_e>dis_b$ 这两个大小关系刻画出数的形态，不难发现，可以将这些数从高位到低位表示成：

$$
\begin{aligned}
dis_a &: \texttt{[S]{\color{blue}0}[T]0\dots} \\
dis_b &: \texttt{[S]{\color{blue}0}[T]1\dots} \\
{\color{green}dis_a+w_e} &: \texttt{[S]{\color{blue}1}[T]0\dots} \\
{\color{red}dis_b+w_f} &: \texttt{[S]{\color{blue}0}}\underbrace{\texttt{[T]0\dots}}_{\color{red}+w_f} \\
\end{aligned} \\
$$

其中蓝色的确定位是 $w_e$ 贡献的那一位。如图由于 $w_f\le w_e$，$w_f$ 只能在蓝色位的后面做出贡献，可以看出此时**蓝色位的偏序**保证了 $dis_a+w_e\ge dis_b+w_f$。

因此原命题得证。

:::

因此我们在做 dij 时将 $w_e$ 作为权重（$w_e$ 只是方便简化问题定义的量，对应到原问题当然就是 $T_e$ 的大小），每次从大根堆中找出 $T_e$ 最大的节点扩展即可。时间复杂度 $O(m\log n)$。

:::success[代码]

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N=200010;
int n,m,Q; 
int h[N],e[N],w[N],ne[N],idx; int eu[N],E[N];
void add(int u,int v) { e[idx]=v, ne[idx]=h[u], h[u]=idx++; }
typedef pair<int,int> PII;
priority_queue<PII> q;
int pre[N]; bool st[N]; bool vis[N];

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> m >> Q;
	memset(h,-1,sizeof(h)); idx=1;
	for (int i=1;i<=m;i++) 
	{ 
		int u,v; cin >> u >> v; 
		add(u,v); w[i]=Q+1; eu[i]=u;
	}
	for (int i=1;i<=Q;i++) 
	{
		cin >> E[i]; 
		if (w[E[i]]==Q+1) w[E[i]]=i;
	}
	
	q.push({Q+1,1});
	while (q.size())
	{
		auto [we,u]=q.top(); q.pop(); st[u]=true;
		for (int i=h[u];~i;i=ne[i]) 
		{
			int v=e[i];
			if (!st[v] && w[i]>w[pre[v]])
			{
				pre[v]=i;
				q.push({w[i],v});
			}
		}
	}
	for (int i=pre[n];i;i=pre[eu[i]]) vis[i]=true;
	for (int i=1;i<=Q;i++) cout << (!vis[E[i]] && w[E[i]]==i) << "\n";

	return 0;
}
```

:::
