显然有个结论：怪兽能被抓住，当且仅当这个森林里不存在一个点，使得它有 $\ge 3$ 个儿子的度数 $\ge 2$。

:::info[证明]

考虑没有上述结构的情况，那么就是一条链上附着一堆儿子节点的情况。  
于是我们可以从链的一端扫到另一端，遇到一个附着儿子节点的节点 $u$ 那么就每访问一个儿子节点之后立即访问 $u$。  
容易发现我们访问过的节点是不可能出现怪兽的。  
然而当有一个节点有 $3$ 个度数 $\ge 2$ 的儿子时，想要完全排除一条链至少需要 $2$ 次，此时怪兽可能会从一个子树溜到另一个子树；如果同时对这个节点严防死守，那么怪兽就可以跟你在一条链上反复横跳。

:::

然后发现一段区间不行那么包含它的区间都不行，于是考虑双指针维护每个点作为左端点可行的最右端点最大是多少。

接下来考虑直接维护每个点有多少个儿子的度数 $\ge 2$。那么显然，加入一个点会导致：

- 这个点会更新（周围有多少个点度数 $\ge 2$）；

- 这个点周围的点会更新（如果这个点度数 $\ge 2$）；

- 这个点周围原来度数为 $1$ 的点会引起它周围的点更新（显然它周围的点只有 $O(1)$ 个）。

删除一个点也类似。

这三个都可以暴力维护，因为每个点周围的点个数总和是 $O(n)$ 的。

由于需要记录下每个点加入了哪些点，所以需要按顺序加入方便插入删除，所以需要每个点排序。

全部一起计数排序可以做到 $O(m+n)$，当然也可以用快排 $O(m \log m)$ 也是能过的。

下面是我的代码，复杂度 $O(m \log m+n+q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
int n,m,q,nxt[N],cnt[N],dfn[N],dcnt,l,r,fa[N],num[N],cann;
bool vis[N];
vector<int>e[N];
list<int>e2[N];

inline void ad(int x){if(++num[x]==3)cann++;}
inline void de(int x){if(num[x]--==3)cann--;}

inline void add(int u){
	for(auto v:e[u])if(v>=l&&v<=r)e2[u].push_back(v),e2[v].push_front(u);
	if(e2[u].size()>1)for(auto v:e2[u])ad(v);
	for(auto v:e2[u]){
		if(e2[v].size()==2){
			for(auto x:e2[v])ad(x);
		}
		else if(e2[v].size()>2){
			ad(u);
		}
	}
}
inline void del(int u){
	if(e2[u].size()>1)for(auto v:e2[u])de(v);
	for(auto v:e2[u]){
		if(e2[v].size()==2){
			for(auto x:e2[v])de(x);
		}
		else if(e2[v].size()>2){
			de(u);
		}
	}
	for(auto v:e2[u])e2[v].pop_back();
	//add(1,dfn[u],dfn[u],-2145140,1,n);
}

int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	//freopen("test.txt","r",stdin);
	cin>>n>>m>>q;
	for(int i=1;i<=m;++i){
		int u,v;cin>>u>>v;
		e[u].push_back(v),e[v].push_back(u);
	}
	for(int i=1;i<=n;++i)sort(e[i].begin(),e[i].end());
	l=n,r=n;
	for(;l>=1;--l){
		add(l);
		while(cann){del(r),--r;}
		nxt[l]=r;
		//cerr<<'!'<<l<<' '<<r<<'\n';
	}
	for(int i=1;i<=q;++i){
		int l,r;cin>>l>>r;
		if(r<=nxt[l])cout<<"Yes\n";
		else cout<<"No\n";
		//if(i==77)cerr<<l<<' '<<r<<'\n';
	}
	return 0;
}
```
