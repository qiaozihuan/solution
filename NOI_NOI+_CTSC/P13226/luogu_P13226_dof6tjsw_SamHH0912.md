::::info[题意]
- 有两个字符串集合 $E,F$。初始给出 $N$ 个已知的字符串集合 $W_1,W_2,...,W_N$。
- $W_1\subseteq E$，$W_2\subseteq F$，对于 $i=3,4,...,N$，$W_i\subseteq E$ 和 $W_i\subseteq F$ 中**至少一个**成立。
- 需要求出 $|E\cap F|$ 的最小值。
- $N\le 200$，每个字符串由小写英文字母组成且长度 $\le 10$，$|W_1|,|W_2|\le 1000$，$|W_3|,|W_4|,...,|W_N|\le 10$。
::::

::::info

- 对于一个字符串序列 $[A_1,A_2,...,A_m]$，如果确定 $A_1\in E$，$A_m\in F$，且对于 $\forall i\in[1,m-1]$ 有 $\exist j\in [1,N],\ \{A_i,A_{i+1}\}\subseteq W_j$，则**必然存在**至少一个 $k\in [1,m]$，满足 $A_k\in E$ 且 $A_k\in F$。
::::

::::success[思路]

上述提示启示我们：

- 把 $E$ 视为源点，$F$ 视为汇点，$A_1,A_2,...,A_m$ 间存在一条 $E\rarr F$ 的路径，则中间必然存在至少一个**断点**，把路径分成两部分，其前面的点只属于 $E$，后面的点只属于 $F$。这个断点就是同时属于 $E$ 和 $F$ 的字符串。

我们求的就是最小的断点个数。如果把点拆成入点和出点并连一条容量为 $1$ 的边，其他边容量为 $+\infty$，那么我们就是要求 $E\rarr F$ 的**最小割**。

具体地：

- 对于每个字符串对应的节点编号 $x$，拆成入点 $\text{in}_x$ 和出点 $\text{out}_x$。
- 把 $W_1$ 中的点（的入点）都连到源点，$W_2$ 中的点（的出点）都连到汇点；
- 对于 $W_3,W_4,...,W_N$ 分别开 $u_3,u_4,...,u_N$ 作为点，对于 $x\in W_i$ 连 $\text{out}_x\rarr u_i$ 和 $u_i\rarr\text{in}_x$。这样，路径通过 $u_i$ 连接起来。
- 上面的边容量全为 $+\infty$（不可割），对于所有 $\text{in}_x\rarr\text{out}_x$ 的边容量为 $1$。
- 该图最小割即为答案。

最小割对应的边全断开后，图被分成 $E,F$ 两部分，未被断的 $\text{in}\rarr\text{out}$ 边总是归属于 $E,F$ 中的**至多**一个集合。

建完图直接跑最大流，根据最大流 $=$ 最小割直接输出最大流。
::::

::::success[AC Code]

本题有着极其恶心的读入，实现比较繁琐，故给出代码。这里采用 Trie 维护字符串编号，然后因为初始化挂了调了一会……

由于读入整行，所以采用了不关流，`getchar` 与 `scanf` 相结合的读入，`printf` 输出。

注意初始化。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long

#define N 100007
#define inf 2000007

int n,n0,Id[N];
struct Trie{
	int ctr,son[N][26],id[N];
	inline void init(){
		while(ctr){//注意这里三句话的顺序
			id[ctr]=0;ctr--;
			for(int i=0;i<26;i++) son[ctr][i]=0;
		}
	}
	inline int Ins(string s){
		int now=0,l=s.size();
		for(int i=0;i<l;i++){
			int &u=son[now][s[i]-'a'];
			if(!u) u=++ctr;
			now=u;
		}
		if(!id[now]) {id[now]=Id[++n0]=n+1;n+=2;}//一个新点，由于有入点和出点所以要+2
		return id[now];
	}
}Tr;

struct E{int v,nxt,w,f;};
struct G{
	int n,s=1,t=2,cnt=1,head[N],cur[N];
	E edge[N<<2];
	inline void init(){//注意初始化
		cnt=1;
		for(int i=1;i<N;i++) head[i]=0;
	}
	inline void AddE(int u,int v,int w){
		edge[++cnt]={v,head[u],w,0};
		head[u]=cnt;
	}
	int dis[N];
	inline bool BFS(){
		for(int i=1;i<=n;i++){
			cur[i]=head[i];//当前弧优化初始化
			if(i!=1) dis[i]=N;
		}
		queue<int>q;
		q.push(1);
		while(!q.empty()){
			int u=q.front();q.pop();
			for(int i=head[u];i;i=edge[i].nxt){
				int v=edge[i].v;
				if(edge[i].w>edge[i].f && dis[v]==N) dis[v]=dis[u]+1,q.push(v);
			}
		}
		return dis[2]<N;
	}
	inline int dfs(int u,int flow){
		if(u==t||!flow) return flow;
		int res=0;
		for(int i=cur[u];i && flow!=res;i=edge[i].nxt){
			cur[u]=i;//当前弧优化
			int v=edge[i].v,w=edge[i].w,f=edge[i].f;
			if(dis[v]==dis[u]+1 && w>f){
				int now=dfs(v,min(flow-res,w-f));
				res+=now,edge[i].f+=now,edge[i^1].f-=now;
			}
		}
		if(!res) dis[u]=N;
		return res;
	}
	inline int Dinic(){
		int res=0;
		while(BFS()) res+=dfs(1,2147483647);
		return res;
	}
}G;

int len;
char s[N];
int m,id[N];

inline void getLine(){//输入一行
	len=m=0;char c=getchar();
	while(c=='\n'||c=='\r\n') c=getchar();//清空上一行
	while(c!='\n'&&c!='\r\n') s[len++]=c,c=getchar();//输入这一行
	for(int l=0,r;l<len;l=r+1){
		r=l;string ss="";
		while(r<len && s[r]!=' ') ss=ss+s[r],r++;//找空格
		id[++m]=Tr.Ins(ss);//切断
	}
}

inline void solve(){
	Tr.init();//初始化
	int q;//已知集合数
	scanf("%d",&q);
	n=2,n0=0;//实际节点数/字符串数
	getLine();//第一行
	for(int i=1;i<=m;i++) G.AddE(1,id[i],inf),G.AddE(id[i],1,0);//连到源点
	getLine();//第二行
	for(int i=1;i<=m;i++) G.AddE(id[i]+1,2,inf),G.AddE(2,id[i]+1,0);//连到汇点
	for(int i=3;i<=q;i++){
		int u=++n;//新建点
		getLine();
		for(int j=1;j<=m;j++)
			G.AddE(id[j]+1,u,inf),G.AddE(u,id[j]+1,0),//出点连到新建点
			G.AddE(u,id[j],inf),G.AddE(id[j],u,0);//新建点连到入点
	}
	G.n=n;//图中点个数
	for(int i=1;i<=n0;i++) G.AddE(Id[i],Id[i]+1,1),G.AddE(Id[i]+1,Id[i],0);//入点和出点间连边
	printf("%d\n",G.Dinic());//最大流=最小割
	G.init();//初始化
}

int main(){
	int T;
	scanf("%d",&T);
	for(int i=1;i<=T;i++){
		printf("Case #%d: ",i);
		solve();
	}

	//cerr<<clock()*1.0/CLOCKS_PER_SEC<<'\n';
	return 0;
}
```
::::

可以看看 [P11531 [THUPC 2025 初赛] 检查站](https://www.luogu.com.cn/problem/P11531)，建模和这个有点像。
