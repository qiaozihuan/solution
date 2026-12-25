场上写的 $O(nm)$ 拿到了 70pts，为啥我把 100 pts 的所有东西都想到了但是不敢写呢。

其实思路十分自然，考虑容斥，我钦定一个集合 $S$ 强制满足有 $(-1)^{|S|}$ 的容斥系数，那么经典 trick 是把容斥系数带到 DP 的答案里面，每次钦定的时候乘上 $-1$ 即可。

然后你会有一个 $O(nm)$ 的朴素 DP，你记 $f_{i,j}$ 为在 $i$ 处的极大限制为 $j$ 时对答案的贡献，因为每个限制只能影响往上的 $O(1)$ 位，所以我们状态总数是 $O(n+m)$。转移的话就是枚举将 $f_{u,x}$ 与 $f_{v,y}$ 直接合并，看是否能够进行匹配。

然后你发现状态不是瓶颈，考虑优化这个转移。对于每个节点建一棵 trie 树，然后你 DP 的转移其实相当于对于两颗 trie 树的合并，观察一下你发现相当于你先对于第一棵的每个节点，插入到第二棵里面，做一个子树乘，再将第二棵的每个节点插入到第一棵里面做子树乘，然后你再把这两颗 trie 合并起来，这个两个功能可以写到一个线段树合并里面，这个东西复杂度和线段树合并一样，于是我们的时间复杂度就是 $O(n+m)$ 的，但是带上字符集、串长等大常数。
#### code
```
const int N=5e4+5,M=1e6+5,K=1e5+5,mod=1234567;
int n,m,tmp;
vector<int> to[N],lim[N];
int pw[6]={1,10,100,1000,10000,100000};
int chu[K][6],mo[K][6];
int idx;
struct Node{int ch[10],v,lazy;int&operator[](int p){return ch[p];}}tr[M];
int rt[N];
inline void newnode(int& u){
	if(u)return ;
	tr[u=++idx].lazy=1;
}
inline void insert(int u,int x){
	for(int i=0;i<5;i++){
		int d=mo[chu[x][4-i]][1];
		newnode(tr[u][d]); u=tr[u][d];
	}
	tr[u].v=mod-1;
}
inline void cover(int u,int v){
	tr[u].v=tr[u].v*v%mod;
	tr[u].lazy=tr[u].lazy*v%mod;
}
void pushdown(int u){
	if(tr[u].lazy==1)return ;
	for(int i=0;i<10;i++)if(tr[u][i])cover(tr[u][i],tr[u].lazy);
	tr[u].lazy=1;
}
int _merge(int u,int v,int cu,int cv){
	if(u>v)swap(u,v),swap(cu,cv);
	if(!v)return 0;
	if(!u){cover(v,cu); return v;}
	pushdown(u),pushdown(v);
	int _cu=cu,_cv=cv;
	(cu+=tr[u].v)%=mod,(cv+=tr[v].v)%=mod;
	tr[u].v=(tr[u].v*tr[v].v+_cu*tr[v].v+_cv*tr[u].v)%mod;
	for(int i=0;i<10;i++)tr[u][i]=_merge(tr[u][i],tr[v][i],cu,cv);
	return u;
}
int merge(int u,int v){
	if(!u||!v)return u+v;
	pushdown(u),pushdown(v);
	(tr[u].v+=tr[v].v)%=mod;
	for(int i=0;i<10;i++)tr[u][i]=merge(tr[u][i],tr[v][i]);
	return u;
}
void dfs(int u){
	newnode(rt[u]),tr[rt[u]].v=1;
	for(int x:lim[u])insert(rt[u],x);
	for(int v:to[u])dfs(v),rt[u]=_merge(rt[u],rt[v],0,0);
	int _rt=0,_v=tr[rt[u]].v;
	pushdown(rt[u]);
	for(int i=0;i<10;i++)_rt=merge(_rt,tr[rt[u]][i]);
	newnode(_rt); (tr[rt[u]=_rt].v+=10*_v)%=mod;
}
signed main(){
	freopen("num.in","r",stdin);
	freopen("num.out","w",stdout);	
	for(int i=0;i<=100000;i++)for(int j=0;j<=5;j++)chu[i][j]=i/pw[j];
	for(int i=0;i<=100000;i++)for(int j=0;j<=5;j++) mo[i][j]=i%pw[j];
	n=read(),m=read();
	for(int i=2;i<=n;i++)to[read()+1].pb(i);
	while(m--)tmp=read()+1,lim[tmp].pb(read());
	dfs(1);
	int ans=1; for(int i=1;i<=n;i++)ans=ans*10%mod;
	printf("%d\n",(ans+mod-tr[rt[1]].v)%mod);
	return 0;
}
```
