## 前言
一道很好的点分治题目，不过为什么题解区全是清一色的排序+次小值，我线段树上二分不服！

（平衡树上二分也许也可做，但是我并不认为在这方面平衡树相比权值线段树有任何明显优势）

## 题意简述

给定一棵 $n$ 个点的树以及一个常数 $V$，每个点有两个点权 $a_i$ 和 $b_i$，若对于一条 $k$ 个点构成的路径，点依次为 $p_1,p_2,\dots,p_k$，求满足

$$\min_{i=1}^ka_{p_i}\times \sum_{i=1}^kb_{p_i}\ge V$$

的路径中 $\sum b$ 最小是多少。

## 解题思路

本题和树上的路径有很大的关联，因此尝试使用点分治处理。

考虑对于一条由重心 $R$ 出发，以点 $p$ 为终点的路径，令路径上 $a$ 的最小值为 $A_x$（包含重心），$b$ 的和为 $B_x$（不包含重心），如果我们使用逐子树加入法，此时需要找到一条以 $p'$ 为终点且在之前被加入过，满足

$$\min(A_p,A_{p'})\times (B_p+B_{p'}+b_{R})\ge V$$

且要求 $B_{p'}$ 尽可能的小。

我们发现式子的加和部分是很好处理的，但是最小值有点麻烦，索性直接钦定 $A_p$ 一定不大于 $A_{p'}$，此时可以对上式进行转化。

$$B_{p'}\ge \left\lceil\frac{V}{A_p}\right\rceil-B_p-b_R$$

右半部分在 $p$ 不变时为常数，记为 $K_p$ 方便书写。若存放 $B_{p'}$ 的数据结构有序，就是要找在 $K_p$ 之后的第一个 $B_{p'}$，这个东西无论是用线段树、平衡树还是树状数组都是很好维护的。

不过以上的性质都需要有 $A_{p'}\ge A_p$ 这一前提，所以我们要找的实际上是在 $K_p$ 之后第一个 $A_{p'}\ge A_p$ 的 $B_{p'}$。如果我们可以维护出以 $K_p$ 为起点的 $B_{p'}$ 所对应 $A_{p'}$ 的区间 $\max$，将限制转化为 $\max A_{p'}\ge A_p$，那么这个限制就有了单调性，可以二分维护。

一段区间的 $\max$ 很好维护，不过若是再套上一层二分，复杂度将达到恐怖的 $\mathcal O(n\log n\log^2 V)$，这显然无法承受。

但是如果是二分套线段树的话，岂不是可以线段树上二分？答案显然是可以的，不过此时的起点不是线段树的开头，所以要进行一些特殊处理，对于线段树上每一个递归到的区间：

1. 若 $K_p$ 在右半区间，直接向右半区间递归，继承其答案并返回。
2. 若 $K_p$ 在左半区间，先向左半区间递归，若已有答案，继承并返回，若左半区间无答案且右半区间的 $\max A_{p'}\ge A_p$，答案显然在右半区间，用普通的线段树二分得到答案并返回。
3. 若该区间为叶子，如果当前的 $A_{p'}\ge A_p$ 直接返回当前节点的 $B_{p'}$ 作为答案，否则返回无答案。

最后，由于逐子树加入法有方向性，我们还需要反着跑一遍完全相同的算法保证统计完全，同时不要忘了处理以 $R$ 为端点和只有一个点的情况。

> 时间复杂度：$\mathcal O(n \log n \log V)$\
> 空间复杂度：$\mathcal O(n)$

虽然理论复杂度组足以通过，不过由于线段树的大常数，还是对 $B$ 离散化一下，将时间复杂度降为 $\mathcal O(n \log^2 n)$ 更好。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define mid (L+R>>1)
#define endl '\n' 
using namespace std;
constexpr int N=200005,INF=LLONG_MAX;
int n,V,a,b,top,tot,sum,ttop,mtop,ans,mp[N],val1[N],val2[N],tmpd1[N],tmpd2[N],head[N],nxt[2*N],to[2*N];
signed troot,siz[N],sons[N];
bool vis[N];
struct Xdt{
	signed ls,rs,val;
}ts[N<<3];
inline void PushUp(signed w){
	ts[w].val=max(ts[ts[w].ls].val,ts[ts[w].rs].val);
}
inline signed New(){
	ts[++ttop].val=0;
	ts[ttop].ls=0;
	ts[ttop].rs=0;
	return ttop;
}
void Max(signed p,signed k,signed &w=troot,signed L=1,signed R=n){
	if(!w) w=New();
	if(L==R) ts[w].val=max(ts[w].val,k);
	else{
		if(p<=mid) Max(p,k,ts[w].ls,L,mid);
		else Max(p,k,ts[w].rs,mid+1,R);
		PushUp(w);
	}
}
signed Get2(signed k,signed w,signed L,signed R){
	if(L==R) return L;
	if(ts[ts[w].ls].val>=k) return Get2(k,ts[w].ls,L,mid);
	else return Get2(k,ts[w].rs,mid+1,R);
}
signed Get(signed p,signed k,signed w=troot,signed L=1,signed R=n){
	if(p>R||!w) return 0;
	if(L==R) return (ts[w].val>=k?L:0);
	else{
		if(p<=mid){
			int anss=Get(p,k,ts[w].ls,L,mid);
			if(anss) return anss;
			if(ts[ts[w].rs].val>=k){
				return Get2(k,ts[w].rs,mid+1,R);
			}
			return 0;
		}else return Get(p,k,ts[w].rs,mid+1,R);
	}
}
inline void Clear(){
	troot=ttop=0;
}
inline void adde(int x,int y){
	nxt[++top]=head[x];
	to[top]=y;
	head[x]=top;
}
void Getroot(signed x,signed fa,signed n,signed &root){
	signed maxs=0;
	siz[x]=1;
	for(signed i=head[x];i;i=nxt[i]){
		signed sn=to[i];
		if(vis[sn]||sn==fa) continue;
		Getroot(sn,x,n,root);
		maxs=max(maxs,siz[sn]);
		siz[x]+=siz[sn];
	}
	maxs=max(maxs,n-siz[x]);
	if(maxs<=n/2) root=x;
}
void Getdis(signed x,signed fa,signed d1,int d2){
	tmpd1[++tot]=d1;
	tmpd2[tot]=d2;
	for(signed i=head[x];i;i=nxt[i]){
		signed sn=to[i];
		if(vis[sn]||sn==fa) continue;
		Getdis(sn,x,min(d1,(signed)val1[sn]),d2+val2[sn]);
	}
}
inline int rmp(int x){
	return lower_bound(mp+1,mp+1+mtop,x)-mp;
}
inline void Solve(int root,int n){
	mtop=0;
	for(signed i=head[root];i;i=nxt[i]){
		int y=to[i];
		if(vis[y]) continue;
		tot=0;
		Getdis(y,root,min(val1[y],val1[root]),val2[y]);
		for(signed j=1;j<=tot;j++){
			mp[++mtop]=tmpd2[j];
		}
	}
	sort(mp+1,mp+1+mtop);
	mtop=unique(mp+1,mp+1+mtop)-mp-1;
	if(val1[root]*val2[root]>=V) ans=min(ans,val2[root]);
	Clear();
	sum=0;
	for(signed i=head[root];i;i=nxt[i]){
		signed y=to[i];
		if(vis[y]) continue;
		sons[++sum]=y;
		tot=0;
		Getdis(y,root,min(val1[y],val1[root]),val2[y]);
		for(signed j=1;j<=tot;j++){
			if(val2[root]+tmpd2[j]>=(V+tmpd1[j]-1)/tmpd1[j]) ans=min(ans,val2[root]+tmpd2[j]);
			int K=(V+tmpd1[j]-1)/tmpd1[j]-tmpd2[j]-val2[root];
			int P=mp[Get(rmp(K),max(1ll,tmpd1[j]))];
			if(!P) continue;
			ans=min(ans,tmpd2[j]+val2[root]+P);
		}
		for(signed j=1;j<=tot;j++){
			Max(rmp(tmpd2[j]),tmpd1[j]);
		}
	}
	Clear();
	for(signed i=sum;i;i--){
		signed y=sons[i];
		tot=0;
		Getdis(y,root,min(val1[y],val1[root]),val2[y]);
		for(signed j=1;j<=tot;j++){
			int K=(V+tmpd1[j]-1)/tmpd1[j]-tmpd2[j]-val2[root];
			int P=mp[Get(rmp(K),max(1ll,tmpd1[j]))];
			if(!P) continue;
			ans=min(ans,tmpd2[j]+val2[root]+P);
		}
		for(signed j=1;j<=tot;j++){
			Max(rmp(tmpd2[j]),tmpd1[j]);
		}
	}
}
void DFZ(int x,int n){
	signed root;
	Getroot(x,0,n,root);
	vis[root]=true;
//	cout<<root<<":"<<endl;
	Solve(root,n);
	for(signed i=head[root];i;i=nxt[i]){
		signed y=to[i];
		if(vis[y]) continue;
		if(siz[y]<siz[root]) DFZ(y,siz[y]);
		else DFZ(y,n-siz[root]);
	}
}
inline int read(){
	int s=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		s=s*10+ch-'0';
		ch=getchar();
	}
	return s*f;
}
inline void write(int x){
    if(x<0){
    	putchar('-');
		x=-x;
	}
	if(x>9)write(x/10);
    putchar(x%10+'0');
}
signed main(){
	n=read(),V=read();
	for(signed i=1;i<=n;i++) val1[i]=read(),val2[i]=read();
	for(signed i=1;i<n;i++){
		a=read(),b=read();
		adde(a,b);
		adde(b,a);
	}
	ans=INF;
	DFZ(1,n);
	write(ans);
}
```
