发现 Trink 变换就是把一棵树变为其左儿子右兄弟表示法。

根据这个树表示法的性质不难得到：在原树上以 $u$ 为根的子树的 ``dfn`` 序除去 $u$ 和在新树上 $u$ 左儿子的 ``dfn`` 序相同。

根据这个性质，我们不难得到最终形成的链的形态：就是原树的 ``dfn`` 序。

考虑每个节点的父亲，当它们都变为这个节点 ``dfn`` 序上的前一个数的时刻，就是树变成链的最早时刻。

这启发我们考虑每个节点的父亲在操作后依次变成了什么。观察样例，我们发现节点 $u$ 的父亲会依次变成 $u$ 左兄弟子树的 ``dfn`` 序。下面我们证明这个结论。

> 考虑归纳证明。首先，第一次操作时 $u$ 的父亲变成了 $u$ 的左兄弟 $x$，而这次操作后 $x$ 的左儿子的子树的 ``dfn`` 序又恰好变成了原来 $x$ 子树的 ``dfn`` 序除去 ``x``。这个条件与初始的情况相似，符合归纳假设，因此得证。

所以，答案即为：

- 枚举每个节点 $u$，如果 $u$ 不是 $u$ 父亲最靠左的儿子，则将答案和 $u$ 的左兄弟的子树大小取 $\max$。

我们考虑怎样的子树可以对答案产生贡献，发现只有这棵树右链的儿子可以。只需要维护这些节点的子树大小。

具体地：

- 如果当前加入的节点是右链上的点，则将这个节点的左兄弟子树删掉，可以通过一次 dfs 算出这个子树的大小并更新答案。

- 否则，找到这个节点在哪个"右链的儿子"的子树中，更新这个子树的大小和答案。

第二种情况可以使用并查集维护。总复杂度 $O(n\alpha(n))$。

```c++
const int maxn=1e6+5;
 
int n,fa[maxn],mx;
 
vector<int> v[maxn];
 
struct DSU{
	int fa[maxn],siz[maxn];
	void init(int n){rep(i,1,n) fa[i]=i,siz[i]=1;}
	int find_root(int x){return x==fa[x]?x:fa[x]=find_root(fa[x]);}
	void merge(int x,int y){
		x=find_root(x),y=find_root(y);
		if(x!=y) siz[x]+=siz[y],fa[y]=x;
		ckmax(mx,siz[x]);
	}
}dsu;
 
bool flag[maxn];
 
void dfs(int u,int rt){
	flag[u]=1,dsu.merge(rt,u);
	for(auto i:v[u]) dfs(i,rt);
	v[u].clear();
}
 
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	n++;
	dsu.init(n);
	rep(i,2,n){
		cin>>fa[i];
		if(flag[fa[i]]) flag[i]=1,dsu.merge(fa[i],i);
		else{
			v[fa[i]].pb(i);
			if(v[fa[i]].size()!=1u){
				int x=v[fa[i]].end()[-2];
				dfs(x,x);
			}
		}
		cout<<mx<<endl;
	}
}
```
