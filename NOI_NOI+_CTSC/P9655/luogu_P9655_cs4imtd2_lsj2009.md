## Problem

给定一棵以 $1$ 为根的 $n$ 个节点的树 $T=(V,E)$，每个节点上的点权 $c_i$ 为一个**左括号或一个右括号**，节点编号为 $1\sim n$。

我们定义点集 $V'\subseteq V$ 合法，当且仅当 $|V'|>1$ 且 $\forall u,v \in V'$，从 $u$ 到 $v$ 的简单路径只经过 $V'$ 中的点。

同时我们定义 $E'\subseteq E$ 为能使得 $\forall u,v \in V'$，从 $u$ 到 $v$ 的简单路径，只经过 $E'$ 中的边的大小最小的边集。

定义一个合法点集 $V'$ 的根为 $V'$ 中深度最小的结点。

定义 $u$ 为合法点集 $V'$ 的叶子节点，当且仅当 $u$ 不是 $V'$ 的根，且满足 $v \in V', (u,v) \in E'$ 的 $v$ 的数量为 $1$。

求一个合法点集 $S$，**满足其根节点到其任意一个叶子的路径上，每个点的点权顺次相接为一个合法的括号序列**，并**最大化** $|S|$。


你需要输出符合要求的最大 $|S|$。

$n\le 5\times 10^5$。

## Solution

感谢 @[ducati](/user/87064) 巨佬的帮助。

套路地，我们记 ``(`` 为 $1$ 且 ``)`` 为 $-1$，并设 $s_u$ 表示为根节点到 $u$ 节点上点权之和。

那么容易发现的是点 $u$ 到点 $v$（这里默认 $u$ 是 $v$ 的祖先节点）路径上括号匹配合法当且仅当 $s_v-s_{fa_u}=0$ 且 $\nexists x\in(u,v)$ 使得 $s_x-s_{fa_u}<0$ 同时要有 $c_u,c_v$ 分别为左、右括号。我们称上述条件为“优秀关系”。

- 证明：对于前者，保证的是路径上左括号数量必然等于右括号数量；对于后者，保证的是路径上不存在 ``())`` 这种右括号过多的情况。则对于每个右括号都存在一个唯一的左括号与其对应。

那么我们不妨把所有满足“优秀关系”的 $u,v$ 丢到同一个集合里。

考虑如何实现。首先我们考虑记录离 $v$ 最近的满足 $s_{fa_u}=s_v$ 且 $s_u$ 为左括号的节点 $u$，然后将两者连一条边。

为什么这样做？

首先，“连接”这一操作是具有传递性的，即我们已知 $u,v$ 在同一个集合，$v,w$ 在同一个集合，那我们就可以得到 $u,v,w$ 在同一个集合。

其次，考虑“优秀关系”的第二个条件，由于单调性的原因，如果 $(u,v)$ 不满足条件，那么一个离 $v$ 更远的点 $w$ 就更不可能满足条件了。

- 证明：设节点 $x\in (u,v)$ 使得 $s_x-s_{fa_u}<0$，因为 $x\in (u,v)$ 且 $(u,v)\subseteq (v,w)$ 同时 $s_{fa_u}=s_{fa_w}$ 所以 $s_x-s_{fa_w}<0$ 且 $x\in (v,w)$。

至于如何判断点对 $(u,v)$ 是否满足第二个条件，树上倍增一下即可。

这样，所有满足“优秀条件”的 $u,v$ 都在同一集合内。

考虑最开始的问题，我们对每个集合求在树上能覆盖其的最小连通块，对所有连通块大小的最大值即为所求。

至于树上能覆盖其的最小连通块，我们先放上代码：

```cpp
bool cmp(const int &u,const int &v) {
	return dfn[u]<dfn[v];
}
int solve(vector<int> vec) {
	int last=0; tot=0;
	sort(vec.begin(),vec.end(),cmp);
	for(auto x:vec) {
		t[++tot]=x;
		if(last)
			t[++tot]=lca(last,x);
		last=x;
	}
	sort(t+1,t+tot+1,cmp);
	tot=unique(t+1,t+tot+1)-t-1;
	int ans=0;
	rep(i,2,tot) {
		int u=lca(t[i-1],t[i]);
		ans+=d[t[i]]-d[u];
	}
	return ans+1;
}
```

可以从三个角度进行理解：

- 相当于我们每次合并两个最接近的节点（两节点之间没有其他节点）变成一个节点，然后计算。
- 相当于在计数时进行容斥，可以参考 P2336。
- 相当于我们对于每个集合建虚树，然后求虚树的大小。

但是，结束了吗？我们考虑下面的一组数据：

```
4
()()
1 2
2 3
3 4
```

符合条件的点集应为 $\{1,2,3,4\}$ 恰为一条链，括号序列为 ``()()``。但是我们求出的点集却为：$\{1,2\}\{3,4\}$。

为什么？因为我们计算时对于合法括号序列中 $\text{AB}$ 这种情况并没有考虑。

至于如何处理，在做一遍树上 $\text{dp}$ 即可，具体的，自上而下枚举每一个节点，设 $ans_v$ 为 $v$ 节点为根时当前的答案，那么对于其父节点 $u$ 如果 $s_u$ 为右括号、$s_v$ 为左括号且 $u,v$ 分别为一个合法点集的叶子和根节点，则令 $ans_{r_u}\gets ans_{r_u}+ans_v$，其中 $r_u$ 为 $u$ 所在合法点集的根。

至此，问题得到完美解决，复杂度 $\Theta(n\log n)$。

## Code

```cpp
#include<bits/stdc++.h>
//#define int long long
#define PII pair<int,int>
#define INF 0x3f3f3f3f
#define INFLL 0x3f3f3f3f3f3f3f3f
#define rep(k,l,r) for(int k=l;k<=r;++k)
#define per(k,r,l) for(int k=r;k>=l;--k)
#define cl(f,x) memset(f,x,sizeof(f))
using namespace std;
const int N=5e5+5;
int head[N],len;
struct node {
	int to,nxt;
}; node edge[N<<1];
void add_edge(int u,int v) {
	edge[++len]={v,head[u]}; head[u]=len;
}
int c[N],d[N],last[N*2],fa[N],f[N][20],g[N][20],n;
int dfn[N],p;
bool used[N];
char s[N];
bool check(int u) {
	if(!last[c[u]+n])
		return false;
	int res=INF,v=last[c[u]+n]; u=f[u][0];
	per(i,19,0) {
		if(d[f[u][i]]>=d[v])
			res=min(res,g[u][i]),u=f[u][i];
	}
	return res>=c[v];
}
void dfs(int u,int from) {
	c[u]=c[from]+(s[u]=='('? 1:-1);
	f[u][0]=from; g[u][0]=c[u];
	d[u]=d[from]+1;
	dfn[u]=++p;
	rep(i,1,19) {
		f[u][i]=f[f[u][i-1]][i-1];
		g[u][i]=min(g[u][i-1],g[f[u][i-1]][i-1]);		
	}
	if(check(u))
		fa[u]=last[c[u]+n],used[fa[u]]=used[u]=true;
	int tmp;
	if(s[u]=='(') {
		tmp=last[c[from]+n];
		last[c[from]+n]=u;
	}
	for(int i=head[u];i;i=edge[i].nxt) {
		int v=edge[i].to;
		if(v!=from)
			dfs(v,u);
	}
	if(s[u]=='(')
		last[c[from]+n]=tmp;
}
int ans[N];
void dfs1(int u,int from) {
	for(int i=head[u];i;i=edge[i].nxt) {
		int v=edge[i].to;
		if(v!=from) {
			dfs1(v,u);
			if(used[u]&&used[v]&&s[u]==')'&&s[v]=='(')
				ans[fa[u]]+=ans[v];
		}
	}
}
vector<int> vec[N];
int lca(int u,int v) {
	if(d[u]>d[v])
		swap(u,v);
	per(i,19,0) {
		if(d[f[v][i]]>=d[u])
			v=f[v][i];
	}
	if(u==v)
		return u;
	per(i,19,0) {
		if(f[u][i]!=f[v][i])
			u=f[u][i],v=f[v][i];
	}
	return f[u][0];
}
bool cmp(const int &u,const int &v) {
	return dfn[u]<dfn[v];
}
int t[N],tot;
int solve(vector<int> vec) {
	int last=0; tot=0;
	sort(vec.begin(),vec.end(),cmp);
	for(auto x:vec) {
		t[++tot]=x;
		if(last)
			t[++tot]=lca(last,x);
		last=x;
	}
	sort(t+1,t+tot+1,cmp);
	tot=unique(t+1,t+tot+1)-t-1;
	int ans=0;
	rep(i,2,tot) {
		int u=lca(t[i-1],t[i]);
		ans+=d[t[i]]-d[u];
	}
	return ans+1;
}
signed main() {
	scanf("%d",&n);
	scanf("%s",s+1);
	rep(i,2,n) {
		int u,v;
		scanf("%d%d",&u,&v);
		add_edge(u,v);
		add_edge(v,u);
	}
	rep(i,1,n)
		fa[i]=i;
	dfs(1,0);
	rep(i,1,n)
		vec[fa[i]].push_back(i);
	rep(i,1,n) {
		if(vec[i].size()!=1)
			ans[i]=solve(vec[i]);
	}
	dfs1(1,0);
	int res=0;
	rep(i,1,n)
		res=max(res,ans[i]);
	printf("%d\n",res);
	return 0;
}
```
