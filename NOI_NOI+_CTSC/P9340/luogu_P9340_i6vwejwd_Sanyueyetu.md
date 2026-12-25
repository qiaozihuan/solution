大家怎么都用这么复杂的数据结构呀，机房大佬 AVENGER_M 对此表示不服。
### 分析
容易发现询问即为求给定点集到这个点集的最近公共祖先的链并包含的点数。考虑容斥，转化为求给定点集到根的链并包含的点数减去这个点集的最近公共祖先的深度。后者等于这个点集两两最近公共祖先深度的最小值，可以用 st 表求，考虑如何求前者。

考虑求每一个点对哪些询问有贡献。发现一个点对询问有贡献当且仅当询问的点集里有这个点子树里的点，因此可以使用 dsu on tree。建一个 set，每次访问到一个点 $u$ 时加入每一个轻儿子子树里的点 $v$ 对应的所有“景点”的位置 $pos$。记这个位置的前驱为 $l$，后继为 $r$，则 $pos$ 被所有左端点在 $[l+1,pos]$，右端点在 $[pos,r-1]$ 内的询问包含，即 $u$ 对它们有贡献。这样避免了算重复。对于重儿子，我们考虑直接让重儿子给询问加上它在这条重链上的祖先的贡献，这样就不会超时了。

询问时考虑扫描线，把询问按照左端点从大到小排序，动态的加入或删除每个点的贡献

时间复杂度 $O(n \log^2 n)$，细节见代码
### Code
```
#include<iostream>
#include<vector>
#include<set>
using namespace std;
#define lowbit(x) x&-x
int tree[100010];
int n,m,q,a[100010],a1,a2;
int siz[100010],son[100010];
int top[100010],dep[100010];
struct node{
	int nowl,nowr,cnt;
};
int ans[100010],f[100010];
vector<node>ad[100010],del[100010];
vector<pair<int,int>>v[100010];
vector<int>pos[100010],g[100010];
int L[100010],R[100010],id[100010],tot;
int st[100010][20],lg[100010];
set<int>s;
set<int>::iterator it;
void addbit(int x,int num){
	while(x<=m){
		tree[x]+=num;
		x+=lowbit(x);
	}
}
int querybit(int x){
	int res=0;
	while(x>0){
		res+=tree[x];
		x-=lowbit(x);
	}
	return res;
}
void dfs(int x,int fa){
	f[x]=fa;
	siz[x]=1;
	dep[x]=dep[fa]+1;
	L[x]=++tot;
	id[tot]=x;
	for(int y:g[x]){
		if(y==fa) continue;
		dfs(y,x);
		siz[x]+=siz[y];
		if(siz[y]>siz[son[x]]) son[x]=y;
	}
	R[x]=tot;
}
void dfs2(int x,int fa,int tp){
	top[x]=tp;
	if(son[x]) dfs2(son[x],x,tp);
	for(int y:g[x]){
		if(y==fa||y==son[x]) continue;
		dfs2(y,x,y);
	}
}
void add(int x,int num){
	int templ,tempr;
	for(int i=L[x];i<=R[x];i++){
		for(int j:pos[id[i]]){
			it=s.lower_bound(j);
			if(it==s.end()){
				tempr=m;
			}else{
				tempr=(*it)-1;
			}
			if(it==s.begin()) templ=1;
			else{
				it--;
				templ=(*it)+1;
			}
			del[templ-1].push_back({j,tempr,num});
			ad[j].push_back({j,tempr,num});
			s.insert(j);
		}
	}
}
void dsu(int x,int fa,bool keep){
	for(int y:g[x]){
		if(y==fa||y==son[x]) continue;
		dsu(y,x,0);
	}
	if(son[x]) dsu(son[x],x,1);
	int templ,tempr;
	for(int j:pos[x]){
		it=s.lower_bound(j);
		if(it==s.end()){
			tempr=m;
		}else{
			tempr=(*it)-1;
		}
		if(it==s.begin()) templ=1;
		else{
			it--;
			templ=(*it)+1;
		}
		if(!keep){
			del[templ-1].push_back({j,tempr,1});
			ad[j].push_back({j,tempr,1});
		}else{
			del[templ-1].push_back({j,tempr,dep[x]-dep[top[x]]+1});
			ad[j].push_back({j,tempr,dep[x]-dep[top[x]]+1});
		}
		s.insert(j);
	}
	for(int y:g[x]){
		if(y==fa||y==son[x]) continue;
		if(!keep) add(y,1);
		else add(y,dep[x]-dep[top[x]]+1);
	}
	if(!keep) s.clear();
}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		x=f[top[x]];
	}
	if(dep[x]<dep[y]) swap(x,y);
	return y;
}
void init(){
	for(int i=2;i<=m;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<m;i++){
		st[i][0]=dep[lca(a[i],a[i+1])];
	}
	for(int i=1;i<=lg[m];i++){
		for(int j=1;j<=m;j++){
			st[j][i]=min(st[j][i-1],st[j+(1<<(i-1))][i-1]);
		}
	}
}
int queryst(int x,int y){
	return min(st[x][lg[y-x+1]],st[y-(1<<lg[y-x+1])+1][lg[y-x+1]]);
}
signed main(){
	scanf("%d%d%d",&n,&m,&q);
	for(int i=1;i<n;i++){
		scanf("%d%d",&a1,&a2);
		g[a1].push_back(a2);
		g[a2].push_back(a1);
	}
	for(int i=1;i<=m;i++){
		scanf("%d",&a[i]);
		pos[a[i]].push_back(i);
	}
	for(int i=1;i<=q;i++){
		scanf("%d%d",&a1,&a2);
		v[a1].push_back({a2,i});
	}
	dfs(1,0);
	dfs2(1,0,1);
	dsu(1,0,1);
	init();
	for(int i=m;i>0;i--){
		for(auto j:del[i]){
			addbit(j.nowl,-j.cnt);
			addbit(j.nowr+1,j.cnt);
		}
		for(auto j:ad[i]){
			addbit(j.nowl,j.cnt);
			addbit(j.nowr+1,-j.cnt);
		}
		for(auto j:v[i]){
			if(j.first==i){
				ans[j.second]=1;
				continue;
			}
			ans[j.second]=querybit(j.first)-queryst(i,j.first-1)+1;
		}
	}
	for(int i=1;i<=q;i++){
		printf("%d\n",ans[i]);
	}
}
```
