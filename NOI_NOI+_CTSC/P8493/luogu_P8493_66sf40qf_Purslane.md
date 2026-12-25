# Solution

~~小萌新竟然能爆切 IOI 签到题，太感动了。TAT~~

设 $col_u$ 表示 $u$ 的颜色。

假设我们确定了 $col_u$，再去选 $c_u$。发现

$$
c_u = \sum_{v \in son_u} [col_v=1]
$$

由于 $col_0 = 1$，所以对于 $c_0$ 而言，其组合意义就是选一个儿子让他 $col=1$，对总方案计数。如此过程重复下去，会选出一条 $0 \to leaf$ 的链。

不在链上的节点，他 $c$ 选多少是无所谓的，有 $\deg$ 种可能（$\deg$ 指的是儿子的个数）。

所以用树形 DP 求出，删掉每个叶子到根的链之后，其他点 $\deg$ 的乘积（特别的，我们不考虑叶子）。

这样相当于维护 $01$ 序列 $a$，以及静态序列 $b$，支持动态翻转 $a$ 的一个区间，求 $\sum a_i b_i$ 的和。使用线段树维护即可。

这是萌新的第 $694$ 篇题解，喜欢就点个赞吧。 /kel

代码：

```cpp
#include<bits/stdc++.h>
#include "circuit.h"
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MOD=1e9+2022;
int n,m,deg[MAXN],op[MAXN];
ll pre[MAXN],mul[MAXN];
vector<int> G[MAXN];
void dfs(int u) {
	if(G[u].size()) pre[u]=G[u].size();
	else pre[u]=1;
	for(auto v:G[u]) dfs(v),pre[u]=pre[u]*pre[v]%MOD;
	return ;	
}
void Dfs(int u) {
	ll tmp=1;
	for(auto v:G[u]) mul[v]=tmp,tmp=tmp*pre[v]%MOD;
	tmp=mul[u],reverse(G[u].begin(),G[u].end());
	for(auto v:G[u]) mul[v]=mul[v]*tmp%MOD,tmp=tmp*pre[v]%MOD;
	for(auto v:G[u]) Dfs(v);
	return ;
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
int tag[MAXN<<2],sum[MAXN<<2][2];
void build(int k,int l,int r) {
	if(l==r) return sum[k][op[l]]=mul[l+n-1],void();
	build(lson,l,mid),build(rson,mid+1,r);
	return sum[k][0]=(sum[lson][0]+sum[rson][0])%MOD,sum[k][1]=(sum[lson][1]+sum[rson][1])%MOD,void();
}
void assign(int k) {return tag[k]^=1,swap(sum[k][0],sum[k][1]),void();}
void push_down(int k) {
	if(tag[k]) assign(lson),assign(rson);
	return tag[k]=0,void();	
}
void update(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return assign(k),void();
	push_down(k);
	if(x<=mid) update(lson,l,mid,x,y);
	if(y>mid) update(rson,mid+1,r,x,y);
	return sum[k][0]=(sum[lson][0]+sum[rson][0])%MOD,sum[k][1]=(sum[lson][1]+sum[rson][1])%MOD,void();	
}
void init(int N,int M,vector<int> P,vector<int> A) {
	n=N,m=M;
	ffor(i,1,n+m-1) G[P[i]].push_back(i);
	mul[0]=1,dfs(0),Dfs(0);
	ffor(i,1,m) op[i]=A[i-1];
	build(1,1,m);
	return ;
}
int count_ways(int L,int R) {
	L-=n-1,R-=n-1;
	update(1,1,m,L,R);
	return sum[1][1];
}
```
