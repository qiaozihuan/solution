### Preface
这题没想清楚的话有点难写的。  
### Problem
Bessie 喜欢在 Cowflix 上看节目，并且喜欢在农场里的不同地方看。

Farmer John 的农场可以被描述成一颗 $n$ 个节点的树，并且 Bessie 只可能在树上的一些指定的节点处看节目。每个节点是否要看节目将在初始时给定；保证至少在一个节点处会看节目。

不幸的是，Cowflix 为了避免奶牛们使用公用账号，采取了一个新的会员策略：
* Bessie 将多次付款，每次选择树上任意一个大小为 $d$ 的**连通块**，为其支付 $d+k$ 的代价，才能够在这些位置看节目。

换言之，Bessie 将选取若干**连通块** $c_1,c_2,\dots,c_C$，支付 $\sum_{i=1}^C(|c_i|+k)$ 的代价，才可以在这些连通块的各个节点处看节目；即，**被指定的节点必须被某个连通块包含，不被指定的节点不必被包含**。

Bessie 觉得这个策略的代价太昂贵了，考虑是否要改在 Mooloo 上看节目。为了帮助其决策，你应当告诉之 $k$ 取遍 $1\sim n$ 时看节目的最小总代价。

$1\le n\le2\times10^5$。
### Solution  
首先注意到一个事，在一棵树上若 $k$ 确定，则两个距离小于等于 $k$ 的点可以被直接合并（也包括他们路径上的点），基于此我们可以证明有用的点的数量为 $O(\dfrac{n}{k})$ 的，在 $k\in[1,n]$ 时总量为 $O(n\log n)$。  
我们可以基于那个简化过的树结构在上面 dp，这部分不多做赘述，主要讲解如何维护简化的树结构，我们需要用到并查集维护点。  

对于 $k\in[1,n]$，我们重复如下步骤：  

拿出所有的特殊点，将他们按照 dfn 序排序。  
然后我们考虑一对在这个序列中相邻的特殊点，如果他们之间的距离小于 $k$ 则让他们轮流向上跳，类似求 LCA，边跳边用并查集合并路径上的点直到两个点相同，注意要将路径上的点全部染为特殊点。  
然后我们再两两拿出他们的 LCA，建出虚树并在上面 DP。

容易注意到虽然在这个过程中点的相对位置不会发生改变，但是树的结构会发生改变，前面我们在合并和动态规划中都要用到**两点距离**这个数据，于是我们需要动态维护这个数据，我们可以求 LCA，所以我们实质上是在维护点的深度。  

所幸我们不需要在一个动态的结构上维护信息，由于点的相对位置不改变，我们只需要在把儿子合并到父亲上的时候把儿子对其子树的深度贡献撤销即可，这部分我们可以使用线段树维护。  

最终的复杂度是 $O(n\log^2 n)$ 的，不可优化的地方有两个，一个 $\log$ 是调和级数的，一个是线段树的，他们两个相乘便有两个 $\log$。  

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+10;
int n,k,C,fa[N],u,v,dp[N][2];string s;
vector <int> edge[N];
int find(int x){
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
int Tree[N<<2]; 
void update(int rt,int left,int right,int L,int R,int x){
	if(left>=L&&right<=R){
		Tree[rt]+=x;
		return;
	}int mid=(left+right)>>1;
	if(L<=mid)update(rt<<1,left,mid,L,R,x);
	if(mid<R)update(rt<<1|1,mid+1,right,L,R,x);
}
int query(int rt,int left,int right,int x){
	if(left==right)return Tree[rt];
	int res=Tree[rt],mid=(left+right)>>1;
	if(x<=mid)res+=query(rt<<1,left,mid,x);
	else res+=query(rt<<1|1,mid+1,right,x);
	return res;
}
int dep[N],dfn[N],End[N],par[N],cnt;
vector <int> o,p,tmp;
namespace distance{
	int st[N][18];
	void dfs(int u,int fa){
		dfn[u]=End[u]=++cnt;
		dep[u]=dep[fa]+1;
		st[u][0]=fa;
		for(int i=1;i<=17;i++)
			st[u][i]=st[st[u][i-1]][i-1];
		for(auto v:edge[u]){
			if(v==fa||v==u)continue;
			dfs(v,u);par[v]=u;
			End[u]=End[v];
		}
		update(1,1,n,dfn[u],End[u],1);
	}
	int lca(int x,int y){
		if(dep[x]<dep[y])swap(x,y);
		for(int i=17;i>=0;i--){
			if(dep[st[x][i]]>=dep[y])x=st[x][i];
		}
		if(x==y)return x;
		for(int i=17;i>=0;i--){
			if(st[x][i]!=st[y][i])
				x=st[x][i],y=st[y][i];
		}
		return st[x][0];
	}
	int calc(int x,int y){
		return query(1,1,n,dfn[x])+query(1,1,n,dfn[y])-2*query(1,1,n,dfn[lca(x,y)]);
	}
}
void merge(int x,int y){
	x=find(x);y=find(y);
	if(x!=y){
		if(s[x]!='1')s[x]='1',C++,tmp.push_back(x);
		update(1,1,n,dfn[y],End[y],-1);
	}
	fa[y]=x;
}
void init(int u,int fa){
	if(s[u]=='1')o.push_back(u);
	p.push_back(u);
	for(auto v:edge[u]){
		if(v==fa||v==u)continue;
		init(v,u);
	}
}
void Merge(int x,int y){
	while(x!=y){
		x=find(x);y=find(y);
		if(x==y)break;
		if(dep[x]<dep[y])swap(x,y);
		assert(par[x]==distance::st[x][0]);
		merge(par[x],x);
	}
}
vector <int> tree[N];
void dfs(int u,int fa){
	if(s[u]=='1')dp[u][0]=1e9,dp[u][1]=k;
	else dp[u][0]=0,dp[u][1]=k+1;
	for(auto v:tree[u]){
		if(v==fa||v==u)continue;
		dfs(v,u);
		dp[u][0]+=min(dp[v][0],dp[v][1]);
		dp[u][1]+=min(dp[v][0],min(dp[v][1],dp[v][1]-k+(distance::calc(u,v)-1)));
		dp[u][0]=min(dp[u][0],(int)1e9);
	}
}
bool cmp(int x,int y){return dfn[x]<dfn[y];}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>s;s=" "+s;
	for(int i=1;i<=n;i++)C+=s[i]-'0';
	for(int i=1;i<=n;i++)fa[i]=i;
	for(int i=1;i<n;i++){
		cin>>u>>v;
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	dep[0]=-1;
	distance::dfs(1,0);
	for(k=1;k<=n;k++){
		par[1]=0;
		cnt=0;o.clear();p.clear();
		init(1,0);tmp.clear();
		sort(o.begin(),o.end(),cmp);
		for(int i=1;i<o.size();i++){
			if(distance::calc(o[i-1],o[i])<=k){
				int LCA=distance::lca(o[i-1],o[i]);
				Merge(o[i-1],LCA);
				Merge(o[i],LCA);
			}
		}
		for(int i=1;i<o.size();i++){
			tmp.push_back(distance::lca(o[i-1],o[i])); 
		}
		for(auto u:tmp){
			o.push_back(u),p.push_back(u);
		}
		for(auto &u:o)u=find(u);
		sort(o.begin(),o.end(),cmp);
		for(auto i:p)tree[i].clear();
		stack <int> st;
		st.push(1);
		for(int i=0;i<o.size();i++){
			if(i>0&&o[i-1]==o[i])continue;
			if(st.size()==0){
				st.push(o[i]);
			}else{
				assert(st.size());
				while(st.top()!=o[i]&&distance::lca(st.top(),o[i])!=st.top()){
					int now=st.top();
					st.pop();
					assert(st.size());
					tree[now].push_back(st.top());
					tree[st.top()].push_back(now);
				}
				if(!(st.size()&&st.top()==o[i]))st.push(o[i]);
			}
		}
		while(st.size()){
			int now=st.top();
			st.pop();
			if(!st.size())break;
			tree[now].push_back(st.top());
			tree[st.top()].push_back(now);
		}
		for(auto i:p)edge[i]=tree[i];
		dfs(1,0);
		cout<<min(dp[1][0],dp[1][1])+C<<"\n";
	}
	return 0;
}

```
