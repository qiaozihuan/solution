考场上被卡了，难受。

考虑随机给点赋权，树上路径可以拆成四个点关于根节点的信息，用主席树维护。哈希判断前缀和是否相等。

考虑如何判断，可以外层二分，不过显然直接主席树上二分就行。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod=1e9+7;
int n,m;
struct node{
	int nex,to;
}e[1000005];
int tot;
int he[1000005];
inline void add(int x,int y){
	e[++tot].nex=he[x];
	e[tot].to=y;
	he[x]=tot;
	return;
}
int col[1000005];
int f[300005][21];
int dep[300005];
int rt[300005];
int Id;
unsigned long long w[300005];
long long ww[300005];
struct Node{
	int ls,rs;
	unsigned long long sum;
	long long sm;
}tree[8000005];
int vis[300005];
inline int insert(int pre,int l,int r,int pos){
	int p=++Id;
	tree[p]=tree[pre];
	if (l==r){
		tree[p].sum+=w[pos];
		tree[p].sm=(tree[p].sm+ww[pos])%mod;
		return p;
	}
	int mid=(l+r)/2;
	if (pos<=mid){
		tree[p].ls=insert(tree[p].ls,l,mid,pos);
	}
	else{
		tree[p].rs=insert(tree[p].rs,mid+1,r,pos);
	}
	tree[p].sum=tree[tree[p].ls].sum+tree[tree[p].rs].sum;
	tree[p].sm=(tree[tree[p].ls].sm+tree[tree[p].rs].sm)%mod;
	return p;
}



inline int lca(int x,int y){
	if (dep[x]<=dep[y]){
		swap(x,y);
	}
	for (int i=20;~i;i--){
		if (dep[f[x][i]]>=dep[y]){
			x=f[x][i];
		}
	}
	if (x==y){
		return x;
	}
	for (int i=20;~i;i--){
		if (f[x][i]!=f[y][i]){
			x=f[x][i];
			y=f[y][i];
		}
	}
	return f[x][0];
}


inline unsigned long long calc(int x,int y,int l,int lf){
	return tree[x].sum+tree[y].sum-tree[l].sum-tree[lf].sum;
}
inline long long cc(int x,int y,int l,int lf){
	return (((tree[x].sm+tree[y].sm)%mod-(tree[l].sm+tree[lf].sm)%mod)+mod)%mod;
}

inline int Get(int x,int y,int l1,int fl1,int u,int v,int l2,int fl2,int l,int r){
	if (calc(x,y,l1,fl1)==calc(u,v,l2,fl2) && cc(x,y,l1,fl1)==cc(u,v,l2,fl2)){
		return n+1;
	}
	if (l==r){
		return l;
	}
	int mid=(l+r)/2;
	
	if (calc(tree[x].ls,tree[y].ls,tree[l1].ls,tree[fl1].ls)!=calc(tree[u].ls,tree[v].ls,tree[l2].ls,tree[fl2].ls) || cc(tree[x].ls,tree[y].ls,tree[l1].ls,tree[fl1].ls)!=cc(tree[u].ls,tree[v].ls,tree[l2].ls,tree[fl2].ls)){
		return Get(tree[x].ls,tree[y].ls,tree[l1].ls,tree[fl1].ls,tree[u].ls,tree[v].ls,tree[l2].ls,tree[fl2].ls,l,mid);
	}
	else{
		return Get(tree[x].rs,tree[y].rs,tree[l1].rs,tree[fl1].rs,tree[u].rs,tree[v].rs,tree[l2].rs,tree[fl2].rs,mid+1,r);
	}
}
queue<int>q;

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
//	freopen("tree.in","r",stdin);
//	freopen("tree.out","w",stdout);
	mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
	cin>>n;
	for (int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		add(x,y);
		add(y,x);
	}
	for (int i=1;i<=n;i++){
		cin>>col[i];
		w[i]=rng();
		ww[i]=rng()%mod;
	} 
	rt[0]=0;
	q.push(1);
	vis[1]=1;
	dep[1]=1;
	while (q.size()){
		int x=q.front();
		q.pop();
		for (int i=he[x];i;i=e[i].nex){
			int v=e[i].to;
			if (vis[v]){
				continue;
			}
			f[v][0]=x;
			dep[v]=dep[x]+1;
			q.push(v);
			vis[v]=1;
		}
		rt[x]=insert(rt[f[x][0]],1,n,col[x]);
		for (int i=1;i<=20;i++){
			f[x][i]=f[f[x][i-1]][i-1];
		}
	}
	cin>>m;
	while (m--){
		int x,y,u,v;
		cin>>x>>y>>u>>v;
		int l1=lca(x,y);
		int l2=lca(u,v);
		int fl1=f[l1][0];
		int fl2=f[l2][0];
		cout<<Get(rt[x],rt[y],rt[l1],rt[fl1],rt[u],rt[v],rt[l2],rt[fl2],1,n)-1<<"\n";
	}
	return 0;
}
```
###
