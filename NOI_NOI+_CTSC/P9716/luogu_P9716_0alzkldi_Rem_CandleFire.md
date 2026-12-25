模拟赛搬了这题，感觉很神奇，写篇题解记录一下。

[推销博客](https://www.luogu.com.cn/user/421421#article)

### 分析与做法

首先将每一个 $a_i$ 向 $i$ 连一条有向边，这样的好处是可以从环上往外建立出外向基环树（似乎是这个名字），方便了后续的操作。对于基环树，我们自然要找环，这里采取了拓扑排序找环的方式，当然也可以深搜等方法，不多赘述。

接下来我们要对给出的点 $S$ 的位置进行讨论。

若 $S$ 不在环上，则很显然问题转化成了单纯的树上问题，因为用其它颜色为 $0$ 的点将 $S$ 覆盖掉对于答案没有意义。考虑树上问题如何去做。设 $f_{u,i}$ 表示以 $u$ 为根的子树中，节点 $u$ 的颜色改变了 $i$ 次的最大价值。有初始化 $f_{u,i}=x\times w_u-i\times p_u $。这里的意思是，对于一个不是 $S$ 的节点 $u$，赋值奇数次可以获得价值（即 $x=i\bmod 2$），以节点 $S$ 为根时刚好相反（即 $x=(i+1)\bmod2$）。

设 $v$ 是 $u$ 的子节点，有转移 $f_{u,i}=\max_{j=0}^{i} {f_{v,j}}$，$j$ 要小于等于 $i$ 的原因是在 $u$ 的子树之下不存在节点比 $u$ 颜色改变了更多次，可能会覆盖之前的某次赋值结果，特殊的是，$S$ 可以允许取到 $j=i+1$。这个转移可以通过简单的前缀取最大值优化到 $O(n^2)$。

对于 $S$ 不在环上的情况，答案就是 $\max(f_{S,0},f_{S,1})$，表示节点 $S$ 不改变，或只改变一次颜色，更多的改变一定不优。

对于 $S$ 在环上的情况，每次处理到环的一个节点时，可以顺便考虑了它的子树，即基本套路：先处理子树，再考虑环上问题。而子树事实上也能通过上述 DP 来解决，只是要增加判断避免通过环上的边。此时拓扑排序求环的方便之处就得到了体现（打标记简单，代码简短）。处理了每一个子树之后，考虑环上如何处理。

仍然设环上的点 $u$ 改变颜色的次数为 $c_u$，且初始时设 $c_S=1$，不妨设 $S$ 为环的起点，**则顺着有向边的方向 $c_u$ 单调不增且极差小于等于 $2$**。考虑感性理解，想象一个环，起始点是 $S$，设节点 $T$ 指向了 $S$ 作为环的结束边。

- 若 $S$ 点需要被染白，则由 $T$ 将 $S$ 染色，符合结论。
- 若需要将 $S$ 之后的若干点染黑，则从 $S$ 开始将以下点染黑即可，符合结论（这也是一开始将 $c_u$ 设为 $1$ 的意义）。
- 若染黑之后需要将其中一段染白，则需从 $T$ 开始绕环染色，符合结论。
- 不会出现超过两段的黑白交替的情况，这是染色方式决定的。

综上所述呢，我们感性理解了这一个结论。不妨设从 $l_1=S$ 开始环上的点依次为 $l_2,l_3\dots,l_m$，其中 $l_m=T$。设 $d_{i,j}$ 表示前 $i$ 个环上点，其中第 $i$ 个点颜色改变的次数和 $S$ 相差 $j$ 的最大价值（$j=0,1,2$）。

考虑如何转移，每次枚举 $k$ 表示节点 $S$ 的改变次数，每个 $i=2,3\dots,m$ 转移时对于 $j=0,1,2$ 分别写式子就行了，不难写。

- $d_{i,0}=d_{i-1,0}+f_{l_i,k}$。
- $d_{i,1}=\max(d_{i-1,0},d_{i-1,1})+f_{l_i,k-1}$。

$d_{i,2}$ 的情况是类似的，懒得写了。答案就是所有的 $k$ 中 $d_{m,j}$ 最大值的最大值。

代码实现略有些细节，注释了。时间复杂度 $O(n^2)$。

### Code

```
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=5e3+5;
const LL Inf=1e18;
int n,m,S;
int in[N],cir[N],lp[N];
LL f[N][N],d[N][4],w[N],p[N];
vector<int> g[N],ng[N];
void Find_Circle(int u) // 找环 
{
	if(u==S&&m) return ; // 找完一圈 
	lp[++m]=u; // 记录 
	for(auto v:g[u]) 
		if(!cir[v]) Find_Circle(v);
}
void Circle() // 拓扑排序标记环 
{
	queue<int> q;
	for(int i=1;i<=n;i++) if(!in[i]) q.push(i);
	while(!q.empty())
	{
		int u=q.front(); q.pop();
		cir[u]=1; // 不在环上为 1，在为 0 
		for(auto v:ng[u])
			if(in[v]&&!(--in[v])) q.push(v);
	}
}
void Solve_Tree(int u)
{
	for(int i=0;i<=n;i++)
	{
		int x=(i&1); x^=(u==S);
		f[u][i]=x*w[u]-i*p[u]; // 初始化 
	}
	f[u][n+1]=-Inf;
	for(auto v:g[u])
	{
		if(!cir[v]) continue; // 防止环上的点沿着环走
		Solve_Tree(v);
		LL mx=f[v][0];
		for(int j=0;j<=n;j++)
		{
			f[u][j]+=(u==S?max(mx,f[v][j+1]):mx);
			mx=max(mx,f[v][j+1]); // 前缀 max 优化 
		}
	}
}
int main()
{
	scanf("%d%d",&n,&S);
	for(int i=1;i<=n;i++) scanf("%lld",&w[i]);
	for(int i=1;i<=n;i++) scanf("%lld",&p[i]); // 记得开 LL 
	for(int x,i=1;i<=n;i++)
	{
		scanf("%d",&x);
		g[x].push_back(i);
		ng[i].push_back(x); in[x]++; // 拓扑排序需要反图 
	}
	Circle();
	if(cir[S]) // 不在环上 
	{
		Solve_Tree(S);
		return !printf("%lld\n",max(f[S][0],f[S][1])); // 将 return 0 和 printf 压行了 
	}
	Find_Circle(S);
	for(int i=1;i<=m;i++) Solve_Tree(lp[i]); // DP 所有子树 
	if(m==2) return !printf("%lld",max({f[S][0]+f[lp[2]][1],f[S][0]+f[lp[2]][0],f[S][1]+f[lp[2]][0]}));
	// 对于两个点的环需要特判以下，不然过不了 
	LL ans=-Inf;
	for(int k=1;k<=n+1;k++)
	{
		fill(&d[0][0],&d[m+1][3],-Inf); // 记得初始化 
		d[1][0]=f[S][k-1];
		for(int i=2;i<=m;i++)
		{
			d[i][0]=d[i-1][0]+f[lp[i]][k];
			d[i][1]=max(d[i-1][0],d[i-1][1])+f[lp[i]][k-1];
			if(k>=2) d[i][2]=max({d[i-1][0],d[i-1][1],d[i-1][2]})+f[lp[i]][k-2]; // 分别转移 
			for(int j=0;j<=2;j++) d[i][j]=max(d[i][j],-Inf); // 如果转移了更劣不如不转	
		}
		ans=max(ans,max(d[m][0],d[m][1]));
		ans=max(ans,d[m][2]); // 取最值 
	}
	printf("%lld",ans);
	return 0;
}

```
