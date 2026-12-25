首先由于要连通所有发电机，考虑最小生成树。注意到每次将 $[L,R]$ 的发电机接入岸边时，相当于将 $[L,R]$ 的点都缩在了一起，也可以看作在它们之间都连上权值为 $0$ 的边，再重新求最小生成树。

（不妨设 $k=R-L+1$）

先从简单想起，当 $R=L+1$ 即 $k=2$ 时，在 $L$ 与 $R$ 之间连上 $0$ 的边，那么最小生成树随之发生改变，根据贪心，$L$ 到 $R$ 简单路径上边权最大的边会被删去。

接下来，看到“最小生成树”“边权最大”，不难想到 Kruskal 重构树，尝试建出 Kruskal 重构树。那么根据其性质，$L$ 到 $R$ 简单路径上边权最大的边是重构树上两者 $\operatorname {lca}$ 的权值。拓展开来，当 $k>2$ 时，我们要删去的边其实是 $L$ 到 $R$ 在重构树上两两的 $\operatorname {lca}$ 中权值前 $k-1$ 大的（贪心），而“两两”看起来有点复杂，根据 Kruskal 的性质，这 $k$ 个点一共会被合并 $k-1$ 次，所以也只会有 $k-1$ 个不同的两两 $\operatorname {lca}$。至此，我们将问题转化为：每次给出 $[L,R]$，在 Kruskal 重构树上找出它们的 $k-1$ 两两 $\operatorname {lca}$，并用原最小生成树的总边权减去这些 $\operatorname {lca}$ 的权值得到答案。

然后考虑如何快速算出两两 $\operatorname {lca}$ 的权值和，发现硬求不太有前途，故换个角度思考：每个 $\operatorname {lca}$ 对哪些询问有贡献。

慢慢来分析：

首先，由于重构树每个点要么是叶子结点，要么有两个儿子。所以只有两点分居左右子树才能得到对应的 $\operatorname {lca}$。

于是不妨设左子树有叶子结点 $lx$ 属于左子树，有叶子结点 $rx$ 属于右子树，以及有 $lx<rx$，那么一个询问 $[L,R]$ 如果包含 $[lx,rx]$，就能获得 $\operatorname {lca}$ 的权值贡献。

根据这个，我们初步有了一个想法，对于每个 $\operatorname {lca}$ 暴力求出所有贡献对 $(lx,rx)$，然后套路性地将这些贡献对转化为二维平面上的点 $(lx,rx)$，同样地，也将每个询问 $(L,R)$ 也转化为二维平面上的点 $(L,R)$，于是发现每个贡献点会对左上角矩阵的询问点有贡献，但是属于同一个 $\operatorname {lca}$ 的贡献矩阵需要取并。这样的话，我们可以用扫描线从右往左扫，同时维护每个 $\operatorname {lca}$ 贡献矩阵的最低位置，配合树状数组求解。

这个想法正确性很显然，但时间复杂度不可接受，因为这样求出的贡献对是 $O(n^2)$ 级别的。故考虑优化。

注意到其实一个 $\operatorname {lca}$ 中的贡献对有很多是冗余的，比如说对于一个左子树中的 $lx$，其实只用求出右子树中所有 $rx$ 和它相差最小的两个即可。这很好理解。所以说一个 $\operatorname {lca}$ 的贡献对数量取决于它左/右子树叶子结点的数量。考虑用 set 在树上做启发式合并来维护子树中叶子结点的集合。每次将小集合合并到大集合中，同时在 set 中二分以计算贡献对。

这样的话，由于启发式合并每个元素每次合并到新集合时，所在集合大小至少变成原来的 $2$ 倍，可以证明贡献对数量是 $O(n \log n)$ 级别的，启发式合并时间复杂度是 $O(n \log^2 n)$ 级别的。综上，总时间复杂度 $O(m \log m+n \log^2 n)$。

注意：不要在每个节点都开一个 set，可以利用 $n$ 个叶子结点的 set 以减少空间，降低时间，设计一个 $tag$ 表示当前节点的 set 用的是哪个叶子结点的 set 即可。

---
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef pair<int,int> pii;
const int N=1e5,M=1e5,Q=2e5;
int n,m,q;
int tot,sum;
int fa[(N<<1)+5],lson[(N<<1)+5],rson[(N<<1)+5],val[(N<<1)+5],tag[(N<<1)+5];
int minn[2*N+5],tr[N+5];
int ans[Q+5];
set<int> s[N+5];
vector<pii> v[N+5],ask[N+5];
struct Node{
	int u,v,w;
}E[M+5];
bool cmp(Node x,Node y){
	return x.w<y.w;
}
int find(int x){
	return fa[x]==x?x:fa[x]=find(fa[x]);
}
void Kruskal(){
	sort(E+1,E+1+m,cmp);
	for(int i=1;i<=n+n-1;++i)
		fa[i]=i;
	tot=n;
	for(int i=1;i<=m;++i){
		int f1=find(E[i].u),f2=find(E[i].v);
		if(f1!=f2){
			++tot;
			lson[tot]=f1,rson[tot]=f2,val[tot]=E[i].w;
			sum+=E[i].w;
			fa[f1]=tot,fa[f2]=tot;
		}
	}
}
void dfs(int now){
	if(now<=n){
		s[now].insert(now);
		tag[now]=now;
		return ;
	}
	dfs(lson[now]);
	dfs(rson[now]);
	int ls=tag[lson[now]],rs=tag[rson[now]];
	if(s[ls].size()>s[rs].size())
		swap(ls,rs);
	for(set<int>::iterator it=s[ls].begin();it!=s[ls].end();it++){
		auto pos=s[rs].lower_bound(*it);
		if(pos!=s[rs].end())
			v[*it].emplace_back(make_pair(*pos,now));
		if(pos!=s[rs].begin()){
			--pos;
			v[*pos].emplace_back(make_pair(*it,now)); 
		}
	}
	for(auto i:s[ls])
		s[rs].insert(i);
	tag[now]=rs;
}
int lowbit(int x){
	return x&(-x);
}
void tr_add(int pos,int val){
	while(pos<=n){
		tr[pos]+=val;
		pos+=lowbit(pos);
	}
}
int tr_query(int pos){
	int res=0;
	while(pos){
		res+=tr[pos];
		pos-=lowbit(pos);
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;++i){
		cin>>E[i].u>>E[i].v>>E[i].w;
		if(E[i].u>E[i].v)
			swap(E[i].u,E[i].v);
		++E[i].u,++E[i].v;
	}
	Kruskal();
	dfs(tot);
	for(int i=1;i<=q;++i){
		int l,r;
		cin>>l>>r;
		++l,++r;
		ask[l].emplace_back(make_pair(r,i));
	}
	for(int i=n;i<=n+n-1;++i)
		minn[i]=n+1;
	for(int l=n;l>=1;--l){
		for(pii j:v[l]){
			int r=j.first,id=j.second;
			if(r>=minn[id])
				continue;
			tr_add(r,val[id]);
			tr_add(minn[id],-val[id]);
			minn[id]=r;
		}
		for(pii j:ask[l])
			ans[j.second]+=tr_query(j.first);
	}
	for(int i=1;i<=q;++i)
		cout<<sum-ans[i]<<'\n';	
	return 0;
}
```
