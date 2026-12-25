题意已经够简洁了不再赘述。

首先，对于 $k\le10^{18}$，肯定不能直接求 $Fib_i$。我们知道如何用矩阵优化：
$$\begin{pmatrix} Fib_{i-1}  & Fib_{i-2} \end{pmatrix} \times \begin{pmatrix} 1 & 1 \\ 1 & 0\end{pmatrix} = \begin{pmatrix} Fib_i & Fib_{i-1}\end{pmatrix}$$

为了下文和写代码方便一些，可以变为：
$$\begin{pmatrix} Fib_{i+1} & Fib_{i} \\ Fib_{i} & Fib_{i-1}\end{pmatrix} \times \begin{pmatrix} 1 & 1 \\ 1 & 0\end{pmatrix} = \begin{pmatrix}Fib_{i+2} & Fib_{i+1} \\ Fib_{i+1} & Fib_i \end{pmatrix}$$

令 $E=\begin{pmatrix}1 & 1 \\ 1 & 0 \end{pmatrix}$。对于操作 $\texttt{U}$，显然的，$x$ 子树内的点与 $x$ 的距离始终是相等的。令 $x$ 的深度为 $dep_x$，$x$ 子树内一点 $y$ 深度为 $dep_y$，那么点 $x$ 加上了 $Fib_{k}$ 个滑稽果，点 $y$ 加上了 $Fib_{k+dep_y-dep_x}$ 个滑稽果。

有两个显然的式子：

$$\begin{pmatrix}Fib_{dep_x+2} & Fib_{dep_x+1} \\ Fib_{dep_x+1} & Fib_{dep_x} \end{pmatrix} \times E^{k-dep_x} = \begin{pmatrix} Fib_{k+2} & Fib_{k+1} \\ Fib_{k+1} & Fib_k\end{pmatrix}$$

$$\begin{pmatrix}Fib_{dep_y+2} & Fib_{dep_y+1}\\ Fib_{dep_y+1} & Fib_{dep_y} \end{pmatrix} \times E^{k-dep_x} = \begin{pmatrix} Fib_{k+dep_y-dep_x+2} & Fib_{k+dep_y-dep_x+1} \\ Fib_{k+dep_y-dep_x+1} & Fib_{k+dep_y-dep_x}\end{pmatrix}$$

我们还知道，矩阵乘法也是有“分配率”的：
$$A \times (B+C) = A\times B + A\times C$$

所以我们可以将两种操作看作子树加，路径求和。

那我们先将树重链剖分，然后处理出每一个节点的深度，得到每一个点对应的矩阵 $A_x = \begin{pmatrix} Fib_{dep_x+2} &Fib_{dep_x+1} \\ Fib_{dep_x+1} & Fib_{dep_x}\end{pmatrix} = E^{dep_x+1}$。然后维护另一个矩阵 $B_x$，即子树加。每个点的答案就是 $A_x \times B_x$。

用线段树维护，每一个节点维护 $\sum A_x$ 和 $\sum (A_x \times B_x)$，应该不难不赘述。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1e5+5;
#define ll long long
const ll MOD=1e9+7;
int n,m;
int head[N],nxt[N<<1],to[N<<1],ecnt;
inline void add(int x,int y){
	nxt[++ecnt]=head[x];
	head[x]=ecnt;
	to[ecnt]=y;
	return;
}
int dep[N],fa[N],siz[N],son[N];
int dfn[N],rnk[N],top[N],cnt;
void dfs1(int x,int f){
	dep[x]=dep[f]+1;fa[x]=f;
	siz[x]=1;
	for(int i=head[x];i;i=nxt[i]){
		int y=to[i];
		if(y==f)continue;
		dfs1(y,x);
		siz[x]+=siz[y];
		siz[son[x]]<siz[y]&&(son[x]=y);
	}
	return;
}
void dfs2(int x,int t){
	dfn[x]=++cnt;rnk[cnt]=x;top[x]=t;
	if(!son[x])return;
	dfs2(son[x],t);
	for(int i=head[x];i;i=nxt[i]){
		int y=to[i];
		if(y==fa[x]||y==son[x])continue;
		dfs2(y,y);
	}
	return;
}
struct matrix{
	ll lty[2][2];
}E,BASE;
matrix operator*(const matrix x,const matrix y){
	matrix res;
	res.lty[0][0]=(x.lty[0][0]*y.lty[0][0]+x.lty[0][1]*y.lty[1][0])%MOD;
	res.lty[0][1]=(x.lty[0][0]*y.lty[0][1]+x.lty[0][1]*y.lty[1][1])%MOD;
	res.lty[1][0]=(x.lty[1][0]*y.lty[0][0]+x.lty[1][1]*y.lty[1][0])%MOD;
	res.lty[1][1]=(x.lty[1][0]*y.lty[0][1]+x.lty[1][1]*y.lty[1][1])%MOD;
	return res;
}
matrix operator+(const matrix x,const matrix y){
	matrix res;
	res.lty[0][0]=(x.lty[0][0]+y.lty[0][0])%MOD;
	res.lty[0][1]=(x.lty[0][1]+y.lty[0][1])%MOD;
	res.lty[1][0]=(x.lty[1][0]+y.lty[1][0])%MOD;
	res.lty[1][1]=(x.lty[1][1]+y.lty[1][1])%MOD;
	return res;
}
inline matrix qpow(matrix x,ll y){
	matrix res=BASE;
	while(y){
		if(y&1)res=res*x;
		y>>=1;x=x*x;
	}
	return res;
}
matrix res[N<<1],sum[N<<1];
matrix tag[N<<1];
int rt,p;
int ls[N<<1],rs[N<<1];
matrix inv[N];
inline void push_up(int x){
	res[x]=res[ls[x]]+res[rs[x]];
	return;
}
void build(int &x,int l,int r){
	x=++p;
	if(l==r){
		sum[x]=qpow(E,dep[rnk[l]]+1);
		res[x]=E;
		return;
	}
	int mid=l+r>>1;
	build(ls[x],l,mid);
	build(rs[x],mid+1,r);
	push_up(x);
	sum[x]=sum[ls[x]]+sum[rs[x]];
	return;
}
inline void push_down_tag(int x,matrix k){
	res[x]=res[x]+(sum[x]*k);
	tag[x]=tag[x]+k;
	return;
}
inline void push_down(int x){
	push_down_tag(ls[x],tag[x]);
	push_down_tag(rs[x],tag[x]);
	tag[x].lty[0][0]=tag[x].lty[0][1]=tag[x].lty[1][0]=tag[x].lty[1][1]=0;
	return;
}
void update(int x,int nowl,int nowr,int l,int r,matrix k){
	if(l<=nowl&&nowr<=r)return (void)(push_down_tag(x,k));
	push_down(x);
	int mid=nowl+nowr>>1;
	if(l<=mid)update(ls[x],nowl,mid,l,r,k);
	if(mid<r)update(rs[x],mid+1,nowr,l,r,k);
	push_up(x);
	return;
}
matrix query(int x,int nowl,int nowr,int l,int r){
	if(l<=nowl&&nowr<=r)return res[x];
	push_down(x);
	int mid=nowl+nowr>>1;
	matrix ans;
	ans.lty[0][0]=ans.lty[0][1]=ans.lty[1][0]=ans.lty[1][1]=0;
	if(l<=mid)ans=ans+query(ls[x],nowl,mid,l,r);
	if(mid<r)ans=ans+query(rs[x],mid+1,nowr,l,r);
	return ans;
}
int main(){
	IOS;
	E.lty[0][0]=E.lty[0][1]=E.lty[1][0]=BASE.lty[0][0]=BASE.lty[1][1]=1;
	cin>>n>>m;
	for(int i=1;i<n;++i){
		int x,y;
		cin>>x>>y;
		add(x,y);
		add(y,x);
	}
	dfs1(1,0);dfs2(1,1);
	build(rt,1,n);
	inv[0]=BASE;
	for(int i=1;i<N;++i)
		inv[i].lty[0][0]=inv[i-1].lty[0][1],
		inv[i].lty[0][1]=inv[i].lty[1][0]=inv[i-1].lty[1][1],
		inv[i].lty[1][1]=(inv[i-1].lty[0][1]-inv[i-1].lty[1][1]+MOD)%MOD;
	for(int _=1;_<=m;++_){
		char opt;cin>>opt;
		if(opt=='U'){
			int x;ll k;cin>>x>>k;
			k-=dep[x];
			matrix addk=(k<=0?inv[-k]:qpow(E,k));
			update(rt,1,n,dfn[x],dfn[x]+siz[x]-1,addk);
		}
		else{
			int x,y;
			cin>>x>>y;
			matrix ans;
			ans.lty[0][0]=ans.lty[0][1]=ans.lty[1][0]=ans.lty[1][1]=0;
			while(top[x]!=top[y]){
				if(dep[top[x]]<dep[top[y]])swap(x,y);
				ans=ans+query(rt,1,n,dfn[top[x]],dfn[x]);
				x=fa[top[x]];
			}
			if(dep[x]>dep[y])swap(x,y);
			ans=ans+query(rt,1,n,dfn[x],dfn[y]);
			cout<<ans.lty[1][1]<<endl;
		}
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/260224242)。

~~代码实现太数据删除了喜提最劣解。~~
