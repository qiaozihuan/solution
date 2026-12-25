## 题目大意
给定一个 $n\times n$ 的矩阵和 $m$ 种贝壳，第 $i$ 贝壳有 $s_{i}$ 个，散落在矩阵的格子中（一个格子中可能有多个贝壳）。

现在给定 $T$ 个操作，操作 $1$ 会在一个格子中下一个蛋，操作 $2$ 会给定你一个值 $v_{i}$，要求你求出在整个矩阵中有多少个 $k\times k$ 的子矩阵，使得子矩阵中不含蛋且子矩阵中贝壳的种类数大于等于 $v_{i}$。

## 题目分析
因为子矩阵的大小是固定的，所以我们可以考虑把每个子矩阵的信息记录到它的左上角的格子。

接下来我们将会把问题分为三部分：初始化矩阵信息，下蛋操作，闻讯操作，并对这三个部分分别进行分析。

### 初始化
不难想到对于每种贝壳单独维护其对子矩阵的问询值的贡献，但直接暴力做肯定超时。

不难发现数据范围中 $1\le s_{i}\le4$，于是我们考虑通过容斥来找包含第 $i$ 种贝壳的子矩阵，然后用二维差分和二维前缀和维护即可。

### 下蛋
在 $\left(A_{i},B_{i}\right)$ 下一个蛋相当于把以这个格子为右下角的 $k\times k$的矩阵内的所有点对应的子矩阵问询值变为0。

由于下蛋操作时不可逆的，在不重复更改的情况下，时间复杂度是 $O\left(n^{2}\right)$ 的。所以我们考虑用数据结构维护每行上每一列后第一个没有被下过蛋的格子，这里使用并查集（不清楚有没有其他数据结构可以更简单地实现这一功能）。执行下蛋操作时，我们枚举行，在列上跳并查集即可。

### 问询操作
这个最简单，我们建立一颗权值线段树维护所有格子对应子矩阵的问询值的出现次数即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define N 2509
#define INF 1e18
using namespace std;
typedef int ll;
ll n,k,m,nQ,d[N][N],s[N][N],pa[N][N],x[5],y[5],ppc[19],mx;
struct Segment{
	ll l,r,sum;
} tr[4*N*N];//权值线段树开到M就够了，作者是烧杯开到了N*N 
ll find(ll id,ll x){
	if(pa[id][x]==x) return x;
	return (pa[id][x]=find(id,pa[id][x]));
}
void brush(ll u){
	if(tr[u].l==tr[u].r) return;
	tr[u].sum=tr[2*u].sum+tr[2*u+1].sum;
}
void build(ll u,ll l,ll r){
	tr[u].l=l; tr[u].r=r; tr[u].sum=0;
	if(l==r) return;
	ll mid=(l+r)/2;
	build(2*u,l,mid); build(2*u+1,mid+1,r);
}
void add(ll u,ll x,ll val){
	if(tr[u].l==tr[u].r){
		tr[u].sum+=val;
		return;
	}
	if(x<=tr[2*u].r) add(2*u,x,val);
	else add(2*u+1,x,val);
	brush(u); 
}
ll query(ll u,ll l,ll r){
	if(r<tr[u].l||l>tr[u].r) return 0;
	if(l<=tr[u].l&&tr[u].r<=r) return tr[u].sum;
	return query(2*u,l,r)+query(2*u+1,l,r); 
}
void input(){
	cin>>n>>k;
	cin>>m;
	for(ll i=0;i<16;i++){
		ll val=i;
		while(val){
			ppc[i]+=val%2;
			val/=2;
		}
	}//作者是铸币不会c++内置的popcount函数 
	for(ll i=1;i<=m;i++){
		ll s;
		cin>>s;
		for(ll j=1;j<=s;j++) cin>>x[j]>>y[j];
		for(ll p=1;p<(1<<s);p++){
			ll x1=1,x2=n-k+1,y1=1,y2=n-k+1;
			for(ll j=1;j<=s;j++)
				if(p&(1<<(j-1))){
					x1=max(x1,x[j]-k+1); y1=max(y1,y[j]-k+1);
					x2=min(x2,x[j]); y2=min(y2,y[j]);
				}
			if(x1>x2||y1>y2) continue;
			ll delta=(ppc[p]%2==1?1:-1);
			d[x1][y1]+=delta; d[x2+1][y2+1]+=delta;
			d[x1][y2+1]-=delta; d[x2+1][y1]-=delta;
		}
	}//容斥+二维差分 
	cin>>nQ;
}
void solve(){
	for(ll i=0;i<=n-k+1;i++)
		for(ll j=0;j<=n-k+1;j++){
			s[i][j]=d[i][j];
			if(i>0) s[i][j]+=s[i-1][j];
			if(j>0) s[i][j]+=s[i][j-1];
			if(i>0&&j>0) s[i][j]-=s[i-1][j-1];
			mx=max(mx,s[i][j]);
		}//二维前缀和计算 
	build(1,0,mx);
	for(ll i=1;i<=n-k+1;i++)
		for(ll j=1;j<=n-k+1;j++) add(1,s[i][j],1);
	for(ll i=1;i<=n;i++)
		for(ll j=1;j<=n+1;j++) pa[i][j]=j;
	//数据结构初始化 
	for(ll iQ=1;iQ<=nQ;iQ++){
		ll op,x,y;
		cin>>op>>x;
		if(op==1){
			cin>>y;
			for(ll i=max(1,x-k+1);i<=min(x,n-k+1);i++){
				ll st=max(1,y-k+1); st=find(i,st);
				while(st<=min(y,n-k+1)){
					add(1,s[i][st],-1); add(1,0,1);
					s[i][st]=0;
					pa[i][st]=find(i,st+1);
					st=pa[i][st];
				}//跳他丫的 
			}
		}else cout<<fixed<<setprecision(5)<<query(1,x,mx)*1./((n-k+1)*(n-k+1))<<endl;
	}
}
int main(){
	input();
	solve();
	return 0;
}
```
