# 思路

先给个结论：在无向图中的 DFS 树中，所有非树边都是返祖边。

::::info[结论中的概念看不懂？]
- DFS 树：可以简单理解为在对图进行 DFS 时，走过的点和边构成的树。
- 非树边：DFS 树上的边叫树边，除开树边的所有边自然就是非树边。
- 返祖边：可以简单理解为从子孙到祖先（不一定是直接的父亲）的边。
::::

证明很简单。思考在对无向图进行 DFS 时，哪些点会被我们跳过，即连接哪些点的边是非树边。容易看出，只有已经被访问过的点会被我们跳过。而这些点一定是当前节点的祖先（不然就会被 DFS），因此得出上面的结论。

然后进一步思考，因为所有非树边都是返祖边，所以对于 DFS 树中的某个节点，它的任意两棵子树中的所有点，都不存在互相连接的边。这是理解本题的关键，请仔细品味。

因此，根据题意，我们可以从某一点开始 DFS：
- 将当前的点加入鼹鼠妈妈的路径。
- 对于当前点的所有子树：
    - 从小到大排序
    - 对于所有子树（除最后一棵），哪个鼹鼠孩子分配的洞室少就分配给谁。
    - 对于最后一棵子树，如果分配给某个鼹鼠孩子恰好可行就分配给它，否则就得进入这个子树继续 DFS。

到此，这道题我们已经成功了一大半，但还有一些细节需要实现。
- 我们需要提前进行一轮 DFS，预处理出 DFS 树以及以每个节点为根的子树的大小。
- 在分配子树的过程中，我们只需要在子树的根上打好标记即可。
- 因为我们可以最后再进行一轮 DFS 传递标记。

这样，我们才算成功做出了本题。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10;

int n,m;
vector<int> g[N];

int sz[N],mk[N];
vector<int> dfs_tree[N],path;

void Add(int x,int y){
	g[x].push_back(y);
	g[y].push_back(x);
}

void Dfs1(int x,int fa){
	sz[x]=1;
	for(auto& y:g[x]){
		if(y==fa||sz[y]!=0) continue;
		dfs_tree[x].push_back(y);
		Dfs1(y,x);
		sz[x]+=sz[y];
	}
}

bool Cmp(int x,int y){
	return sz[x]<sz[y];
}

void Dfs2(int x,int sz_a,int sz_b){
	path.push_back(x); mk[x]=3;
	sort(dfs_tree[x].begin(),dfs_tree[x].end(),Cmp);
	int cnt=dfs_tree[x].size();
	if(cnt==0) return;
	for(int i=0;i<cnt-1;++i){
		int y=dfs_tree[x][i];
		if(sz_a<=sz_b){
			sz_a+=sz[y];
			mk[y]=1;
		}else{
			sz_b+=sz[y];
			mk[y]=2;
		}
	}
	int lst=dfs_tree[x].back();
	if(sz_a<=sz_b&&sz_a+sz[lst]==sz_b) mk[lst]=1;
	else if(sz_b<=sz_a&&sz_b+sz[lst]==sz_a) mk[lst]=2;
	else Dfs2(lst,sz_a,sz_b);
}

void Dfs3(int x){
	for(auto& y:dfs_tree[x]){
		if(!mk[y]) mk[y]=mk[x];
		Dfs3(y);
	}
}

void Solve(){
	Dfs1(1,0);
	Dfs2(1,0,0);
	Dfs3(1);
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);

	cin>>n>>m;
	for(int i=1;i<=m;++i){
		int x,y; cin>>x>>y;
		Add(x,y);
	}

	Solve();

	int p=path.size(),s=(n-p)/2; cout<<p<<" "<<s<<"\n";
	for(auto& x:path) cout<<x<<" ";
	cout<<"\n";
	for(int i=1;i<=n;++i){
		if(mk[i]==1){
			cout<<i<<" ";
		}
	}
	cout<<"\n";
	for(int i=1;i<=n;++i){
		if(mk[i]==2){
			cout<<i<<" ";
		}
	}
	cout<<"\n";

	return 0;
}

```
