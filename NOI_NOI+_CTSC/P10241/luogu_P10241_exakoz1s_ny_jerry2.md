## 思路
~~毒瘤题~~。

一般的最长上升子序列，都是在序列上进行的。  
但这个不同，它是在一颗树上求一遍最长上升子序列。

那又怎么做呢？  

对于一对点 $s$ 与 $t$，我们显然可以找到他们的 LCA。  
看到 LCA，我们就想到了**将他们拆成两条链**。  
一条是从下往上的链 $$s \to LCA$$，另一条是从上往下的链 $$ LCA \to t$$。

**那么，我们实际上可以枚举一颗子树**。  
假设该子树的根为 $u$，我们可以让 $u$ 为最长上升子序列中间的某个点。即从某个点到 $u$，再从 $u$ 到另外的某个点。当然，为了方便考虑，这些点都应该是在 $u$ 这颗子树内。

那么初始状态就有了，**设 $f_u$ 表示以 $u$  为根的子树中，最长上升子序列的长度是多少**。  
$g_u$ 则与 $f_u$ 恰好相反，**表示最长下降子序列**。

转移：$f_u = \max(f_u,f_j+1)$，其中：$j \supseteq son_u$ 且 $a_j <a_u$。  
$son_u$ 表示 $u$ 的儿子。

最长下降子序列类似。

考虑到合并状态的过程中，**我们只需要选择拼接最长上升子序列与最长下降子序列即可**，因此可以线段树合并。

线段树中存储值域，剩下的套模板即可。

当然，因为值域过大，我们**要先离散化**。

## 代码
```cpp
#include<iostream>
#include<cstring>
#include<algorithm>
#define pii pair<int,int>
using namespace std;
const int N=2e5+10;
int h[N],e[N],ne[N],idx;
void add(int a,int b){
	e[idx]=b,ne[idx]=h[a],h[a]=idx++;
}
int w[N];
int w2[N];
int n;
struct tree{
	int f,g;
	int l,r;
}tr[N<<5];
int num;
void push_up(int u){
	tr[u].g=max(tr[tr[u].l].g,tr[tr[u].r].g);
	tr[u].f=max(tr[tr[u].l].f,tr[tr[u].r].f);
}
void add(int x,int f,int g,int &u,int l,int r){
	if(!u){
		u=++num;
	}
	if(l==r){
		tr[u].f=max(tr[u].f,f);
		tr[u].g=max(tr[u].g,g);
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid){
		add(x,f,g,tr[u].l,l,mid);
	}else{
		add(x,f,g,tr[u].r,mid+1,r);
	}
	push_up(u);
}
int root[N];
int ans;
int merge(int a,int b,int l,int r){
//	cout<<a<<' '<<b<<endl;
	if(!a){
		return b;
	}
	if(!b){
		return a;
	}
	if(l==r){
		tr[a].f=max(tr[a].f,tr[b].f);
		tr[a].g=max(tr[a].g,tr[b].g);
		return a;
	}
	ans=max(ans,tr[tr[a].l].f+tr[tr[b].r].g);
	ans=max(ans,tr[tr[b].l].f+tr[tr[a].r].g);
	
	tr[a].f=max(tr[a].f,tr[b].f);
	tr[a].g=max(tr[a].g,tr[b].g);
	
	int mid=(l+r)>>1;
	tr[a].l=merge(tr[a].l,tr[b].l,l,mid);
	tr[a].r=merge(tr[a].r,tr[b].r,mid+1,r);
	push_up(a);
	return a;
}
pii query(int u,int l,int r,int l2,int r2){
	if(l>r){
		return {0,0};
	}
	if(l2>=l&&r2<=r){
		return {tr[u].f,tr[u].g};
	}
	pii res={0,0};
	int mid=(l2+r2)>>1;
	if(l<=mid){
		res=query(tr[u].l,l,r,l2,mid);
	}
	if(r>mid){
		pii t=query(tr[u].r,l,r,mid+1,r2);
		res.first=max(res.first,t.first);
		res.second=max(res.second,t.second);
	}
	return res;
}
int f[N],g[N];
void dfs(int u,int fa){
	bool is_leaf=1;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(j==fa){
			continue;
		}
		is_leaf=0;
		dfs(j,u);
		int t1=query(root[j],1,w[u]-1,1,n).first;
		int t2=query(root[j],w[u]+1,n,1,n).second;
		f[u]=max(f[u],t1+1);
		g[u]=max(g[u],t2+1);
		int ans1=query(root[u],1,w[u]-1,1,n).first+t2+1;
		int ans2=query(root[u],w[u]+1,n,1,n).second+t1+1;
		int res=max(ans1,ans2);
		ans=max(ans,res);
		root[u]=merge(root[u],root[j],1,n);
	}
	if(is_leaf){
		f[u]=1;
		g[u]=1;
	}
	add(w[u],f[u],g[u],root[u],1,n);
}
int main(){
	memset(h,-1,sizeof h);
	cin>>n;
	for(int i=1;i<=n;i++){
		scanf("%d",&w[i]);
		w2[i]=w[i];
	}
	sort(w2+1,w2+n+1);
	for(int i=1;i<=n;i++){
		w[i]=lower_bound(w2+1,w2+n+1,w[i])-w2;
	}
	for(int i=1;i<n;i++){
		int a,b;
		scanf("%d%d",&a,&b);
		add(a,b);
		add(b,a);
	}
	dfs(1,-1);
	cout<<ans;
}
```
