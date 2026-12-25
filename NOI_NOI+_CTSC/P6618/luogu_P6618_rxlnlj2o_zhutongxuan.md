# P6618 岛屿 Island

## ~~前排提醒~~

~~蒟蒻的第一篇题解，不喜勿喷~~

这题是仙人掌 + 圆方树 + 树形 DP。

~~第一次看到“圆方树”这个名字时，我还以为要开始研究几何。~~
实际上，它就是把原图里的“桥”和“环”单独拎出来处理。把图拆开之后，DP 就没那么吓人了。

另外，题目数据很大：

$$
n\le 3\times 10^5,\quad m\le 10^6
$$

递归 Tarjan 有爆栈风险，~~你肯定不想看到满屏紫色~~，所以代码采用非递归 Tarjan。

---

## 题意分析

每座岛可以重复经过，但每架桥只能经过一次。

可以从任意岛屿空降开始探险，最终必须到达岛屿 $1$。经过一架桥时可以收集其上的宝藏，求能收集到的最大价值和。

题目中最关键的限制是：

> 以同一个岛屿为起点的不同有趣探险回路一定不会经过相同的一架桥。

这说明原图是一张仙人掌。

简单说，仙人掌满足：

1. 每条边至多属于一个简单环；
1. 两个环可以共用点；
1. 但不能共用边。

桥权均为正，所以只要某条桥能够合法经过，就肯定应该拿走它的宝藏。问题变成：

> 哪些部分可以“进去逛再回来”，哪些部分只能作为最终通往 $1$ 的路线经过一次？

---

## 圆方树

仙人掌的每个点双连通分量只有两种可能：

要么是一条桥；
要么是一个简单环。

于是，我们对每个点双连通分量新建一个方点，原图中的岛屿仍然保留为圆点。

若圆点 $u$ 属于某个点双连通分量，那么连接圆点 $u$ 与该点双对应的方点。

例如，原图中的一条桥：

$$
u\leftrightarrow v
$$

会变成：

$$
u\leftrightarrow \Box\leftrightarrow v
$$

一个环则会变成一个方点，连接环上的所有圆点。

建完后得到一棵圆方树。

以圆点 $1$ 为根。由于最后必须到达 $1$，整条探险路线在圆方树上会形成一条通向根的主链。

对于主链以外的分支：

- 桥走过去就无法不重复地走回来，因此不能作为支路收集；
- 环可以完整绕一圈回到原来的点，因此可以全部收集。

~~桥：我只能去，不能回。~~
~~环：绕一圈又是一条好汉。~~

---

## DP 定义

对圆方树上的每个点 $x$，定义：

- $f_x$：从 $x$ 出发，最终回到 $x$，在 $x$ 子树中能够收集到的最大宝藏；
- $g_x$：从 $x$ 子树中的任意位置出发，最终到达 $x$，能够收集到的最大宝藏。

可以简单理解为：

- $f_x$：逛完这一部分，还能回到原地；
- $g_x$：逛完这一部分，不回头了，直接向父亲走。

最终答案就是：

$$
g_1
$$

因为起点可以任意选择，只要求最后到达 $1$。

---

## 圆点转移

设圆点 $x$ 的儿子方点为 $y$。

先计算 $f_x$。

若要从 $x$ 出发又回到 $x$，每个儿子方点都必须采用“能回来”的方案：

$$
f_x=\sum f_y
$$

再计算 $g_x$。

此时可以选择至多一个儿子方点作为主链的一部分。

原本这个儿子贡献的是 $f_y$，现在改成 $g_y$，收益增加：

$$
g_y-f_y
$$

所以：

$$
g_x=f_x+\max\left(0,\max(g_y-f_y)\right)
$$

其中的 $0$ 表示直接从圆点 $x$ 出发，不从任何儿子子树中开始探险。

---

## 桥方点转移

若方点 $x$ 对应一条权值为 $w$ 的桥，其儿子圆点为 $y$。

桥不能来回走，否则同一架桥会经过两次，因此：

$$
f_x=0
$$

如果这条桥位于通向根的主链上，则可以从 $y$ 走过桥到达父亲：

$$
g_x=w+g_y
$$

桥方点的转移到这里就结束了，非常朴素。

---

## 环方点转移

设环方点 $x$ 的父亲圆点为 $rt$。

### 计算 $f_x$

从 $rt$ 出发，可以完整绕环一圈后回到 $rt$。

因此，环上的所有边都可以经过，并且环上其余圆点的子树都可以“进去再回来”，贡献对应的 $f$ 值。

于是：

$$
f_x=
\sum_{\text{环上的边 }e}w_e+
\sum_{\substack{\text{环上的圆点 }v\\v\ne rt}}f_v
$$

！！！注意，不能加入 $f_{rt}$，因为它属于环外部分，应该由圆点 $rt$ 自己处理。

### 计算 $g_x$

从环内某个圆点出发，最终走到父亲圆点 $rt$ 时，不能绕完整个环。

因为绕完整环会再次经过 $rt$，而除了起点外，每座岛只能经过一次。

因此只能选择环上的一段弧走到 $rt$。

设当前从环上圆点 $y$ 出发，沿某个方向走到 $rt$，则：

1. 起点圆点贡献 $g_y$；
1. 中间圆点可以进入子树后再返回，贡献 $f$；
1. 路径经过的边权全部加入。

环上有顺时针和逆时针两个方向，分别枚举即可。

代码中会先找到父亲圆点 $rt$ 在环上的位置，再正向扫一遍、反向扫一遍。

对于当前走到的圆点 $y$，设已走过的路径价值为 `now`，则可更新：

$$
g_x=\max(g_x,\text{now}+g_y)
$$

随后把 $f_y$ 加入 `now`，继续往前走。

这里顺序不能反：必须先用 $g_y$ 更新，表示从 $y$ 开始往父亲走，再加 $f_y$，表示之后经过 $y$ 时，可以顺手处理其余能返回的部分。

## 复杂度

Tarjan 求点双连通分量、建立圆方树、树形 DP 均为线性复杂度。

每条边、每个点、每个环上的位置只会被处理常数次。

时间复杂度为 $$O(n+m)$$

空间复杂度为 $$O(n+m)$$

## 参考代码

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;

const int maxn=300005,maxm=1000005;

int n,m,h[maxn],to[maxm*2+5],nxt[maxm*2+5],ec=1,u[maxm],v[maxm];
ll w[maxm];

// 非递归 Tarjan 所需数组。
int dfn[maxn],low[maxn],fa[maxn],pe[maxn],cur[maxn],tim,stk[maxm],top;

// 圆方树。
// 原图圆点编号为 1 到 n，方点编号从 n+1 开始。
int bh[maxn+maxm],bto[maxm*2+maxn],bnxt[maxm*2+maxn],bcnt;
int ty[maxn+maxm],st[maxn+maxm],len[maxn+maxm],bc;
ll bw[maxn+maxm];

// 还原一个环时使用。
// cv 记录环上圆点，cw 记录从该点走向下一个点的边权。
int tag[maxn],deg[maxn],p1[maxn],p2[maxn],cv[maxm],cc;
ll q1[maxn],q2[maxn],cw[maxm];

// 圆方树 DP。
int par[maxn+maxm],ord[maxn+maxm],oc;
ll f[maxn+maxm],g[maxn+maxm];

void add(int x,int y){
	to[++ec]=y;
	nxt[ec]=h[x];
	h[x]=ec;
}

void addb(int x,int y){
	bto[++bcnt]=y;
	bnxt[bcnt]=bh[x];
	bh[x]=bcnt;
}

// 从边栈中弹出一个点双连通分量，建立对应方点。
void Build(int stop){
	vector<int> e,ver;
	int x,id=n+bc;

	do{
		x=stk[top--];
		e.push_back(x);
	}while(x!=stop);

	// 收集该点双中的所有圆点。
	for(int x:e){
		int a=u[x],b=v[x];

		if(tag[a]!=id){
			tag[a]=id;
			deg[a]=0;
			ver.push_back(a);
		}

		if(tag[b]!=id){
			tag[b]=id;
			deg[b]=0;
			ver.push_back(b);
		}
	}

	// 方点与点双中的全部圆点相连。
	for(int x:ver){
		addb(id,x);
		addb(x,id);
	}

	// 只有一条边，则这个点双就是一座桥。
	if(e.size()==1){
		ty[id]=1;
		bw[id]=w[e[0]];
		return;
	}

	// 否则该点双是一个简单环。
	ty[id]=2;
	st[id]=cc+1;

	// 每个环上点的度数为 2，记录其两个相邻点。
	for(int x:e){
		int a=u[x],b=v[x];

		if(!deg[a]) p1[a]=b,q1[a]=w[x];
		else p2[a]=b,q2[a]=w[x];
		deg[a]++;

		if(!deg[b]) p1[b]=a,q1[b]=w[x];
		else p2[b]=a,q2[b]=w[x];
		deg[b]++;
	}

	// 顺着环走一圈，依次记录点和边。
	int s=ver[0],y=s,pre=0;

	do{
		cv[++cc]=y;

		int z;
		ll val;

		if(p1[y]!=pre) z=p1[y],val=q1[y];
		else z=p2[y],val=q2[y];

		cw[cc]=val;
		pre=y;
		y=z;
	}while(y!=s);

	len[id]=cc-st[id]+1;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);

	cin>>n>>m;

	for(int i=1;i<=m;i++){
		cin>>u[i]>>v[i]>>w[i];
		add(u[i],v[i]);
		add(v[i],u[i]);
	}

	// 非递归 Tarjan，求原图所有点双连通分量。
	vector<int> s;
	s.push_back(1);

	dfn[1]=low[1]=++tim;
	cur[1]=h[1];

	while(!s.empty()){
		int x=s.back();

		if(cur[x]){
			int i=cur[x],y=to[i],id=i>>1;
			cur[x]=nxt[cur[x]];

			if(i==(pe[x]^1)) continue;

			if(!dfn[y]){
				fa[y]=x;
				pe[y]=i;
				stk[++top]=id;

				dfn[y]=low[y]=++tim;
				cur[y]=h[y];
				s.push_back(y);
			}
			else if(dfn[y]<dfn[x]){
				stk[++top]=id;
				low[x]=min(low[x],dfn[y]);
			}
		}
		else{
			s.pop_back();

			if(!fa[x]) continue;

			low[fa[x]]=min(low[fa[x]],low[x]);

			if(low[x]>=dfn[fa[x]]){
				++bc;
				Build(pe[x]>>1);
			}
		}
	}

	// 求圆方树上的父子关系和遍历顺序。
	vector<int> q;
	q.push_back(1);

	while(!q.empty()){
		int x=q.back();
		q.pop_back();

		ord[++oc]=x;

		for(int i=bh[x];i;i=bnxt[i]){
			int y=bto[i];

			if(y==par[x]) continue;

			par[y]=x;
			q.push_back(y);
		}
	}

	// 逆序处理，保证计算当前点时子树已经完成。
	for(int z=oc;z>=1;z--){
		int x=ord[z];

		// 圆点转移。
		if(x<=n){
			ll sum=0,mx=0;

			for(int i=bh[x];i;i=bnxt[i]){
				int y=bto[i];

				if(par[y]!=x) continue;

				sum+=f[y];
				mx=max(mx,g[y]-f[y]);
			}

			f[x]=sum;
			g[x]=sum+mx;
		}

		// 桥方点转移。
		else if(ty[x]==1){
			int y=0;

			for(int i=bh[x];i;i=bnxt[i]){
				int z=bto[i];

				if(par[z]==x){
					y=z;
					break;
				}
			}

			f[x]=0;
			g[x]=bw[x]+g[y];
		}

		// 环方点转移。
		else{
			int rt=par[x],l=st[x],r=st[x]+len[x]-1,p=l;
			ll sum=0,all=0,now=0;

			// 找父亲圆点在环中的位置。
			for(int i=l;i<=r;i++){
				if(cv[i]==rt){
					p=i;
					break;
				}
			}

			// 完整绕环一圈，对应 f[x]。
			for(int i=l;i<=r;i++){
				all+=cw[i];

				if(cv[i]!=rt) sum+=f[cv[i]];
			}

			f[x]=all+sum;
			g[x]=0;

			// 沿一个方向走到父亲圆点。
			for(int k=1;k<len[x];k++){
				int a=(p-l+k-1)%len[x]+l;
				int b=(p-l+k)%len[x]+l;
				int y=cv[b];

				now+=cw[a];
				g[x]=max(g[x],now+g[y]);
				now+=f[y];
			}

			// 沿另一个方向走到父亲圆点。
			now=0;

			for(int k=1;k<len[x];k++){
				int b=(p-l-k+len[x])%len[x]+l;
				int y=cv[b];

				now+=cw[b];
				g[x]=max(g[x],now+g[y]);
				now+=f[y];
			}
		}
	}

	cout<<g[1];

	return 0;
}
