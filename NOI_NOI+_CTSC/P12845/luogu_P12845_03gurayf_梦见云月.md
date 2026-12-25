写得我有点头晕，怎么回事呢。

第一眼看上去，感觉这玩意很像线段树优化建图状物，先这么写上。

然后我们思考朴素解法，就是每个点向自己能引爆的点连边，最后检查最少选择多少个点可以遍历全图。

这玩意不就是跑强连通分量缩点求零入度点的数量吗？

暴力做上面的东西应该拿不到多少分，把线段树优化建图捞回来，发现这样就可做了。

但是还有个问题，我们有大量无关点，实际操作时只关心叶子节点那些真实点。

这个东西倒是好处理，缩完点之后标记一下硬做就好了。

感觉我的代码写得非常诡异，好像多写了很多东西，但是能过就好。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
struct node{
	int p,l,r;
}a[1000005];
inline bool cmp(node x,node y){
	return x.p<y.p;
}
int id;
vector<int>g[1000005];
vector<int>vec[1000005];
inline void add(int x,int y){
	g[x].push_back(y);
	return;
}
struct Node{
	int id;
}tree[800005];
inline void build(int p,int l,int r){
	if (l==r){
		tree[p].id=l;
		return;
	}
	tree[p].id=++id;
	int mid=(l+r)/2;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
	add(tree[p].id,tree[p<<1].id);
	add(tree[p].id,tree[p<<1|1].id);
	return; 
}
inline void update(int p,int l,int r,int L,int R,int rt){
	if (L<=l && r<=R){
		add(rt,tree[p].id);
		return;
	}
	int mid=(l+r)/2;
	if (L<=mid){
		update(p<<1,l,mid,L,R,rt);
	}
	if (mid<R){
		update(p<<1|1,mid+1,r,L,R,rt);
	}
	return;
}

int pos[1000005];
int dfn[1000005];
int low[1000005];
int Id;
stack<int>st;

int top;
int vis[1000005];
int col[1000005];
int tag[1000005];

inline void Tarjan(int x){
	dfn[x]=low[x]=++Id;
	st.push(x);
	vis[x]=1;
	for (int i=0;i<g[x].size();i++){
		int v=g[x][i];
		if (!dfn[v]){
			Tarjan(v);
			low[x]=min(low[x],low[v]);
		}
		else if (vis[v]){
			low[x]=min(low[x],dfn[v]);
		}
	}
	if (low[x]==dfn[x]){
		int y;
		top++;
		do{
			y=st.top();
			st.pop();
			vis[y]=0;
			col[y]=top;
			
		}while (x!=y);
	}
	return;
}

int vr[1000005];
queue<int>q;
int ans;
int bt[1000005];
signed main(){
	cin>>n;
	for (int i=1;i<=n;i++){
		cin>>a[i].p>>a[i].l>>a[i].r;
	}
	
	sort(a+1,a+n+1,cmp);
	id=n;
	build(1,1,n);
	for (int i=1;i<=n;i++){
		pos[i]=a[i].p;
	}
	for (int i=1;i<=n;i++){
		int L=a[i].p-a[i].l;
		int R=a[i].p+a[i].r;
		L=lower_bound(pos+1,pos+n+1,L)-pos;
		R=upper_bound(pos+1,pos+n+1,R)-pos-1;
		if (L<=R){
			update(1,1,n,L,R,i);
		}
	}
	for (int i=1;i<=id;i++){
		if (!dfn[i]){
			Tarjan(i);
		}
	}
	for (int i=1;i<=id;i++){
		for (int j=0;j<g[i].size();j++){
			int v=g[i][j];
			if (col[v]==col[i]){
				continue;
			}
			vec[col[i]].push_back(col[v]);
		}
	}
	for (int i=1;i<=n;i++){
		tag[col[i]]=1;
	}
	for (int i=1;i<=top;i++){
		if (tag[i]){
			ans++;
			q.push(i);
			vr[i]=1;
		}
	}
	while (q.size()){
		int x=q.front();
		q.pop();
		for (int i=0;i<vec[x].size();i++){
			int v=vec[x][i];
			if (tag[v] && !bt[v]){
				bt[v]=1;
				ans--;
			}
			if (!vr[v]){
				vr[v]=1;
				q.push(v);
			}
		}
	}
	cout<<ans;
	return 0;
}
```
