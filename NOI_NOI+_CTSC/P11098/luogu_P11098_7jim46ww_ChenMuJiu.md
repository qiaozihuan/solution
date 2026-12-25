赛时依旧猪。感觉自己赛时的时候蠢飞了。  
首先一个显然的观察是，我们连上所有使用过的滑道之后会形成一棵树，所求的答案就是询问的两个点的 $LCA$。  
暴力建图不可取，但是发现这棵树是特殊的，具体的，这棵树中所有节点的儿子数量不超过 $2$，且儿子数量为 $2$ 的节点数量是 $O(n)$ 的，称这样的点为二度点。  
如果儿子数量为 $1$，那么只有当询问节点之间有祖孙关系时才会成为答案，因此二度点比较重要，我们考虑提取二度点和叶子节点建立一棵新树。  
我们发现每一条指令对应树上的一条链，不妨令 $lf_i$ 表示第 $i$ 行现在在那一列，显然初始值 $lf_i=i$，且 $lf_i$ 是递减的。  
当我们修改第 $a_i$ 条指令时，相当于对 $[a_i,n]$ 的 $lf_i$ 减去 $1$，同时，$(a_i-1,lf_{a_i-1})$ 是一个二度点。  
利用任意数据结构模拟修改的过程，不难得到全部二度点，此时，不妨假设一个不在第 $0$ 行的二度点为 $(r,c)$，则 $(r,c)$ 在我们维护的树链上的时间是一个连续的区间，也就是 $\le a_r$ 的所有修改，第 $r-c$ 个修改之后到第 $r-c+1$ 个修改之前，不妨设第 $r$ 行的二度点存在的时间为 $[L_r,R_r]$，特别的 $[L_0,R_0]=[0,n]$。  
通过数据结构也不难求出这个区间。  
则某一二度点 $(r,c)$ 在树上的父亲就是满足 $L_i\le L_r\le R_i$ 且 $i< r$ 的最大的 $i$ 对应的二度点，叶子本质上是同理的，叶子 $(n,i)$ 会在第 $n-i$ 次修改后出现，因此叶子 $(n,i)$ 的父亲就是满足 $L_i\le n-i \le R_i$ 的所有 $i$ 中的最大值。  
同样利用数据结构容易维护这个过程。  
接下来，我们对所有询问点求出在新树上的对应点，具体的，如果这个点本就是二度点或者叶子，那么对应点是它本身，否则，这个点在新树上的某一条边上，我们取这条边对应子节点。  
这个过程我们首先求出 $(r,c)$ 在第几次修改后出现，这个东西和求出二度点存在的区间本质相同，然后在对应的修改处查询当前树链上存在于新树上的它的后继即可。  
最后求答案，如果询问的两个点的对应点之间有祖孙关系，那么就取深度更小的点，否则取对应点的 $LCA$，不难做到 $O(n\log n)$。

```c++
const int N=5e5+5;
int n,m;
int a[N],pos[N];
int b[N],L[N],R[N];
int r[N<<1],c[N<<1];
int tim[N<<1],dw[N<<1];
vector<pii>q[N<<1];
struct Graph{
	struct Edge{
		int v,nxt;
	}e[N<<1];
	int n,cnt_edge;
	int head[N<<1];
	void AddEdge(int u,int v){
		e[++cnt_edge]={v,head[u]};
		head[u]=cnt_edge;
	}
}G;
struct Binary_tree{
	int c[N];
	#define lowbit(x) (x&-x)
	void add(int x,int v){
		for(int i=x;i<=n+1;i+=lowbit(i))
			c[i]+=v;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lowbit(i))
			res+=c[i];
		return res;
	}
	int kth(int k){
		if(!k)return 0;
		int x=0;
		for(int i=__lg(n+1);i>=0;i--){
			if(x+(1<<i)<n+1&&c[x+(1<<i)]<k){
				x+=(1<<i);
				k-=c[x];
			}
		}
		return x+1;
	}
	#undef lowbit
}bit;
namespace BuildTree{
int cnt;
struct Modify{
	int x,v,tp;
	bool operator <(const Modify &T)const{
		if(x^T.x)return x<T.x;
		if(tp^T.tp)return tp<T.tp;
		return v<T.v;
	}
}modify[N<<1];
set<int>S;
void build(){
	for(int i=0;i<n;i++){
		modify[++cnt]={L[i],i,1};
		modify[++cnt]={R[i]+1,i,-1};
	}
	sort(modify+1,modify+cnt+1);
	for(int i=0,j=1;i<=n;i++){
		while(j<=cnt&&modify[j].x==i){
			if(~modify[j].tp){
				if(modify[j].v){
					auto it=S.lower_bound(modify[j].v);
					G.AddEdge(*prev(it),modify[j].v);
				}
				S.insert(modify[j].v);
			}else S.erase(modify[j].v);
			j++;
		}
		G.AddEdge(*S.rbegin(),2*n-i);
	}
}
void work(){
	S.clear();
	for(int i=0,j=1;i<=n;i++){
		while(j<=cnt&&modify[j].x==i){
			if(~modify[j].tp)S.insert(modify[j].v);
			else S.erase(modify[j].v);
			j++;
		}
		for(auto tmp:q[i]){
			int r=tmp.first,idx=tmp.second;
			auto it=S.lower_bound(r);
			if(it==S.end())dw[idx]=2*n-i;
			else dw[idx]=*it;
		}
	}
}	
}
int cnt_dfn;
int dfn[N<<1],dep[N<<1],st[20][N<<1];
void dfs(int u,int fa){
	dfn[u]=++cnt_dfn;
	st[0][cnt_dfn]=fa;
	for(int i=G.head[u];i;i=G.e[i].nxt){
		int v=G.e[i].v;
		if(v==fa)continue;
		dep[v]=dep[u]+1;
		dfs(v,u);
	}
}
int LCA(int u,int v){
	if(u==v)return u;
	u=dfn[u],v=dfn[v];
	if(u>v)swap(u,v);
	int j=__lg(v-u);
	return Min(st[j][u+1],st[j][v-(1<<j)+1]);
}
signed main(){
	read(n);
	for(int i=1;i<=n;i++){
		read(a[i]);
		pos[a[i]]=i;
	}
	
	for(int i=1;i<=n;i++)
		bit.add(i,1);
	set<int>S;
	for(int i=1;i<=n;i++){
		bit.add(a[i],-1);
		b[a[i]-1]=bit.query(a[i]-1);
	}
	read(m);
	for(int i=1;i<=2*m;i++){
		read(r[i]),read(c[i]);
		if(r[i]==n)tim[i]=n-c[i];
		else q[r[i]].push_back({c[i],i});
	}
	L[0]=0,R[0]=n;
	for(int i=1;i<n;i++){
		bit.add(pos[i],1);
		if(i-b[i]==0)L[i]=0;
		else L[i]=bit.kth(i-b[i]);
		R[i]=bit.kth(i-b[i]+1)-1;
		for(auto tmp:q[i])
			tim[tmp.second]=bit.kth(i-tmp.first);
	}

	BuildTree::build();
	for(int i=1;i<n;i++)
		q[i].clear();
	for(int i=1;i<=2*m;i++)
		q[tim[i]].push_back({r[i],i});
	BuildTree::work();
	
	dfs(0,0);
	for(int j=1;j<20;j++)
		for(int i=1;i+(1<<j)-1<=cnt_dfn;i++)
			st[j][i]=Min(st[j-1][i],st[j-1][i+(1<<j-1)]);
	
	for(int i=1;i<2*m;i+=2){
		if(r[i]>r[i+1]){
			swap(r[i],r[i+1]);
			swap(c[i],c[i+1]);
			swap(dw[i],dw[i+1]);
		}
		if(LCA(dw[i],dw[i+1])==dw[i]){
			write(r[i]),Spa,write(c[i]),Nxt;
		}else{
			int lca=LCA(dw[i],dw[i+1]);
			write(lca),Spa,write(b[lca]),Nxt;
		}
	}
}
```
