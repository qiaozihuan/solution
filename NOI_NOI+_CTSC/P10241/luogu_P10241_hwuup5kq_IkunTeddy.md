# 题目大意

给你一棵 $n$ 个点的树，求树上 LIS。

# 题目分析

看到 LIS 我们首先考虑 dp，在 LCA 处拼接两条链即可。dp 后效性只与值域相关，我们只需在每个点处记录 $f[u][val]$ 表示 $u$ 子树内以 $val$ 结尾的祖先链方向的最长 LIS 长度，$g[u][val]$ 表示子树内以 $val$ 结尾的祖先链方向的最长 LDS 长度。

答案即为 $ans=\max(\max\limits_{i=1}^{V}{\max\limits_{j=i+1}^{V}f[u][i]+g[v][j]},\max\limits_{i=1}^{V}{\max\limits_{j=i+1}^{V}f[v][i]+g[u][j]})$。

转移式为 $f[u][i]=\max(f[u][i],f[v][i]),f[u][val[u]]=\max(f[u][val[u]],\max\limits_{i=1}^{val[u]-1}{f[v][i]}+1)$。$g$ 数组的转移式同理。

我们显然发现转移可以用**线段树合并**进行维护。

对于答案这种用一段值域去更新一个值的式子我们可以用**线段树上整体 dp** 来维护。

时间复杂度 $O(n\log{n})$，理论比点分树的复杂度优秀，但是由于线段树的巨大常数，喜提倒数第三劣解。

# Code
```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
const int maxn=2e5+10; 
int n,N,rmx,ans;
int s[maxn],disc[maxn];
struct Edge{
	int v,next;
}edge[maxn<<1];
int head[maxn],tot;
void add_edge(int u,int v){
	edge[++tot].v=v;
	edge[tot].next=head[u];
	head[u]=tot;
}
//
struct node{ //分别维护以s[u]结尾的 最长上升子序列 和 最长下降子序列 
	int ls,rs;
	int mx;
	node(){mx=0;}
}tree[maxn*100];
int nodecnt,rt[maxn][2];
void pushup(int v){
	tree[v].mx=max(tree[tree[v].ls].mx,tree[tree[v].rs].mx);
}
void update(int &v,int l,int r,int x,int k){
	if(!v)v=++nodecnt;
	if(l==r){
		tree[v].mx=max(tree[v].mx,k);
		return ;
	}
	int mid=(l+r)>>1;
	if(x<=mid)update(tree[v].ls,l,mid,x,k);
	else update(tree[v].rs,mid+1,r,x,k);
	pushup(v);
}
void ask(int x,int y,int l,int r){ //分治树上整体dp 
	if(!x&&!y)return ;
	if(!x){
		ans=max(ans,tree[y].mx+rmx); //尝试更新答案 
		return ;
	}
	if(!y){
		rmx=max(rmx,tree[x].mx); //虽然y树没了但是[l,N]的最大值依旧更新 
		return ;
	}
	if(l==r){
		ans=max(ans,tree[y].mx+rmx); //用[l+1,N]的最大值更新答案 
		rmx=max(rmx,tree[x].mx); //更新[l,N]的最大值 
		return ;
	}
	int mid=(l+r)>>1;
	ask(tree[x].rs,tree[y].rs,mid+1,r); //先去右边
	ask(tree[x].ls,tree[y].ls,l,mid); //再去左边 
}
int merge(int x,int y,int l,int r){ //线段树合并 
	if(!x||!y)return x|y;
	if(l==r){
		tree[x].mx=max(tree[x].mx,tree[y].mx);
		return x;
	}
	int mid=(l+r)>>1;
	tree[x].ls=merge(tree[x].ls,tree[y].ls,l,mid);
	tree[x].rs=merge(tree[x].rs,tree[y].rs,mid+1,r);
	pushup(x);
	return x;
}
int ask_max(int v,int l,int r,int x,int y){
	if(!v)return 0;
	if(l>y||r<x)return 0;
	if(l>=x&&r<=y)return tree[v].mx;
	int mid=(l+r)>>1;
	return max(ask_max(tree[v].ls,l,mid,x,y),ask_max(tree[v].rs,mid+1,r,x,y));
}
//
void dfs(int u,int fa){
	update(rt[u][0],1,N,s[u],1); //初始长度 
	update(rt[u][1],1,N,s[u],1);
	for(int i=head[u];i;i=edge[i].next){
		int v=edge[i].v;
		if(v==fa)continue ; 
		dfs(v,u);
		rmx=0; //在LCA处拼接答案 
		ask(rt[v][1],rt[u][0],1,N);
		rmx=0;
		ask(rt[u][1],rt[v][0],1,N); //拼接答案 
		ans=max(ans,ask_max(rt[u][0],1,N,1,N));
		rt[u][0]=merge(rt[u][0],rt[v][0],1,N); //线段树合并 
		rt[u][1]=merge(rt[u][1],rt[v][1],1,N);
		update(rt[u][0],1,N,s[u],ask_max(rt[u][0],1,N,1,s[u]-1)+1); //尝试用s[u]更新两种子序列长度
		update(rt[u][1],1,N,s[u],ask_max(rt[u][1],1,N,s[u]+1,N)+1); 
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>s[i],disc[++N]=s[i];
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		add_edge(u,v);
		add_edge(v,u);
	}
	sort(disc+1,disc+1+N);
	N=unique(disc+1,disc+1+N)-disc-1;
	for(int i=1;i<=n;i++)s[i]=lower_bound(disc+1,disc+1+N,s[i])-disc;
	dfs(1,0);
	cout<<ans<<'\n';

	return 0;
}
```
