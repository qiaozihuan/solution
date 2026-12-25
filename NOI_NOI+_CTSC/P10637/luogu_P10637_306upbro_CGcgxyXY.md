# [P10637 BZOJ4262 Sum](https://www.luogu.com.cn/problem/P10637)
## Description
给定长为 $n=100000$ 的随机序列 $a_1,a_2,\dots,a_n$。  
$q$ 次询问，每次给出 $l1,r1,l2,r2$，求 $\sum_{l \in [l1,r1],r \in [l2,r2]}\max_{i=l}^ra_i-\min_{i=l}^ra_i$。
## Solution
首先询问可以差分，记 $S(L,R)=\sum_{l \in [1,L],r \in [1,R]}\max_{i=l}^ra_i-\min_{i=l}^ra_i$。  
那么一次询问的答案就是 $S(r1,r2)-S(r1,l2-1)-S(l1-1,r2)+S(l1-1,l2-1)$。

考虑如何求 $S(L,R)$。

先考虑 $\sum_{1 \leq l \leq r \leq n}\max_{i=l}^ra_i-\min_{i=l}^ra_i$。  
有两种做法，一是分治，二是线段树。

考虑线段树。

离线，按区间右端点递增从 $1$ 扫描到 $n$。

对于当前的 $r$，线段树上区间 $[L,R]$ 维护的是 $\sum_{i=L}^R \max_{j=i}^ra_j-\min_{j=i}^ra_j$。

可以使用单调栈维护每一个后缀最值的位置。  
$r$ 增加时修改单调栈，弹出一个最值的同时修改其对应区间的权值。  
可以直接区间加。

由于每个值会被加入弹出各一次，线段树区间加的次数是 $O(n)$ 的，复杂度 $O(n\log n)$。

对于每一个 $r$，只需要把答案加上 $\sum_{i=1}^r \max_{j=i}^ra_j-\min_{j=i}^ra_j$。

然后考虑 $S(L,R)$。

不难发现，$S(L,R)=\sum_{r=1}^R\sum_{i=1}^L \max_{j=i}^ra_j-\min_{j=i}^ra_j$，如果 $i>r$，认为 $\max_{j=i}^ra_j-\min_{j=i}^ra_j=0$。

发现 $S(L,R)$ 相当于线段树区间 $[1,L]$ 在 $time=R$ 时的历史和。

可以直接使用矩阵维护，每次更新 $r$ 之后暴力乘一个矩阵更新历史和即可。

具体地，线段树维护 $\begin{bmatrix}len&sum&hsum\end{bmatrix}$，其中 $sum$ 为区间和，$hsum$ 为历史和。

每次更新 $r$ 之后令 $[1,r]$ 的 $hsum \leftarrow hsum+sum$ 即可。  
相当于乘上 $\begin{bmatrix}1&0&0\\0&1&1\\0&0&1\end{bmatrix}$，直接乘就行。

时间复杂度 $O(a^3(n+q)\log n)$，空间复杂度 $O(na^2+q)$。

其中 $a$ 为矩阵边长，值为 $3$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5,Q=4e4+5;
const int mod=1e9;
ll fst=1023,sec=1025;
int n,q;
int a[N];
struct qy{
	int l,id,typ;
};
vector <qy> qr[N];
ll ans[Q];
struct mat{
	ll a[3][3];
};
inline mat operator + (const mat &x,const mat &y){
	mat res;
	rep(i,0,2) rep(j,0,2) res.a[i][j]=x.a[i][j]+y.a[i][j];
	return res;
}
inline mat operator * (const mat &x,const mat &y){
	mat res;
	memset(res.a,0,sizeof(res.a));
	rep(i,0,2) rep(k,0,2) if(x.a[i][k]) rep(j,0,2) res.a[i][j]+=x.a[i][k]*y.a[k][j];
	return res;
}
const mat I={{{1,0,0},{0,1,0},{0,0,1}}};
struct node{
	mat sum,tag;
	bool flg;
	void mul(const mat &x){
		sum=sum*x;
		tag=tag*x;
		flg=1;
	}
}t[N<<2];
#define ls (p<<1)
#define rs (p<<1|1)
#define mid ((pl+pr)>>1)
inline void up(int p){
	t[p].sum=t[ls].sum+t[rs].sum;
}
inline void down(int p){
	if(t[p].flg){
		t[ls].mul(t[p].tag);
		t[rs].mul(t[p].tag);
		t[p].tag=I;
		t[p].flg=0;
	}
}
inline void build(int p,int pl,int pr){
	t[p].tag=I;
	if(pl==pr) return void(t[p].sum={{{1,0,0},{0,0,0},{0,0,0}}});
	build(ls,pl,mid);
	build(rs,mid+1,pr);
	up(p);
}
mat tmp;
inline void mul(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t[p].mul(tmp);
	down(p);
	if(l<=mid) mul(ls,pl,mid,l,r);
	if(r>mid) mul(rs,mid+1,pr,l,r);
	up(p);
}
inline ll sum(int p,int pl,int pr,int l,int r){
	if(l>r) return 0;
	if(l<=pl&&pr<=r) return t[p].sum.a[0][2];
	down(p);
	ll res=0;
	if(l<=mid) res+=sum(ls,pl,mid,l,r);
	if(r>mid) res+=sum(rs,mid+1,pr,l,r);
	return res;
}
int s1[N],t1,s2[N],t2;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	n=100000;
	rep(i,1,n){
		a[i]=fst^sec;
		fst=fst*1023%mod;
		sec=sec*1025%mod;
	}
	cin>>q;
	rep(i,1,q){
		int l1,r1,l2,r2;
		cin>>l1>>r1>>l2>>r2;
		qr[r2].push_back({r1,i,1});
		qr[r2].push_back({l1-1,i,-1});
		qr[l2-1].push_back({r1,i,-1});
		qr[l2-1].push_back({l1-1,i,1});
	}
	build(1,1,n);
	rep(i,1,n){
		while(t1&&a[s1[t1]]<a[i]){
			tmp=I;
			tmp.a[0][1]=a[i]-a[s1[t1]];
			mul(1,1,n,s1[t1-1]+1,s1[t1]);
			--t1;
		}
		s1[++t1]=i;
		while(t2&&a[s2[t2]]>a[i]){
			tmp=I;
			tmp.a[0][1]=a[s2[t2]]-a[i];
			mul(1,1,n,s2[t2-1]+1,s2[t2]);
			--t2;
		}
		s2[++t2]=i;
		tmp=I;
		tmp.a[1][2]=1;
		mul(1,1,n,1,i);
		for(auto x:qr[i]) ans[x.id]+=x.typ*sum(1,1,n,1,x.l);
	}
	rep(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
