### Preface  
比较引人入胜的题，不是很明白为什么题解区直接都能反应到是 kruskal 重构树，感觉不是很自然。  
### Problem  

为了丰富自己的数学知识，Bessie 选修了一门图论课程，她发现她被下面的问题困住了，请帮帮她！

给出一张连通的无向图，包含编号为 $1\dots N$ 的节点和编号为 $1\dots M$（$2 \le N \le 2\cdot 10^5$，$N - 1 \le M \le 4 \cdot 10^5$）的边，下边的操作将被实施：

1. 假设集合 $S=\{v\}$，变量 $h=0$。
2. 当 $|S|<N$，重复执行：
	1. 仅有一个顶点在集合 $S$ 中的边中，找到编号最小的那条，编号记为 $e$。
    2. 将 $e$ 不在 $S$ 中的那个顶点加入集合 $S$。
    3. 将 $h$ 修改为 $10h+e$。
3. 返回 $h$ 对 $10^9+7$ 取模的值。

输出这个过程的全部返回值。  
### Solution  
发现这个题目的题意实际上就是一个 Prim 算法，如果我们直接暴力计算只能得到 $O(n^2\log m)$ 的做法，得 eps 分。  
但是你又发现因为这是一个 Prim 算法，所以最后得到的边集都是一样的，如果你没有意识到这是一个 Prim 算法也可以选择自己证明，不是很难。  

优化单次计算的过程一看就十分没有前途，所以我们思考能否一起计算不同点的答案？  

自然地，我们从小到大枚举边且合并边两侧的连通块，容易发现由于我们枚举的这个边对于之前的连通块来说是瓶颈，所以一定是加入这个边后把另一个连通块全部合并后才会做其他操作。  

我们设第一个连通块为 $A$，第二个为 $B$，此时链接他们的边为 $(x,y)$。  
那么，显然地，对于连通块 $A$ 内的所有点来说，先加入 $(x,y)$ 后再接上此时点 $y$ 在 $B$ 内的所有操作。  
对于连通块 $B$ 是镜像的。  

那么现在我们实际上就做到了 $O(n^2)$，可以多过一些分。  
由于这个修改操作会同时影响两侧，所以我们没办法使用启发式合并优化这个操作，那我们还有办法使用数据结构维护连通块内部的数据吗？  

其实是可以的，因为我们有办法构造一个序列使得所有上述连通块在序列中都是一个区间，然后我们就可以使用区间数据结构进行维护了，具体来说当我们合并的时候，我们将一个连通块形成的序列接到另一个的后面，然后递归地进行这样的操作就可以了，你也可以认为这是 Kruskal 重构树的 dfn 序。  

然后我们就将问题归约为了一个区间加区间乘单点查的线段树，最终复杂度 $O(n\log n)$。  
代码：  

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10,mod=1e9+7;
int n,m,a[N],b[N],pw[N];
int ptag[N<<2],mtag[N<<2];
void pushdown(int rt){
	if(mtag[rt]!=1){
		mtag[rt<<1]*=mtag[rt];mtag[rt<<1]%=mod;
		ptag[rt<<1]*=mtag[rt];ptag[rt<<1]%=mod;
		mtag[rt<<1|1]*=mtag[rt];mtag[rt<<1|1]%=mod;
		ptag[rt<<1|1]*=mtag[rt];ptag[rt<<1|1]%=mod;
		mtag[rt]=1;
	}
	if(ptag[rt]){
		ptag[rt<<1]+=ptag[rt];ptag[rt<<1]%=mod;
		ptag[rt<<1|1]+=ptag[rt];ptag[rt<<1|1]%=mod;
		ptag[rt]=0;
	}
}
void mul(int rt,int left,int right,int L,int R,int x){
	if(left<right)pushdown(rt);
	if(left>=L&&right<=R){
		mtag[rt]*=x;mtag[rt]%=mod;
		ptag[rt]*=x;ptag[rt]%=mod;
		return ;
	}int mid=(left+right)>>1;
	if(L<=mid)mul(rt<<1,left,mid,L,R,x);
	if(mid<R)mul(rt<<1|1,mid+1,right,L,R,x);
}
void pls(int rt,int left,int right,int L,int R,int x){
	if(left<right)pushdown(rt);
	if(left>=L&&right<=R){
		ptag[rt]+=x;ptag[rt]%=mod;
		return ;
	}int mid=(left+right)>>1;
	if(L<=mid)pls(rt<<1,left,mid,L,R,x);
	if(mid<R)pls(rt<<1|1,mid+1,right,L,R,x);
}
int query(int rt,int left,int right,int x){
	if(left<right)pushdown(rt);
	if(left==right)return ptag[rt];
	int mid=(left+right)>>1;
	if(x<=mid)return query(rt<<1,left,mid,x);
	else return query(rt<<1|1,mid+1,right,x); 
}
int fa[N];
vector <int> S[N];
int find(int x){
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
int L[N],M[N],R[N],vis[N],flg[N],root;
void merge(int x,int y,int id){
	x=find(x);y=find(y);
	if(x==y)return;vis[id]=1;
	if(S[x].size()<S[y].size())swap(x,y),flg[id]=1;
	L[id]=S[x].front();
	R[id]=S[y].back();
	M[id]=S[x].back();
	for(auto it:S[y])S[x].push_back(it);
	fa[y]=x;S[y].clear();root=x;
}
int id[N];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;pw[0]=1;
	for(int i=1;i<=n;i++)fa[i]=i,S[i].push_back(i);
	for(int i=1;i<=m;i++)
		cin>>a[i]>>b[i];
	for(int i=1;i<=2000000;i++)mtag[i]=1;
	for(int i=1;i<=n;i++)pw[i]=10ll*pw[i-1]%mod;
	for(int i=1;i<=m;i++)
		merge(a[i],b[i],i);
	for(int i=0;i<n;i++)
		id[S[root][i]]=i+1;
	//for(int i=1;i<=n;i++)
	//	cout<<id[i]<<" ";
	//cout<<"\n";
	for(int i=1;i<=m;i++){
		if(!vis[i])continue;
		if(flg[i])swap(a[i],b[i]);
		L[i]=id[L[i]];R[i]=id[R[i]];M[i]=id[M[i]];
		int x=query(1,1,n,id[a[i]]),y=query(1,1,n,id[b[i]]);
		int s1=M[i]-L[i]+1,s2=R[i]-M[i];
		//cout<<s1<<" "<<s2<<" "<<x<<" "<<y<<"\n";
		mul(1,1,n,L[i],M[i],pw[s2]);
		pls(1,1,n,L[i],M[i],(y+i*pw[s2-1])%mod);
		mul(1,1,n,M[i]+1,R[i],pw[s1]);
		pls(1,1,n,M[i]+1,R[i],(x+i*pw[s1-1])%mod);
	}
	for(int i=1;i<=n;i++)
		cout<<query(1,1,n,id[i])<<"\n";
	return 0;
}

```
