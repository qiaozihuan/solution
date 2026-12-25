貌似是典题，只是这题的 trick 我一个都不知道就是了。

先考虑这么一个问题：给你一个可重集，支持动态加删元素，全局加减 $1$，查询全局异或和。

这个问题可以用 $01$ Trie 解决，与普通的 $01$ Trie 不同，我们从**低位往高位**插入一个数，这样的 Trie 失去了 BST 的性质，但可以快速处理全局减一的操作；与普通 Trie 一样，可以用两个儿子的信息合并出当前节点子树中有几个数，子树的异或和是多少。

以全局加 $1$ 为例：对于一个数的二进制，找到第一个 $0$ 出现的位置，将这个 $0$ 变成 $1$，这之后的 $1$ 全变成 $0$ 即可。对于一个 Trie 上的数，从根往下去找这个数的叶子，如果要走 $0$ 边，就翻转当前点的左右儿子，然后走 $1$ 边（此时的叶子节点在这条边下），如果要走 $1$ 边，翻转左右儿子，终止；此时就完成了一个数在 Trie 树上的形态改变，考虑全局，就是从根开始，翻转左右儿子，走 $1$ 边，重复直到走到空节点，在递归的过程中 pushup 更新信息，类似的 trick 在 P6623 出现过。

回到本题，这个全局的贡献形式非常难缠，因为是求和形式考虑拆开，设 $x$ 节点的祖先从下往上依次是 $p_1=x,p_2,\dots,p_k=r$，节点 $u$ 子树点集为 $S_u$，则贡献可以写成：

$$s_x=\left(\sum_{y\in S_{p_1}}f(y+d_{p_1})\right)+\left(\sum_{i=2}^{k}\sum_{y\in \left(\complement_{S_{p_i}}S_{p_{i-1}}\right)} f(y+d_{p_i})\right)$$

考虑小学容斥，把补集差分掉，则有

$$s_x=\left(\sum_{i=1}^k\sum_{y\in S_{p_1}}f(y+d_{p_i})-f(y+d_{p_{i+1}})\right)+\left(\sum_{y\in S_r}f(y+d_r)\right)$$

注意到 $d_{p_i}=d_{p_{i-1}}+1$，实际上只需要快速求出 $\sum_{y\in S_{x}}f(y+d_x)$ 和 $\sum_{y\in S_{x}}f(y+d_x-1)$，然后做一个树上前缀和就行。

考虑把子树内的信息合并到当前点的信息，每次合并子树内的 $f(y+d)$ 要变成 $f(y+d-1)$，用 01 Trie 即可方便的维护这个东西，借助上面的技巧即可实现。

时间复杂度 $O(Tn\log V)$，五秒跑了快四秒，很难想到如何用双 $\log$ 卡过去的。

::::info[Code]
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
using namespace std;
const int N=1e7+10;
typedef long long ll;
int ch[N][2],idx,mod,res[N],A[2][21];
ll w[N],ans;
#define ls ch[p][0]
#define rs ch[p][1]
int New(){
	++idx;
	ch[idx][0]=ch[idx][1]=w[idx]=0;
	return idx;
}
void pushup(int p,int d){
	w[p]=0;
	if(ls)w[p]=(w[p]+w[ls]*A[0][d]%mod)%mod;
	if(rs)w[p]=(w[p]+w[rs]*A[1][d]%mod)%mod;
	return;
}
void insert(int &p,int v,int d){
	if(!p)p=New();
	if(d>20)return w[p]++,void();
	insert(ch[p][v&1],v>>1,d+1);
	pushup(p,d);return;
}
void del(int p,int d){
	swap(ls,rs);
	if(rs)del(rs,d+1);
	pushup(p,d);return;
}
int merge(int p,int q,int d){
	if(!p||!q)return p+q;
	w[p]=(w[p]+w[q])%mod;
	ls=merge(ls,ch[q][0],d+1);
	rs=merge(rs,ch[q][1],d+1);
	return p;
}
#undef ls
#undef rs
int n,T,rot,rt[N];
vector<int>G[N];
void clear(){
	idx=0;
	for(int i=1;i<=n;i++)rt[i]=res[i]=0;
}
void add(int x,int y){
	G[x].push_back(y); 
}
void dfs(int x,int fa,int dep){
	for(auto y:G[x]){
		if(y==fa)continue;
		dfs(y,x,dep+1);
		rt[x]=merge(rt[x],rt[y],0);
	}
	insert(rt[x],x+dep,0);
	if(x==rot){
		res[x]=w[rt[x]];
	}else{
		res[x]=w[rt[x]];
		del(rt[x],0);
		res[x]=(res[x]-w[rt[x]]+mod)%mod;
	}
	return;
}
void DFS(int x,int fa){
	res[x]=(res[x]+res[fa])%mod;
	for(auto y:G[x]){
		if(y==fa)continue;
		DFS(y,x);
	}
}
int main(){
	scanf("%d",&n);
	for(int i=1,u,v;i<n;i++){
		scanf("%d %d",&u,&v);
		add(u,v),add(v,u);
	}
	scanf("%d",&T);
	while(T--){
		scanf("%d %d",&rot,&mod);
		for(int i=0;i<=20;i++)scanf("%d",&A[0][i]);
		for(int i=0;i<=20;i++)scanf("%d",&A[1][i]);
		dfs(rot,0,1),DFS(rot,0),ans=0;
		for(int i=1;i<=n;i++){
			ans^=(1ll*i*res[i]);
		}
		printf("%lld\n",ans);
		clear();
	}
	return 0;
} 
```

::::

如有错误，请指出。
