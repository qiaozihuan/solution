## 1. Description

给定一张 $n$ 个点 $m$ 条边的无向图，保证每一条边都属于且只属于一个环，两个人在图上玩游戏，游戏开始时在图上的某一个节点放一个棋子，然后两人轮流选择一条与当前棋子所在节点连接的边，走到这条边的另一个节点，已经走过的边不能再走。询问从每个节点开始游戏，先手是否必胜。

## 2. Solution

首先显然可以看出这张图是一张不存在割边的仙人掌图，所以考虑建出圆方树后在圆方树上 DP。

首先考虑在圆方树上 DP 的过程，分开圆点和方点讨论。

对于圆点，我们选择方点**并不是走出一步**，而是选择要进入哪一个环，因此遍历儿子时可以不按照顺序随意遍历。

对于方点，我们相当于从方点的父亲开始遍历整个环，因此需要严格按照点在环上的顺序遍历儿子。

不过幸运的是，我们并不需要自己手动去保证方点的儿子按照点在环上的顺序排序，在建立圆方树的时候就自然而然满足了这个条件了。

对于这种博弈题，在树形 DP 时，我们一般设计的状态就是 $f_u$，表示从 $u$ 出发，向 $u$ 的子树中走，先手是否必胜。

这样对于一颗仙人掌来说显然是不够的，因为对于一般的树，我们走入子树后无法再次走出这棵子树，而对于仙人掌来说，我们在圆方树上走，显然还是可以回到子树的根，走到其他的环中继续游戏的，所以我们需要增加一下状态：$f_u=0/1/2$ 分别表示先手必败，先手必胜且结束的位置不在根，先手必胜但结束的位置还在根，这样我们才可以进行走到其他环中继续游戏这种转移。

那么我们同样分开圆点和方点考虑转移，对于每一个点，我们记录 $cnt_{u,val}$ 表示在 $u$ 的所有儿子 $v$ 中，$f_v=val$ 的点有多少个。

首先考虑圆点，这比较简单，分成三种情况：

1. $cnt_{u,1}\ne 0$，那么先手肯定选择进入这种环，由于先手必胜且结束的位置不在根，所以对于这个圆点，也是先手必胜且结束的位置不在根，将 $f_u$ 设为 $1$.
2. 此时 $u$ 的所有儿子中只有 $0$ 或 $2$ 两种状态，我们只考虑 $2$ 的数量，当 $cnt_{u,2}\equiv 1\pmod1$ 时，先手可以选择调换先后手，那么当不考虑 $2$ 时，如果先手必败，那么就调换先后手，否则不调换，先手必胜，但是结束的位置还在根，所以将 $f_u$ 设为 $2$。
3. 否则，先手必败，$f_u$ 设为 $0$。

其次考虑方点，分为两种情况：

1. $cnt_{u,1}=0$ 且 $cnt_{u,2}=0$，判断环长的奇偶性，奇环将 $f_u$ 设为 $2$，偶环将 $f_u$ 设为 $0$。
2. 考虑遍历环的过程，如果遇到 $f_u=0$ 的节点，那么当前玩家必然不走入这个环，遇到 $f_u=1$ 的节点，当前玩家必胜，遇到 $f_u=2$ 的节点，当前玩家可以选择调换先后手，显然必胜，因此我们正着遍历一次这个环，反着遍历一次这个环，判断第一个遇到的非零值时是先手行动还是后手行动，就可以判断先手是否必胜，如果必胜，那么 $f_u$ 设为 $1$，否则设为 $0$。

以上过程可以写出一个 $O(n^2)$ 的暴力 DP（但是并不好写），为了优化，我们考虑换根。

对于圆点向方点换根，这一过程是简单的，我们只需要去除当前方点对 $cnt_u$ 的影响，重新计算圆点的 dp 值，即得到当前方点为根时该圆点的 dp 值。

但是从方点到圆点换根就不是那么好做了，考虑到以方点为根的情况对于最后的答案没有意义，所以我们略过计算方点为根时方点的 DP 值，尝试计算与方点相连的圆点作为根的时候，这个方点的 DP 值，而前文说过：

> 相当于从方点的父亲开始遍历整个环，因此需要严格按照点在环上的顺序遍历儿子。

这个时候换根了，我们自然也要根据点在环上的顺序遍历儿子，这个乍一看不好做，但其实也比较简单，直接记录整个环，拆环成链，那么对于下标为 $i$ 的儿子，它对应的环就是 $[i,i+len-1]$，那么顺时针遇到的第一个非零值就是 $[i+1,i+len-1]$ 中第一个非零值，同理，逆时针遇到的第一个非零值就是 $[i+1,i+len-1]$ 中最后一个非零值，预处理即可。

最后得到一个时间复杂度 $O(n)$ 的做法。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=5e5+5;
int n,m;
int f[N<<1],cnt[N<<1][3],nxt[N<<1],val[N<<1],son[N<<1];
struct Graph{
	struct Edge{
		int v,nxt;
	}e[N<<1];
	int n,cnt_edge;
	int head[N<<1];
	void init(int _n=0){
		n=_n,cnt_edge=0;
		for(int i=1;i<=n;i++)head[i]=0;
	}
	void AddEdge(int u,int v){
		e[++cnt_edge]={v,head[u]};
		head[u]=cnt_edge;
	}
}Tr;
namespace BuildTree{
int top,cnt_dcc,cnt_dfn;
int dfn[N],low[N],st[N];
bool vis[N];
struct Graph{
	struct Edge{
		int v,nxt;
	}e[N<<1];
	int n,cnt_edge;
	int head[N];
	void init(int _n=0){
		n=_n,cnt_edge=0;
		for(int i=1;i<=n;i++)head[i]=0;
	}
	void AddEdge(int u,int v){
		e[++cnt_edge]={v,head[u]};
		head[u]=cnt_edge;
	}
}G;
void Tarjan(int u){
	vis[u]=1;
	st[++top]=u;
	dfn[u]=low[u]=++cnt_dfn;
	for(int i=G.head[u],v=G.e[i].v;i;i=G.e[i].nxt,v=G.e[i].v){
		if(!vis[v]){
			Tarjan(v);
			tomin(low[u],low[v]);
			if(low[v]>=dfn[u]){
				++cnt_dcc;
				do{
					Tr.AddEdge(cnt_dcc,st[top]);
				}while(st[top--]!=v);
				Tr.AddEdge(u,cnt_dcc);
			}
		}else tomin(low[u],dfn[v]);
	}
}
void solve(){
	cnt_dcc=n;
	Tarjan(1);
}
}
int cal(int u){
	if(cnt[u][1])return 1;
	if(cnt[u][2]&1)return 2;
	return 0;
}
void dfs(int u){
	cnt[u][0]=cnt[u][1]=cnt[u][2]=0;
	for(int i=Tr.head[u],v=Tr.e[i].v;i;i=Tr.e[i].nxt,v=Tr.e[i].v){
		dfs(v);
		cnt[u][f[v]]++;
	}
	if(u>n){
		int len=0;
		for(int i=Tr.head[u],v=Tr.e[i].v;i;i=Tr.e[i].nxt,v=Tr.e[i].v)
			val[len++]=f[v];
		if(cnt[u][0]==len){
			if(len&1)f[u]=0;
			else f[u]=2;
			return ;
		}
		f[u]=0;
		for(int i=0;i<len;i++){
			if(val[i]){
				if(i&1)f[u]=1;
				break;
			}
		}
		for(int i=len-1;i>=0;i--){
			if(val[i]){
				if((len-i-1)&1)f[u]=1;
				break;
			}
		}
	}else f[u]=cal(u);
}
void redfs(int u,int fa){
	if(u<=n){
		f[u]=cal(u);
		for(int i=Tr.head[u],v=Tr.e[i].v;i;i=Tr.e[i].nxt,v=Tr.e[i].v)
			redfs(v,u);
	}else{
		int len=0;
		cnt[fa][f[u]]--;
		val[len]=cal(fa);
		son[len]=fa;
		len++;
		cnt[fa][f[u]]++;
		for(int i=Tr.head[u],v=Tr.e[i].v;i;i=Tr.e[i].nxt,v=Tr.e[i].v){
			val[len]=cal(v);
			son[len]=v;
			len++;
		}
		int tot=0,tmp=len;
		for(int i=0;i<len;i++){
			if(val[i])tot++;
			val[tmp]=val[i];
			son[tmp]=son[i];
			tmp++;
		}
		nxt[(len<<1)-1]=len<<1;
		for(int i=(len<<1)-2;i>=0;i--){
			nxt[i]=nxt[i+1];
			if(val[i+1])nxt[i]=i+1;
		}
		for(int i=1,v,l,r=0;i<len;i++){
			v=son[i];
			if(val[i])tot--;
			if(tot==0){
				if(len&1)
					cnt[v][2]++;
				else
					cnt[v][0]++;
			}else{
				l=nxt[i];
				while(nxt[r]<i+len)r=nxt[r];
				if((l-i+1)&1||(i+len-r+1)&1)cnt[v][1]++;
				else cnt[v][0]++; 
			}
			if(val[i])tot++;
		}
		for(int i=Tr.head[u],v=Tr.e[i].v;i;i=Tr.e[i].nxt,v=Tr.e[i].v)
			redfs(v,u);
	}
}
signed main(){
	read(n),read(m);
	for(int i=1,u,v;i<=m;i++){
		read(u),read(v);
		BuildTree::G.AddEdge(u,v);
		BuildTree::G.AddEdge(v,u);
	}
	BuildTree::solve();
	dfs(1);	
	redfs(1,0);
	for(int i=1;i<=n;i++)
		puts(f[i]?"1":"2");
}
```
