首先求出点 $1$ 到每个点和点 $n$ 到每个点的最短路，然后随便选一条点 $1$ 到点 $n$ 的最短路，对于不在这条最短路上的点，其答案肯定就是这条最短路的长度。

然后枚举原图的每条边 $(u,v)$，设边权为 $w$，那么强制过这条边的最短路长度为 $dis(1,u)+dis(v,n)+w$。于是我们需要找到，走这条路径时可以不走最短路上的哪些边，然后更新这些边的答案即可。

显然先求出以点 $1$ 为根的最短路树，然后我们从点 $n$ 往上跳，直到跳到点 $1$，并把中途的边都在树上删掉，显然我们删掉的边为一条链。

此时我们考虑枚举的这条边的两个端点，如果这两个点在删去这条链后的树上连通，那么这条边更新不了任何最短路上的边的答案。否则，可以更新这两个点所在连通块之间被删掉的边，显然这些边是连续的，使用线段树更新即可。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define mid (l+r>>1)
#define ls (node<<1)
#define rs (node<<1|1)
#define inf (LONG_LONG_MAX>>2)
using namespace std;
struct node{
	int num,val;
	inline friend bool operator < (node _1,node _2){
		return _1.val>_2.val;
	}
}t;
struct path{
	int to,val,id;
};
int n,m,x,y,z,a[300001],b[300001],fa[300001],u[300001],cnt,h[300001],pos[300001],tag[1200001],ans[300001];
bool vis[300001];
vector<path>g[300001];
priority_queue<node>q;
inline int find(int i){
	return fa[i]==i?i:fa[i]=find(fa[i]);
}
inline void build(int node,int l,int r){
	tag[node]=inf;
	if(l==r){
		return;
	}
	build(ls,l,mid);
	build(rs,mid+1,r);
}
inline void update(int node,int l,int r,int L,int R,int val){
	if(L<=l&&r<=R){
		tag[node]=min(tag[node],val);
		return;
	}
	if(L<=mid){
		update(ls,l,mid,L,R,val);
	}
	if(R>mid){
		update(rs,mid+1,r,L,R,val);
	}
}
inline int query(int node,int l,int r,int L){
	if(l==r){
		return tag[node];
	}
	if(L<=mid){
		return min(tag[node],query(ls,l,mid,L));
	}
	else{
		return min(tag[node],query(rs,mid+1,r,L));
	}
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>x>>y>>z;
		g[x].push_back(path{y,z,i});
		g[y].push_back(path{x,z,i});
		a[i]=b[i]=inf;
	}
	b[n]=0;
	q.push(node{n,b[n]});
	while(!q.empty()){
		t=q.top();
		q.pop();
		if(t.val!=b[t.num]){
			continue;
		}
		for(path j:g[t.num]){
			if(t.val+j.val<b[j.to]){
				b[j.to]=t.val+j.val;
				q.push(node{j.to,b[j.to]});
			}
		}
	}
	if(b[1]==inf){
		for(int i=1;i<=m;i++){
			cout<<"T_T\n";
		}
		return 0;
	}
	a[1]=0;
	q.push(node{1,a[1]});
	while(!q.empty()){
		t=q.top();
		q.pop();
		if(t.val!=a[t.num]){
			continue;
		}
		for(path j:g[t.num]){
			if(t.val+j.val<a[j.to]){
				a[j.to]=t.val+j.val;
				fa[j.to]=t.num;
				u[j.to]=j.id;
				q.push(node{j.to,a[j.to]});
			}
		}
	}
	for(int i=n;i>=1;i=x){
		cnt++;
		h[i]=cnt;
		x=fa[i];
		fa[i]=i;
		pos[cnt]=u[i];
		vis[u[i]]=1;
	}
	cnt--;
	build(1,1,cnt);
	for(int i=1;i<=n;i++){
		for(path j:g[i]){
			if(!vis[j.id]){
				x=h[find(i)];
				y=h[find(j.to)];
				if(x!=y){
					update(1,1,cnt,min(x,y),max(x,y)-1,j.val+a[i]+b[j.to]);
				}
			}
		}
	}
	for(int i=1;i<=cnt;i++){
		ans[pos[i]]=query(1,1,cnt,i);
	}
	for(int i=1;i<=m;i++){
		if(ans[i]==0){
			cout<<a[n]<<'\n';
		}
		else if(ans[i]==inf){
			cout<<"T_T\n";
		}
		else{
			cout<<ans[i]<<'\n';
		}
	}
	return 0;
}
```
