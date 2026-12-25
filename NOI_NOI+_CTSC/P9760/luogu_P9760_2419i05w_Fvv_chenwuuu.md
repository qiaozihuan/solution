拿到这道题之后当然是先手跑一遍样例啦。

然后我们发现可以在有限步内结束游戏代表存在一种移动方案可以让 Luka 由此时所在房间走向目标房间的所有道路都必须通过 Marin 所在房间 ~~（我嘞个长难句）~~。 总之就是当 Marin 由 $u$ 走向 $v$ 时，Luka 的路径必须经过 $v$。

那么我们就可以去找这样的点对 $[u,v]$ 满足这个条件，如果没有这样的点对也就意味着无解。我们要求的“从 $i$ 出发的最少回合数”也就转化为了：从 $i$ 到这些点对中最近的 $u$ 的距离再加一。

那么如何找到这样的点对呢？

你想啊，Luka 的路径必须经过 $v$，不就说明把 $v$ 删掉之后 Luka 的起点和终点互不联通了嘛，那这个 $v$ 可不就是一个割了嘛。那我们找出割点，遍历和它相连的点判断一下不就好了吗。

但是，在一个有环的无向图上直接判断是不是必然经过 $v$ 是不容易的，那这个东西又该怎么解决呢？在什么图上比较好判断呢？

诶，聪明的你一定可以想得到，一个无环图。在无环图上判断 $\operatorname{dist}(a_u, a_v)$ 和 $\operatorname{dist}(a_u, v)+\operatorname{dist}(v, a_v)$ 是不是相等就好了。

但是一个无向有环图该怎么转化成一个无向无环图呢？可不是断边拆环这么好想的，这样拆环的话一定会出错的。比如说原本 $x$ 和 $y$ 之间有一条边且 $x,y$ 和这条边都在同一个环上，你把这条边拆了，确实破坏了环结构，但也同时破坏了 $x$ 和 $y$ 之间距离为 $1$ 的那条路径。人家能走那条路你不让人家走人家能同意吗。

那这个无环图该怎么建呢？相信聪明的你一定又想到了，不去破坏原有的路径，那我可以建一棵圆方树啊！在圆方树上做这些判断是不会出现原有的路径消失了的情况的。

现在，你找到了这些点对，是时候计算每个点的答案了，每个点要找最近的 $u$。Emm…如果你想每个点遍历一遍所有点对的话我不拦着，会不会 TLE 我说了可不算。如果一个点紧挨着一个 $u$ 那它的答案不就是 $2$ 吗，紧挨着的点没有 $u$，而紧挨着的点有一个答案是 $2$ 的，那它的答案应该是多少？可不就是 $3$ 嘛。那这事不就结了，bfs 一遍嘛。

好的，看到这里你应该已经了解这整个思路了，不过嘛，其实我还藏了点东西。

猜猜是什么。

当然是特判啊！我问你，$a_i=i$ 怎么办？$i$ 的答案显然应该是 $0$ 啊。还有还有，$a_i$ 与 $i$ 的之间有一条边怎么办？Luka 是在 Marin 走完之后才走的呀，如果你只判割点的话，像这样的点如果不是割点你难道就要抛弃它吗，要置之不理吗，不对它负责了吗。不可以啊，你会遭 WA 谴的！

好了好了不加戏了，接下来是代码部分。注释什么的懒得敲了，不过个人觉得我的码风还是很正常的，应该看得懂。

:::info[ACcode]
```
#include<bits/stdc++.h>
#define ll long long
const int N = 2e5 + 5;
const int inf = 1e9;
using namespace std;
inline int read() {
	char c = getchar();
	int x = 0, w = 1;
	while (c<'0' or c>'9') {
		if (c == '-')w = -1;
		c = getchar();
	}
	while (c >= '0' and c <= '9') {
		x = x * 10 + (c - '0');
		c = getchar();
	}
	return x * w;
}
inline void write(int x) {
	if (x < 0)putchar('-'), x = -x;
	char c[101];
	int cnt = 0;
	do {
		c[++cnt] = x % 10 + '0';
		x /= 10;
	} while (x);
	for (int i = cnt; i >= 1; i--)putchar(c[i]);
	putchar(' ');
}

int n, m;
int arr[N];
int ans[N];

vector<int>to[N];

int dfn[N],low[N],dfcnt;
int stk[N],top;

vector<int>gd;

int ocnt;
vector<int>te[N<<1];

void tarjan(int u){
	int son=0,cnt=0;
	dfn[u]=low[u]=++dfcnt;
	stk[++top]=u;
	for(int v:to[u]){
		if(!dfn[v]){
			son++;
			tarjan(v);
			low[u]=min(low[u],low[v]);
			if(low[v]>=dfn[u]){
				cnt++;
				ocnt++;
				te[u].emplace_back(ocnt);
				te[ocnt].emplace_back(u);
				do{
					te[stk[top]].emplace_back(ocnt);
					te[ocnt].emplace_back(stk[top]);
				}while(stk[top--]!=v);
			}
		} else low[u]=min(low[u],dfn[v]);
	}
	if((u==1 and son>=2) or (u!=1 and cnt>=1))gd.push_back(u);
}

int dep[N<<1],st[N<<1][21];
void dfs(int u,int f){
	dep[u]=dep[f]+1;
	st[u][0]=f;
	for(int i=1;i<=20;i++)st[u][i]=st[st[u][i-1]][i-1];
	for(int v:te[u]){
		if(v!=f)dfs(v,u);
	}
}
int Lca(int x,int y){
	if(dep[x]<dep[y])swap(x,y);
	for(int i=20;i>=0;i--){
		if(dep[st[x][i]]>=dep[y])x=st[x][i];
	}
	if(x==y)return x;
	for(int i=20;i>=0;i--){
		if(st[x][i]!=st[y][i]){
			x=st[x][i];y=st[y][i];
		}
	}
	return st[x][0];
}
int dist(int x,int y){
	return dep[x]+dep[y]-(dep[Lca(x,y)]<<1);
}

queue<int>q;

signed main() {
	n=read();m=read();
	for(int i=1;i<=n;i++){
		ans[i]=-1;
		arr[i]=read();
		if(arr[i]==i)ans[i]=0,q.push(i);
	}
	for(int i=1,u,v;i<=m;i++){
		u=read();v=read();
		to[u].emplace_back(v);
		to[v].emplace_back(u);
		if(arr[u]==v)ans[u]=1,q.push(u);
		if(arr[v]==u)ans[v]=1,q.push(v);
	}
	ocnt=n;
	tarjan(1);
	dfs(1,0);
	for(int v:gd){
		if(ans[v]!=0)
		for(int u:to[v]){
			if(ans[u]!=0)
			if(dist(arr[u],arr[v])==dist(arr[u],v)+dist(v,arr[v]))
			ans[u]=1,q.push(u);
		}
	}
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int v:to[u]){
			if(ans[v]>ans[u]+1 or ans[v]==-1){
				ans[v]=ans[u]+1;
				q.push(v);
			}
		}
	}
	for(int i=1;i<=n;i++)write(ans[i]);
	return 0;
}
```
:::

别抄！一定还有别的办法，这样做你将无法返航，你会永远被放逐到棕名后！
