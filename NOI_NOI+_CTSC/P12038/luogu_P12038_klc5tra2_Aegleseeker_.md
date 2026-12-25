取模最优化，没有什么好的入手点，考虑减小需要搜索的范围。

我们令重心为根，考虑连通块是否经过重心。若连通块不经过重心，则说明连通块必在其某一子树内。根据重心的性质，每棵子树的大小都 $\le \frac{n}{2}$。我们直接枚举重心的每棵子树，暴力枚举连通块。复杂度 $O(2^{\frac{n}{2}}\times n)$。

若连通块经过重心，考虑将重心的若干棵子树划分成两个集合，然后 meet-in-the-middle。我们希望这两个集合的子树大小之和的最大值最小。

通过细致的观察可以得出结论：可以划分成两个集合使得子树大小之和都 $\le\frac{2}{3}n$。证明是若重心度数 $\le 3$，则必有一子树大小 $\ge \frac{1}{3}n$，则另外两子树大小 $\frac{2}{3}n$，将 $\frac{1}{3}n$ 的子树作为一个集合，另外两子树划分成一个集合即可。若度数 $>3$，则子树大小最小和次小的两棵子树大小加起来一定 $\le \frac{n}{2}$，我们把这两棵子树缩起来，这样就归纳成了 $\operatorname{deg}-1$ 的情况。

按照上述构造可以构造出两个集合，我们分别暴力枚举两个集合中的连通块，然后贪心 $O(n)$ 匹配即可。复杂度 $O(2^{\frac{2}{3}n}n)$。

实现的时候有一些细节，比如如何简洁地枚举连通块。这里提供一种写法，dfs 的时候上传一个 `set`，代表「考虑 $u$ 子树内，强制选 $u$ 的连通块可以凑出哪些元素」。初始 `set` 里放入 $a_u$，每次儿子的 $v$ 上传后，我们将 $u$ 的 `set` 与 `v` 的进行暴力合并即可。同时注意上传之前对答案取 $\max$。具体可以参考我的实现。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=35;
int n,m,ans;
int a[N];
vector<int> g[N];
int root,sz[N],mx[N];
void dfsroot(int u,int fa){
	sz[u]=1,mx[u]=0;
	for(auto v:g[u]){
		if(v==fa){
			continue;
		}
		dfsroot(v,u);
		sz[u]+=sz[v];
		mx[u]=max(mx[u],sz[v]);
	}
	mx[u]=max(mx[u],n-sz[u]);
	if(mx[u]<mx[root]){
		root=u;
	}
}
vector<int> get(set<int> s){
	vector<int> res;
	for(auto x:s){
		res.push_back(x);
	}
	return res;
}
set<int> dfs(int u,int fa){
	set<int> s;
	s.insert(a[u]%m);
	for(auto v:g[u]){
		if(v==fa){
			continue;
		}
		set<int> t=dfs(v,u);
		vector<int> ss=get(s),tt=get(t);
		for(auto x:ss){
			for(auto y:tt){
				s.insert((x+y)%m);
			}
		}
	}
	ans=max(ans,*(--s.end()));
	return s;
}
void dfssz(int u,int fa){
	sz[u]=1;
	for(auto v:g[u]){
		if(v==fa){
			continue;
		}
		dfssz(v,u);
		sz[u]+=sz[v];
	}
}
struct node{
	int id,sz;
	bool operator <(const node &b)const{
		return sz<b.sz;
	}
};
int f[N],type[N];
int find(int x){
	if(f[x]!=x){
		f[x]=find(f[x]);
	}
	return f[x];
}
void split(){
	multiset<node> s;
	for(auto v:g[root]){
		s.insert(node{v,sz[v]});
	}
	for(int i=1;i<=n;i++){
		f[i]=i;
	}
	while(s.size()>3){
		auto x=s.begin(),y=(x++);
		int fx=find(x->id),fy=find(y->id);
		if(fx!=fy){
			f[fy]=fx;
		}
		s.erase(x),s.erase(y);
		s.insert(node{fx,x->sz+y->sz});
	}
	bool flag=0;
	for(auto x:s){
		if(!flag&&x.sz*3>=n){
			flag=1,type[x.id]=1;
		}else{
			type[x.id]=2;
		}
	}
	for(int i=1;i<=n;i++){
		type[i]=type[find(i)];
	}
}
set<int> type1,type2;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	for(int i=2;i<=n;i++){
		int x;
		cin>>x;
		g[x].push_back(i),g[i].push_back(x);
	}
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	mx[0]=0x3f3f3f3f,dfsroot(1,0);
	for(auto v:g[root]){
		dfs(v,root);
	}
	dfssz(root,0);
	split();
	type1.insert(0),type2.insert(0);
	for(auto v:g[root]){
		if(type[v]==1){
			set<int> t=dfs(v,root);
			vector<int> ss=get(type1),tt=get(t);
			for(auto x:ss){
				for(auto y:tt){
					type1.insert((x+y)%m);
				}
			}			
		}else{
			set<int> t=dfs(v,root);
			vector<int> ss=get(type2),tt=get(t);
			for(auto x:ss){
				for(auto y:tt){
					type2.insert((x+y)%m);
				}
			}				
		}
	}
	for(auto x:type2){
		int u=(x+a[root])%m;
		auto it=type1.lower_bound(m-u);
		if(it!=type1.begin()){
			ans=max(ans,(*(--it)+u)%m);
		}
		ans=max(ans,(*(--type1.end())+u)%m);
	}
	cout<<ans;
	return 0;
}
```
