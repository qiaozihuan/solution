[My Blog](nyac.cl)

记录一下，练习树上启发式合并的好题。

看到前三个条件，很容易想到枚举节点 $u$，计算 $u$ 作为两个节点 $x,y$ 的 lca 时的贡献，也就是需要 $x,y$ 分别在 $u$ 的两个不同子树内。

翻译一下后两个条件，$x,y$ 的路径长度 $\le k$ 也就是 $dep_x + dep_y - 2\times dep_u \le k$。因为我们想固定 $x$ 枚举 $y$，于是我们把公式变形为 $dep_y\le k + 2\times dep_u - dep_x$，同样的，另一个条件为 $v_y=2\times v_u-v_x$。发现第二个条件是固定的，也就是我们要找的 $y$ 的权值是固定的，而 $y$ 的深度是一个区间，于是对每个权值单独开一棵线段树，记录每个深度的点有多少个，这样我们只需要单点修改和求区间和。

如果每次暴力枚举 $u$ 的子树后遍历，统计完加入线段树中，总复杂度应该是 $O(n^2 \log n)$ 的。但是我们可以采用树上启发式合并，先分别处理轻儿子和重儿子子树内的贡献，对于轻儿子，处理完后把信息从线段树中删除，对于重儿子，处理完后信息保留，再按顺序处理当前节点的贡献。这样每个点最多重复加入 $O(\log n)$ 次，总复杂度就压缩到了 $O(n \log n)$。更多细节，看代码注释应当能理解。

```cpp
#include<iostream>
#include<vector>
#define ls(x) tr[x].ls
#define rs(x) tr[x].rs
#define mid ((l+r)>>1)
using namespace std;
const int N=1e5+10;
int n,k,tot,rt[N],val[N],son[N],siz[N],dep[N];
long long ans;
vector<int> to[N];
struct Node{int cnt,ls,rs;}tr[40000010];
void change(int &u,int l,int r,int U,int k){
	if(!u) u=++tot;
	if(l==r){
		tr[u].cnt+=k;
		return;
	}
	if(U<=mid) change(ls(u),l,mid,U,k);
	else change(rs(u),mid+1,r,U,k);
	tr[u].cnt=tr[ls(u)].cnt+tr[rs(u)].cnt;
}
int query(int u,int l,int r,int L,int R){
	if(!u) return 0;
	if(L<=l&&r<=R) return tr[u].cnt;
	int res=0;
	if(L<=mid) res+=query(ls(u),l,mid,L,R);
	if(R>mid) res+=query(rs(u),mid+1,r,L,R);
	return res;
}
void dfs1(int u){
	siz[u]=1;
	for(auto v:to[u]){
		dep[v]=dep[u]+1;
		dfs1(v);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
}
void work(int u,int f){
    //统计答案
	int vall=2*val[f]-val[u];
	int key=min(n,k+2*dep[f]-dep[u]);
	if(key>0&&vall>=0&&vall<=n)
        //有序，统计两遍
		ans+=2*query(rt[vall],1,n,1,key);
    //遍历子树内所有点
	for(auto v:to[u]) work(v,f);
}
void update(int u,int op){
    //遍历子树内所有点，删掉
	change(rt[val[u]],1,n,dep[u],op);
	for(auto v:to[u]) update(v,op);
}
void dfs2(int u,bool op){
	for(auto v:to[u]){
		if(v==son[u]) continue;
		dfs2(v,0);
	}
	if(son[u])dfs2(son[u],1);
    //1:重儿子，不需要删 0:轻儿子，需要删
	for(auto v:to[u]){
		if(v==son[u]) continue;
        //重儿子已经加入，遍历轻儿子，和线段树中已有的点匹配
		work(v,u);
		update(v,1);//加入线段树
	} 
	change(rt[val[u]],1,n,dep[u],1);//加入u
	if(!op) update(u,-1);//u是轻儿子，需要删掉
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>val[i];
	for(int i=2,x;i<=n;i++){
		cin>>x;
		to[x].push_back(i);
	}
	dep[1]=1;
	dfs1(1);dfs2(1,1);
	cout<<ans;
	return 0;
}
```
