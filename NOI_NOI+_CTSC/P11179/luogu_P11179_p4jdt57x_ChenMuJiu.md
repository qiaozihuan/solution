## 1. Description
某输气系统包含 $n$ 个节点，编号分别为 $1\ldots n$，某些节点间有单向管道连接。$1$ 号节点是中央储气设施。  
节点系统可用数列 $p_2,$ $p_3,$ $\ldots,$ $p_n$ 来表示。对于 $i\in[\;\!2,n\;\!],$ $p_i$ 号节点会有一条通向 $i$ 号节点的单向管道。已知中央储气设施可以将气体输送到系统中的所有节点。输气系统包含不同种类的管道，用英文小写字母 $\texttt{a}\sim\texttt{z}$ 来表示。$p_i$ 号节点通向 $i$ 号节点的管道的类型为 $c_i$。  
有一种特殊的机器人被用来检查管道的质量。我们把「机器人从一个节点沿着一根管道前行到另一个节点，且机器人前进方向与气体方向一致」称作「一次移动」。  
机器人会先被放在一个节点中，然后它会进行一次或多次移动，最后被人从输气系统中取出。这被称为「机器人进行了一次执勤」。  
每次执勤时都需遵循 $m$ 种「规格」中的其中一种，这些规格的编号分别为 $1\ldots m$。每种规格都用一个由英文小写字母组成的字符串 $st_k$ 来表示。如果在一次执勤中机器人遵循了 $k$ 号规范，则在这次执勤中，机器人移动的次数与 $\mathrm{len}(st_k)$ 相等，并且对于 $j\in[1,\mathrm{len}(st_k)],$ $st_{k\:\!,\;\!j}$ 等于机器人第 $j$ 次经过的管道的类型。  
若某次执勤遵循了 $t$ 号规格，则这次的花费为 $w_t$。  
请问，要想让所有的管道都至少被检查一次，至少需要花费多少钱，并给出执勤路线的方案。  
## 2. Solution
怎么题解区都是从儿子往父亲覆盖的做法？不如来试试我从父亲往儿子跑的超绝做法。  
首先定义 $f_u$ 表示只考虑以 $u$ 为根的子树以内的点，覆盖 $u$ 的子树内的所有边的最小花费。  
难道 $f_u=\sum_{v\in son_u}f_v$ 吗？显然不是，因为这样 $u\to v$ 的边没有被覆盖。  
因此我们借助一棵字典树来求出 $cost_{u,v}$ 表示一次覆盖 $u\to v$ 的路径需要的最小代价，如果不能一次覆盖就设为 $\inf$ 即可，不难做到 $O(n^2)$。  
那么现在我们需要求出 $g_u$ 表示覆盖 $u$ 的子树和 $fa_u\to u$ 这一条边的最小代价，那么 $f_u=\sum_{v\in son_u} g_v$。  
对于 $v\in son_u$ 的节点，我们此时显然只能使用包含 $u$ 和 $v$ 的路径来覆盖 $u\to v$ 的边，所以再次定义 $h_v$ 表示使用了至少一条从 $u$ 出发的路径，覆盖 $u$ 的子树和 $fa_u\to u$ 这一条边的最小代价。  
转移应当显然，我们定义 $sum_1=\sum_{v\in son_u} g_v$，$sum_2=\sum_{v\in son_u}\min(g_v,h_v)$，并且 $sum_2$ 中至少有一个子节点选择了 $h_v$，如果没有，那么就强制一个位置选择 $h_v$，使 $sum_2$ 最小。  
那么 $h_u=min(sum_1+cost_u,sum_2),g_u=min(g_u,h_u)$，注意，$g_u$ 可以继承之前的值，但是 $h_u$ 不可以继承之前的值，必须强制更新！！！  
由于对于 $v\in son_u$，这是第一次计算 $g_v$ 的值，所以 $g_v$ 无法继承之前已经计算出来的值，因此 $g_v=h_v$，保证覆盖了 $u\to v$ 的边，也就保证了算法的正确性。  
所以只需要对于每一个 $u$ 都 dfs 一次子树求出 $g_v$ 和 $h_v$ 的值即可。  
最后第一问的答案就是 $f_1$。  
输出方案只需记录转移路径即可，不难证明转移路径和 $n^2$ 同阶。  
## 3. Code
```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=1e5+5,M=1e6+5,inf=0x3F3F3F3F3F3F3F3F;
int n,m,type,cnt;
int w[N],g[505][505],h[505][505],cost[505][505],costpath[505][505];
string s[N];
vector<Edge>e[505];
struct Modidy{
	int idx,s,t; 
}ans[M];
struct Stau{
	int opt;
	int rt,u;
};
vector<Stau>sum1path,sum2path;
vector<Stau>gpath[505][505],hpath[505][505];
struct Trie{
	int num;
	int son[M][26],val[M],idx[M];
	int New(){
		int p=++num;
		for(int i=0;i<26;i++)son[p][i]=0;
		val[p]=inf;
		return p;
	}
	void insert(string &s,int w,int _idx){
		int p=1;
		for(char c:s){
			if(!son[p][c-'a'])son[p][c-'a']=New();
			p=son[p][c-'a'];
		}
		if(val[p]>w){
			val[p]=w;
			idx[p]=_idx;
		}
	}
}trie;
void cal(int u,int now,int rt){
	cost[rt][u]=trie.val[now];
	costpath[rt][u]=trie.idx[now];
	for(auto tmp:e[u]){
		int v=tmp.first;
		char w=tmp.second;
		cal(v,trie.son[now][w-'a'],rt);
	}
}
void redfs(int u,int rt,int prert){
	if(!e[u].size()){
		h[rt][u]=cost[rt][u];
		hpath[rt][u].push_back({0,rt,u});
		if(g[prert][u]<cost[rt][u]){
			g[rt][u]=g[prert][u];
			gpath[rt][u].push_back({1,prert,u});
		}else{
			g[rt][u]=cost[rt][u];
			gpath[rt][u].push_back({0,rt,u});
		}
		return ;
	}
	for(auto tmp:e[u]){
		int v=tmp.first;
		redfs(v,rt,prert);
	}
	int sum1=0,sum2=inf,p;
	for(auto tmp:e[u]){
		int v=tmp.first;
		if(sum1+h[rt][v]<sum2+min(g[rt][v],h[rt][v])){
			p=v;
			sum2=sum1+h[rt][v];
		}else sum2+=min(g[rt][v],h[rt][v]);
		sum1+=g[rt][v];
	}
	
	bool flag=0;
	sum2path.clear();
	sum1path.clear();
	for(auto tmp:e[u]){
		int v=tmp.first;
		if(v==p){
			sum2path.push_back({2,rt,v});
			flag=1;
		}else if(!flag){
			sum2path.push_back({1,rt,v});
		}else{
			if(g[rt][v]<h[rt][v])sum2path.push_back({1,rt,v});
			else sum2path.push_back({2,rt,v});
		}
		sum1path.push_back({1,rt,v});
	}
	sum1path.push_back({0,rt,u});
	
	int mi=min({sum1+cost[rt][u],sum2,g[prert][u]});
	g[rt][u]=mi;
	if(mi==sum1+cost[rt][u])gpath[rt][u]=sum1path;
	else if(mi==sum2)gpath[rt][u]=sum2path;
	else gpath[rt][u].push_back({1,prert,u});
	
	mi=min(sum1+cost[rt][u],sum2);
	h[rt][u]=mi;
	if(mi==sum1+cost[rt][u])hpath[rt][u]=sum1path;
	else hpath[rt][u]=sum2path;
}
void dfs(int u){
	for(auto tmp:e[u])
		dfs(tmp.first);
	cal(u,1,u);
	for(auto tmp:e[u]){
		int v=tmp.first;
		redfs(v,u,v);
	}
}
void getpath(int opt,int rt,int u){
	if(opt==0){
		ans[++cnt]={costpath[rt][u],rt,u};
		return ;
	}
	if(opt==1){
		for(auto tmp:gpath[rt][u])
			getpath(tmp.opt,tmp.rt,tmp.u);
		return ;
	}
	if(opt==2){
		for(auto tmp:hpath[rt][u])
			getpath(tmp.opt,tmp.rt,tmp.u);
		return ;
	}
}
signed main(){
	read(n),read(m),read(type);
	for(int i=2,fa;i<=n;i++){
		read(fa);
		char w=getchar();
		while(w<'a'||w>'z')w=getchar();
		e[fa].push_back({i,w});
	}
	for(int i=1;i<=m;i++)
		read(w[i]),cin>>s[i];
	trie.New();
	trie.val[0]=inf;
	for(int i=1;i<=m;i++)
		trie.insert(s[i],w[i],i);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			g[i][j]=inf;
	dfs(1);
	int sum=0;
	for(auto tmp:e[1])
		sum+=g[1][tmp.first];
	if(sum>=inf){
		puts("-1");
		exit(0);
	}
	write(sum),Nxt;
	if(type){
		for(auto tmp:e[1])
			getpath(1,1,tmp.first);
		write(cnt),Nxt;
		for(int i=1;i<=cnt;i++)
			write(ans[i].s),Spa,write(ans[i].t),Spa,write(ans[i].idx),Nxt;
	}
}
```
