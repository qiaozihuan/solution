非常有练习价值的紫题。

先暂不考虑边权限制，转换一下题意：前 $n-1$ 条边构成原图的最小生成树，后 $m-n+1$ 条边不能作为最小生成树的边。回顾一下次小生成树的做法，枚举一条非树边，再找出环上非自身的最小值。因此，本题的意思就是，对于每条非树边与最小生成树构成的环中，其边权大于环上任意其它边的边权，树剖 + 线段树优化建图 + 拓扑排序即可。

然后再来考虑边权的限制。从 $1$ 到 $m$ 做个扫描线，设当前边权为 $val$，结合拓扑排序，一条边当且仅当入度为零了才可以加入队列，当且仅当 $val\geq l_i$ 才可以作为边权 $val$ 的候选边，然后运用贪心的思想，当有多条候选边时取 $minr_i$ 最小的，$r_i$ 为它能抵达的所有边的 $r_i$ 的最小值。时间复杂度为 $O(m\log m)$，常数较大。

实现细节较多，并且**数组较多，清空时一定要仔细**。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef pair<int,int> pii;
const int N=5e5+2;
struct edge{
	int x,y,l,r;
}s[N];
vector<pair<int,int>> e[N];
int n,m,num,maxnum,fa[N],son[N],siz[N],dfn[N],mat[N],tp[N],dep[N],old[N],ans[N];
int rd[N<<5],minr[N<<5];
vector<int> to[N<<5];
void dg(int x){
	siz[x]=1;
	int maxs=0,idx=0;
	for(auto it:e[x]){
		int y=it.first;
		if(y==fa[x]) continue;
		fa[y]=x,mat[y]=it.second,dep[y]=dep[x]+1;
		dg(y);
		siz[x]+=siz[y];
		if(siz[y]>maxs) maxs=siz[y],idx=y;
	}
	son[x]=idx;
	return;
}
void dg0(int x){
	dfn[x]=++num;old[num]=x;
	if(!tp[x]) tp[x]=x;
	if(son[x]){
		tp[son[x]]=tp[x];
		dg0(son[x]);
	}
	for(auto it:e[x]){
		int y=it.first;
		if(y!=fa[x] && y!=son[x]) dg0(y);
	}
	return;
}
void addedge(int x,int y){
	to[x].push_back(y);
	rd[y]++;
	return;
}
void iv(int u,int l,int r,int x,int y,int z){
	if(x<=l && r<=y){
		addedge(u+m,z);
		return;
	}
	int mid=l+r>>1;
	if(x<=mid) iv(u<<1,l,mid,x,y,z);
	if(mid<y) iv(u<<1|1,mid+1,r,x,y,z);
	return;
}
void build(int u,int l,int r){
	if(l==r){
		addedge(mat[old[l]],u+m);
		maxnum=max(maxnum,u+m);
		return;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	addedge((u<<1)+m,u+m);
	build(u<<1|1,mid+1,r);
	addedge((u<<1|1)+m,u+m);
	return;
}
vector<int> aiq[N];
priority_queue<pii,vector<pii>,greater<pii>> pq;
queue<int> q;
void ddg(int x){
	if(x>m) minr[x]=N;
	for(auto y:to[x]){
		if(!minr[y]) ddg(y);
		minr[x]=min(minr[x],minr[y]);
	}
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	while(T--){
		cin>>n>>m;
		num=maxnum=-1;dep[1]=1;
		for(int i=1;i<=m;i++){
			cin>>s[i].x>>s[i].y>>s[i].l>>s[i].r;
			if(i<n) minr[i]=s[i].r;
			else minr[i]=s[i].r-1;
			if(i<n){
				e[s[i].x].push_back({s[i].y,i});
				e[s[i].y].push_back({s[i].x,i});
			}
		}
		dg(1);
		dg0(1);
		build(1,1,n-1);
		for(int i=n;i<=m;i++){
			int x=s[i].x,y=s[i].y;
			while(tp[x]!=tp[y]){
				if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
				iv(1,1,n-1,dfn[tp[x]],dfn[x],i);
				x=fa[tp[x]];
			}
			if(x==y) continue;
			if(dep[x]<dep[y]) swap(x,y);
			iv(1,1,n-1,dfn[y]+1,dfn[x],i);
		}
		for(int i=1;i<n;i++) ddg(i);
		for(int i=1;i<n;i++) aiq[s[i].l].push_back(i);
		bool flag=0;
		for(int val=1;val<=m;val++){
			for(auto it:aiq[val]) pq.push({minr[it],it});
			int x=0;
			if(!pq.empty()){
				x=pq.top().second;pq.pop();
				for(auto y:to[x]){
					if(!--rd[y]){
						if(y<=m){
							if(s[y].l<=val) pq.push({minr[y],y});
							else aiq[s[y].l].push_back(y);
						}
						else q.push(y);
					}
				}
			}
			while(!q.empty()){
				int x=q.front();q.pop();
				for(auto y:to[x]){
					if(!--rd[y]){
						if(y<=m){
							if(s[y].l<=val) pq.push({minr[y],y});
							else aiq[s[y].l].push_back(y);
						}
						else q.push(y);
					}
				}
			}
			if(x==0 || s[x].r<val){
				flag=1;
				break;
			}
			ans[x]=val;
		}
		if(flag==1) cout<<"NO\n";
		else {
			cout<<"YES\n";
			for(int i=1;i<=m;i++) cout<<ans[i]<<" ";
			cout<<"\n";
		}
		for(int i=1;i<=n;i++){
			e[i].clear();
			fa[i]=son[i]=tp[i]=0;
		}
		for(int i=1;i<=m;i++) aiq[i].clear();
		for(int i=1;i<=maxnum;i++){
			to[i].clear();
			rd[i]=minr[i]=0;
		}
		while(!q.empty()) q.pop();
		while(!pq.empty()) pq.pop();
	}
	return 0;
}
```
