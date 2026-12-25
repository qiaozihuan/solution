由于昨晚只睡了三个半小时，以下思路读起来你可能很想骂人，但总之是可以通过的。

### 题意简述

对于非负整数 $k$，我们递归地给出 $k-{}$三元图的定义。

- $k-{}$三元图是无向图。
- 对于 $k=0$，$k-{}$三元图 是一个仅包含 $1$ 个节点和 $0$ 条边的图。
- 对于 $k\gt 0$，$k-{}$三元图由三个 $(k-1)-{}$三元图组合而成。具体地说，在这三个 $(k-1)-{}$三元图中各选择一个节点，然后在这三个节点之间两两连边，得到的就是 $k-{}$三元图。

给定无向图 $G$，判断它是否是 $k-{}$三元图。

$1\le N\le 200\, 000$，$0\le M\le 300\, 000$，$1\le u,v\le N$。

### 解法

$0$ 级三元图是一个单点，$1$ 级三元图是一个三元环，$2$ 级三元图是三个三元环并且各任选一个点再连一个三元环。

我们可以得到合法图的充要条件：

- 连通
- 无自环
- 无重边
- **设该图是 $k$ 级图，则** $n = 3^k, m = (3^k - 1) \times 1.5$
- **该图一定可以唯一分解为 $m / 3$ 个互不共用边的三元环，每条边在且仅在一个三元环中，它们构成整个图**
- **对于一个 $k > 0$ 的 $k$ 级图，必须恰好存在一种方案，选出一个三元环，将其移除后，恰好剩下三个连通块，点数都是 $n / 3$，边数都是 $(m-3) / 3$，这三个连通块都是 $k-1$ 级图**

前四个判定是简单的。

第五个判定，考虑类似拓扑排序的方式，我们维护每个点的度数，当一个点的实际度数为 $2$ 时，理论上它应该在图的最外边，它在一个类似于“叶子”的三元环中。将连接的两点找出来，并确认两点确实存在边连接，就可以将其删去。

类似地用这种方式不断处理，如果过程中没有出现任何问题，就获得了所有三元环，可以进入第六个判断。

合法的图不会判错，外侧“叶子”三元环总是存在：如果不存在，每个点的度数至少是 $4$，而总共度数 $2m$ 甚至小于 $3n$（每个点会在若干个三元环中，一个三元环贡献两个边，所以度数至少是 $4$，不是 $3$。但即使用 $3$ 也能得到这个结论）。

```cpp
void fation(){
	for(int i=1;i<=n;i++){
		d[i]=e[i].size();
		if(d[i]==2)q.push(i);
	}
	while(q.size()){
		int p=q.front();
//		//cerr<<p<<' ';
		q.pop();
		if(d[p]==0)continue;
		if(d[p]==1){
			ans=0;
			return ;
		}
		if(d[p]>2){
			ans=0;
			return ;
		}
		int eds=0,x=0,y=0,z=0,u=0,v=0;
		for(auto j:e[p]){
			if(!used[j.second]){
				if(eds==0){
					x=j.second;
					u=j.first;
					eds++;
				}
				else if(eds==1){
					y=j.second;
					v=j.first;
					eds++;
				}
				else{
					ans=0;
					return ;
				}
			}
		}
		if(eds!=2){
			ans=0;
			return ;
		}
		z=finder({u,v});
		if(z==-1){
			ans=0;
			return ;
		}
		if(used[z]){
			ans=0;
			return ;
		}
		used[x]=used[y]=used[z]=1;
		d[p]-=2;
		d[u]-=2;if(d[u]==2)q.push(u);
		d[v]-=2;if(d[v]==2)q.push(v);
		ring[++cnt]={p,u,v};
//		//cerr<<p<<' '<<u<<' '<<v<<'\n';
	}
	if(cnt!=m/3){
		ans=0;
		return ;
	}
}
```

第六个判定只需要找出能把图分成三个对应大小的三元环，并且分解向下递归判定即可。按理来说我们需要枚举每个三元环去判定是否合法，但在原图删三元环并获取每个连通分量的信息是困难的。

**考虑把三元环拍到序列上扫描线**，位置 $i$ 表示只删除第 $i$ 个三元环的连通性情况，在其他位置时这个三元环都存在。我们相当于要给 $[1,i-1]$ 和 $[i+1,n]$ 两段区间加边，并在每一处检查连通性是否真的符合我们的要求（连通块数量是不是 $3$，大小是 $n/3$ 的连通块数量是不是 $3$）。

**还要维护连通块大小这种东西，自然想到并查集，区间加一个边就用线段树分治 + 可撤销并查集处理就可以了**。

**这是人类能想出的思路吗？我不确定**。

剩余维护细节可以看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls (p<<1)
#define rs ((p<<1)|1)
#define mid ((pl+pr)>>1)
typedef pair<int,int> pii;
const int N=12;
int t,n,m,k,ans,cnt,pwn[30],pwm[30],d[1500010],fa[1500010],siz[1500010],comp,target,yescomp;
vector<pair<int,int> > e[1500010];
pii es[1500010];
struct node{
	int x,y,z;
};
node ring[1500010];
bitset<1500010> vis,used;
void init(){
	pwn[0]=1,pwm[0]=0;
	for(int i=1;i<=N;i++){
		pwn[i]=pwn[i-1]*3;
		pwm[i]=pwm[i-1]*3+3;
	}
}
void get_k(){
	k=-1;
	for(int i=0;i<=N;i++){
		if(pwn[i]==n&&pwm[i]==m)k=i;
	}
}
void dfs(int x){
	vis[x]=1;
	for(auto i:e[x])if(!vis[i.first])dfs(i.first);
}
int finder(pii x){
	if(x.first>x.second)swap(x.first,x.second);
	int pos=lower_bound(es+1,es+m+1,x)-es;
	if(pos<=m&&es[pos]==x)return pos;
	return -1;
}
queue<int> q;
void fation(){
	for(int i=1;i<=n;i++){
		d[i]=e[i].size();
		if(d[i]==2)q.push(i);
	}
	while(q.size()){
		int p=q.front();
//		//cerr<<p<<' ';
		q.pop();
		if(d[p]==0)continue;
		if(d[p]==1){
			ans=0;
			return ;
		}
		if(d[p]>2){
			ans=0;
			return ;
		}
		int eds=0,x=0,y=0,z=0,u=0,v=0;
		for(auto j:e[p]){
			if(!used[j.second]){
				if(eds==0){
					x=j.second;
					u=j.first;
					eds++;
				}
				else if(eds==1){
					y=j.second;
					v=j.first;
					eds++;
				}
				else{
					ans=0;
					return ;
				}
			}
		}
		if(eds!=2){
			ans=0;
			return ;
		}
		z=finder({u,v});
		if(z==-1){
			ans=0;
			return ;
		}
		if(used[z]){
			ans=0;
			return ;
		}
		used[x]=used[y]=used[z]=1;
		d[p]-=2;
		d[u]-=2;if(d[u]==2)q.push(u);
		d[v]-=2;if(d[v]==2)q.push(v);
		ring[++cnt]={p,u,v};
//		//cerr<<p<<' '<<u<<' '<<v<<'\n';
	}
	if(cnt!=m/3){
		ans=0;
		return ;
	}
}
vector<int> stk,candidate;
int gtf(int x){
	return fa[x]==x?x:gtf(fa[x]);
}
bool merge(int x,int y){
	x=gtf(x);
	y=gtf(y);
	if(x==y)return 0;
	if(siz[x]>siz[y])swap(x,y);
	fa[x]=y;
	comp--;
	if(siz[x]==target)yescomp--;
	if(siz[y]==target)yescomp--;
	siz[y]+=siz[x];
	if(siz[y]==target)yescomp++;
	stk.push_back(x);
	return 1;
}
void del(int ops){
	while(ops--){
		int x=stk.back();
		comp++;
		if(siz[fa[x]]==target)yescomp--;
		siz[fa[x]]-=siz[x];
		if(siz[x]==target)yescomp++;
		if(siz[fa[x]]==target)yescomp++;
		fa[x]=x;
		stk.pop_back();
	}
}
vector<node> opers[2000050];
void add(int p,int pl,int pr,int l,int r,node& w){
	if(l<=pl&&pr<=r){
		opers[p].push_back(w);
		return ;
	}
	if(r>=pl&&l<=mid)add(ls,pl,mid,l,r,w);
	if(r>=mid+1&&l<=pr)add(rs,mid+1,pr,l,r,w);
}
void cute(int p,int pl,int pr){
	int okcnt=0;
	for(auto i:opers[p]){
		okcnt+=merge(i.x,i.y);
		okcnt+=merge(i.x,i.z);
	}
	if(pl==pr){
		if(comp==3&&yescomp==3){
			candidate.push_back(pl);
		}
	}
	else{
		cute(ls,pl,mid);
		cute(rs,mid+1,pr);
	}
	del(okcnt);
	opers[p].clear();
}
unordered_map<int,int> ump;
void solve(int layer,int l,int r){
	if(!ans)return ;
	if(layer==1)return ;
//	for(int i=l;i<=r;i++){
//		fa[ring[i].x]=ring[i].x;siz[ring[i].x]=1;
//		fa[ring[i].y]=ring[i].y;siz[ring[i].y]=1;
//		fa[ring[i].z]=ring[i].z;siz[ring[i].z]=1;
//	}
	target=pwn[layer-1];
	yescomp=0;
	comp=pwn[layer];
	candidate.clear();
	for(int i=l;i<=r;i++){
		if(i>l)add(1,l,r,l,i-1,ring[i]);
		if(i<r)add(1,l,r,i+1,r,ring[i]);
	}
	cute(1,l,r);
	if(candidate.size()!=1){
		ans=0;
		return ;
	}
	int x=candidate[0];
	swap(ring[x],ring[r]);
	for(int i=l;i<r;i++)merge(ring[i].x,ring[i].y),merge(ring[i].x,ring[i].z);
	vector<node> idx[3];
	ump.clear();
	for(int i=l;i<r;i++){
		int _=gtf(ring[i].x);
		if(!ump.count(_)){
			int w=ump.size();
			ump[_]=w;
		}
		if(ump.size()>3){
			ans=0;
			return ;
		}
		idx[ump[_]].push_back(ring[i]);
	}
	del(stk.size());
	if(ump.size()!=3){
		ans=0;
		return ;
	}
	int len=(r-l)/3,ptr=l;
	for(int i=0;i<3;i++){
		if(idx[i].size()!=len){
			ans=0;
			return ;
		}
		for(node j:idx[i]){
			ring[ptr]=j;
			ptr++;
		}
	}
	solve(layer-1,l,l+len-1);
	solve(layer-1,l+len,l+len+len-1);
	solve(layer-1,l+len+len,l+len+len+len-1);
}
void clear(){
	/*
	 const int N=12;
	int t,n,m,k,ans,cnt,pwn[30],pwm[30],d[1500010],fa[1500010],siz[1500010],comp,target,yescomp;
	vector<pair<int,int> > e[1500010];
	pii es[1500010];
	struct node{
		int x,y,z;
	};
	node ring[1500010];
	bitset<1500010> vis,used;
	queue<int> q;
	vector<int> stk,candidate;
	vector<node> opers[1500050];
	unordered_map<int,int> ump;
	*/
	k=ans=cnt=comp=target=yescomp=0;
	for(int i=0;i<=max(n,m)+3;i++){
		d[i]=fa[i]=siz[i]=0;
		e[i].clear();
		es[i]={0,0};
		ring[i]={0,0,0};
		vis[i]=used[i]=0;
	}
	for(int i=0;i<=m/3*4+3;i++)opers[i].clear();
	stk.clear();
	candidate.clear();
	ump.clear();
	while(q.size()){
		q.pop();
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin/*code by @ctzm*/.tie(0);
//	freopen("croatian.in","r",stdin);
//	freopen("croatian.out","w",stdout);
	init();
	// cin>>t;
    t=1;
	while(t--){
		cin>>n>>m;
		ans=1;
		for(int i=1;i<=m;i++){
			int u,v;
			cin>>u>>v;
			if(u>v)swap(u,v);
			es[i]={u,v};
			if(u==v)ans=0;
		}
		get_k();
		if(k==-1)ans=0;
		if(ans){
			//cerr<<"ok1";
			if(k){
				//cerr<<"ok1";
				sort(es+1,es+m+1);
				for(int i=2;i<=m;i++)if(es[i].first==es[i-1].first&&es[i].second==es[i-1].second){
					ans=0;
					break;
				}
				if(ans){
					//cerr<<"ok1";
					for(int i=1;i<=m;i++){
						e[es[i].first].push_back({es[i].second,i});
						e[es[i].second].push_back({es[i].first,i});
					}
					dfs(1);
					for(int i=1;i<=n;i++)if(!vis[i]||(e[i].size()<=1)||(e[i].size()&1)){
						ans=0;
						break;
					}
					if(ans){
						//cerr<<"ok1";
						fation();
						if(ans){
							//cerr<<"ok1";
							for(int i=1;i<=n;i++)fa[i]=i,siz[i]=1;
							solve(k,1,cnt);
						}
					}
				}
			}
		}
		cout<<(ans?"da":"ne")<<'\n';
		clear();
	}
	return 0;
}
```
