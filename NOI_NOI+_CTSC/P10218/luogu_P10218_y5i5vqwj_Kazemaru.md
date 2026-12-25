## 思路

特判 $\sum b_i\leq m$；放弃大脑，思考如何将问题转化为若干个不交的子问题。

如果 $x$ 确定，可以贪心地将 $a_i\oplus x$ 的前尽量多小值对应的 $i$ 加入 $S$，直到再加不满足 $\sum\limits_{i\in S}b_i\leq m$。

对于确定要加入 $S$ 的 $i$，我们只关注其最小值 $w$，以及剩余的 $m'$。

记 $X_i$ 表示 $x$ 二进制下第 $i$ 位的取值，我们从高到低确定，我们希望见到每个子问题是如下形式：

目前的全集是未确定是否加入 $S$ 的集合，记为 $U$。

$$\min(\min_{i\in U/S}(a_i\oplus x),\min_{i\in S}(a_i+x),w+x)$$

$$\sum_{i\in S}b_i\leq m$$

考虑到第 $i$ 位时，我们可以根据 $x\in U$ 中每个 $a_x$ 在这一位的取值分为 $A_0$ 与 $A_1$，同时记：

$$B_0=\sum_{i\in A_0}b_i,W_0=\min(\min_{i\in A_0}a_i,w)$$

$$B_1=\sum_{i\in A_1}b_i,W_1=\min(\min_{i\in A_1}a_i,w)$$

考虑如果取 $X_i=0$，那么 $A_0$ 里元素异或出来的东西一定比 $A_1$ 里小。此时如果 $B_0\leq m$，我们就一定会把 $A_0$ 里**所有**元素加入 $S$；否则我们一定不会把 $A_1$ 里**任何**元素加入 $S$，并且 $A_0$ 里**不会全**加入 $S$，所以我们可以忽略 $A_1$。

$X_i=1$ 同理，分 $B_1\leq m$ 是否成立有两种情况。

一共可以分四种情况讨论，其中 $t=2^i$，每种情况靠上的是 $X_i=0$：

```cpp
if(B0>m&&B1>m){
	dfs(A0,x,m,w);
	dfs(A1,x+t,m,w);
}else if(B0<=m&&B1<=m){
	dfs(A1,x,m-B0,W0);
	dfs(A0,x+t,m-B1,W1);
}else if(B0>m&&B1<=m){
	dfs(A0,x,m,w);
	dfs(A0,x+t,m-B1,W1);
}else{
	dfs(A1,x,m-B0,W0);
	dfs(A1,x+t,m,w);
}
```

发现后两种情况有问题，不满足两子问题不交，不急，先把式子贴过来。

$$\min(\min_{i\in U/S}(a_i\oplus x),\min_{i\in S}(a_i+x),w+x)$$

记 $X_i=0$ 时 $x$ 所有可能取值构成集合为 $L$，$X_i=1$ 时为 $R$。

若 $B_0>m,B_1\leq m$，由于 $X_i=1$：

$$\max_{i\in A_0,x\in L}(a_i\oplus x)<\min_{i\in A_0,x\in R}(a_i\oplus x)$$

$$\max_{i\in A_0,x=\in L}(a_i+x)<\min_{i\in U,x=\max(R)}(a_i+x)$$

$$\max_{x\in L}(w+x)<\min_{x\in R}(w+x)$$

第二个式子不太显然，考虑把 $U$ 拆成 $A_0$ 和 $A_1$ 讨论，读者自证不难。

则只需在 $X_i=1$ 时取 $S=\varnothing$，$x=\max(R)$ 即可完杀 $X_i=0$，不需要考虑 $X_i=0$。

若 $B_0\leq m,B_1>m$，重头戏来了。

类似上面第一个式子，不难算出 $y$ 使得：

$$\min_{i\in A_1,x\in L}(a_i\oplus x)\geq y>\max_{i\in A_1,x\in R}(a_i\oplus x)$$

不知道该干什么了，先装作二分了一个 $p$ 要判断合法性。

若 $y<p$，则 $X_i=1$ 一定不合法。

若 $y\geq p$，我们 $X_i=0$ 无论 $S$ 如何取值都满足异或限制，不妨取 $S=\varnothing$，$x=\max(L)$ 使得剩下的取到最大值 $z=W_0+x$。

此时若 $z\geq p$，则答案可以 $\geq p$，直接返回，否则 $X_i=0$ 一定不合法。

```cpp
y=(a[a1[0]]&o)^x;z=w0+x+t-1;
if(y>=p){
	if(z>=p)return 1;
	dfs(A1,x+t,m,w);//Xi=1 
}else{
	dfs(A1,x,m-B0,W0);//Xi=0
}
```

然后不难发现这个二分很没用，若 $y\leq z$，一定不会取 $X_i=1$，否则 $X_i=0$ 对答案的贡献就是 $z$，不需要考虑。

贴个最终形式：

```cpp
if(b0>m&&b1>mif(B0>m&&B1>m){
	dfs(A0,x,m,w);
	dfs(A1,x+t,m,w);
}else if(B0<=m&&B1<=m){
	dfs(A1,x,m-B0,W0);
	dfs(A0,x+t,m-B1,W1);
}else if(B0>m&&B1<=m){
	dfs(A0,x+t,m-B1,W1);
}else{
	Max(ans,min(y=(a[A1[0]]&o)^x,z=W0+x+t-1));
	if(y>z)dfs(A1,x+t,m,w);
	else dfs(A1,x,m-B0,W0);
}
```

一共 $k$ 层，每层所有子问题不交，复杂度 ${\rm O}(nk)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll __int128
#define f(i,j,k) for(int i=j;i<=k;++i)
#define g(i,j,k) for(int i=j;i>=k;--i)
int n,m,s,l;
void read(__int128 &x){
	char c;bool f=0;
	while(((c=getchar())<'0'||c>'9')&&c!='-');
	if(c=='-'){f=1;c=getchar();}
	for(x=c-'0';(c=getchar())>='0'&&c<='9';)x=x*10+c-'0';
	if(f)x=-x;
}
void write(__int128 x){if(x>9)write(x/10);putchar(x%10+48);}
const ll N=101010,_=1,inf=_<<121;
ll a[N],b[N],k,ans;vector<int>c;
inline void Max(ll&x,ll y){if(x<y)x=y;}
inline int e(ll i,int j){return (i>>(j-1))&1;}
inline void dfs(vector<int>&U,ll x,ll m,ll w,int i,ll o){
	if(!i)return Max(ans,min(a[U[0]]^x,w+x));
	vector<int>A0,A1;ll B0=0,B1=0,W0=w,W1=w;
	for(int x:U)(e(a[x],i)?A1:A0).push_back(x);
	for(int x:A0)W0=min(W0,a[x]),B0+=b[x];
	for(int x:A1)W1=min(W1,a[x]),B1+=b[x];
	ll y,z,t=_<<(--i);o+=t;
	if(B0>m&&B1>m){
		dfs(A0,x,m,w,i,o);
		dfs(A1,x+t,m,w,i,o);
	}else if(B0<=m&&B1<=m){
		dfs(A1,x,m-B0,W0,i,o);
		dfs(A0,x+t,m-B1,W1,i,o);
	}else if(B0>m&&B1<=m){
		dfs(A0,x+t,m-B1,W1,i,o);
	}else{
		Max(ans,min(y=(a[A1[0]]&o)^x,z=W0+x+t-1));
		if(y>z)dfs(A1,x+t,m,w,i,o);
		else dfs(A1,x,m-B0,W0,i,o);
	}
}
inline void doing(){
	scanf("%d %d",&n,&m);read(k);
	f(i,1,n)read(a[i]);
	f(i,1,n)read(b[i]);
	ll sum=0,mn=a[1];
	f(i,1,n)mn=min(mn,a[i]),sum+=b[i];
	if(sum<=m)return write(mn+(_<<k)-1);
	ans=0;c.clear();
	f(i,1,n)c.push_back(i);
	dfs(c,0,m,inf,k,0);
	write(ans);
}
signed main(){
	int t;read(k);
	for(cin>>t;t--;putchar('\n'))doing();
	return 0;
}
```
