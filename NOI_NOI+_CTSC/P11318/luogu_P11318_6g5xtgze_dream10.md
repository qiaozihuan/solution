给一个长为 $n$ 的序列，每次让你区间求和，单点赋值，或者对一个区间做 $k$ 次给最靠左的最大值减一（如果为 $0$ 就不减）。

简单数据结构题。

如果 $l=1,r=n$ 可以怎么做？那可以直接把最大值个数找到，然后将其不断减，直到变成次大值。就算有 magic 操作也可以暴力修改，根据均摊分析复杂度还是正确的。

考虑能不能拓展到任意区间的情况，就思考这个东西放在吉司机线段树上的样子，符合其复杂度分析的形式，于是就可以暴力修改，最后有一个修改同一个值的前缀的操作，于是就可以直接进行线段树二分并且吉司机线段树 chmin。

其他操作就是线段树操作，没有细节。复杂度和吉司机线段树一样，是 $O(n+q\log n)$。

```
#include "weirdtree.h"
#include<bits/stdc++.h>
using namespace std;
const int MAXN=300010;
int a[MAXN],n;
typedef long long ll;
struct Node{
	int mx,mxc,mx2,mxc2;
	ll sum;
}t[MAXN<<2];
int tag[MAXN<<2];
Node operator + (const Node A,const Node B){
	Node C;
	C.sum=A.sum+B.sum;
	C.mx=max(A.mx,B.mx);
	C.mx2=max(A.mx==C.mx?A.mx2:A.mx,B.mx==C.mx?B.mx2:B.mx);
	C.mxc=(A.mx==C.mx?A.mxc:0)+(B.mx==C.mx?B.mxc:0);
	C.mxc2=(A.mx==C.mx2?A.mxc:0)+(B.mx==C.mx2?B.mxc:0)+
			(A.mx2==C.mx2?A.mxc2:0)+(B.mx2==C.mx2?B.mxc2:0);
	return C;
}
#define mid (L+R>>1)
void pushtag(int x,int v){
	t[x].mx+=v;
	t[x].sum+=(ll)v*t[x].mxc;
	tag[x]+=v;
}
void pushdown(int x){
	if(tag[x]){
		if(t[x<<1].mx+tag[x]==t[x].mx)pushtag(x<<1,tag[x]);
		if(t[x<<1|1].mx+tag[x]==t[x].mx)pushtag(x<<1|1,tag[x]);
		tag[x]=0;
	}
}
void setvalue(int x,int v){
	t[x].sum=t[x].mx=v;
	t[x].mxc=1;
	t[x].mx2=-1,t[x].mxc2=0;
}
void build(int x,int L=1,int R=n){
	if(L==R){
		setvalue(x,a[L]);
	}else{
		build(x<<1,L,mid);
		build(x<<1|1,mid+1,R);
		t[x]=t[x<<1]+t[x<<1|1];
	}
}
void updP(int x,int pos,int v,int L=1,int R=n){
	if(L==R){
		setvalue(x,v);
	}else{
		pushdown(x);
		if(pos<=mid)updP(x<<1,pos,v,L,mid);
		else updP(x<<1|1,pos,v,mid+1,R);
		t[x]=t[x<<1]+t[x<<1|1];
	}
}
void upd(int x,int l,int r,int MX,int v,int L=1,int R=n){
	if(l<=L&&R<=r&&t[x].mx!=MX)return;
	if(l<=L&&R<=r&&t[x].mx+v>t[x].mx2){
		pushtag(x,v);
	}else{
		pushdown(x);
		if(l<=mid)upd(x<<1,l,r,MX,v,L,mid);
		if(r>mid)upd(x<<1|1,l,r,MX,v,mid+1,R);
		t[x]=t[x<<1]+t[x<<1|1];
	}
}
int findR(int x,int l,int r,int MX,int &K,int L=1,int R=n){
	if(l<=L&&R<=r&&t[x].mx!=MX)return -1;
	if(l<=L&&R<=r){
		if(t[x].mxc<=K){
			K-=t[x].mxc;
			return -1;
		}
		if(L==R){
			K-=1;
			return L;
		}
		pushdown(x);
		if(t[x<<1].mx==MX&&t[x<<1].mxc>K){
			return findR(x<<1,l,r,MX,K,L,mid);
		}else{
			if(t[x<<1].mx==MX)K-=t[x<<1].mxc;
			return findR(x<<1|1,l,r,MX,K,mid+1,R);
		}
	}else{
		pushdown(x);
		int res=-1;
		if(l<=mid&&res==-1)res=findR(x<<1,l,r,MX,K,L,mid);
		if(r>mid&&res==-1)res=findR(x<<1|1,l,r,MX,K,mid+1,R);
		return res;
	}
}
Node qry(int x,int l,int r,int L=1,int R=n){
	if(l<=L&&R<=r)return t[x];
	else{
		pushdown(x);
		if(r<=mid)return qry(x<<1,l,r,L,mid);
		if(l>mid)return qry(x<<1|1,l,r,mid+1,R);
		return qry(x<<1,l,r,L,mid)+qry(x<<1|1,l,r,mid+1,R);
	}
}
ll qryS(int x,int l,int r,int L=1,int R=n){
	if(l<=L&&R<=r)return t[x].sum;
	else{
		pushdown(x);
		ll res=0;
		if(l<=mid)res+=qryS(x<<1,l,r,L,mid);
		if(r>mid)res+=qryS(x<<1|1,l,r,mid+1,R);
		return res;
	}
}
#undef mid
void initialise(int N, int Q, int h[]) {
	n=N;
	for(int i=1;i<=n;++i)a[i]=h[i];
	build(1);
}
void cut(int l, int r, int K) {
	K=min((ll)K,qryS(1,l,r));
	while(K>0){
		Node res=qry(1,l,r);
		if(res.mx==0)break;
		if(K>=(ll)res.mxc*(res.mx-res.mx2)){
			K-=(ll)res.mxc*(res.mx-res.mx2);
			upd(1,l,r,res.mx,res.mx2-res.mx);
			continue;
		}
		int c=K/res.mxc;
		upd(1,l,r,res.mx,-c);
		K-=c*res.mxc;
		res=qry(1,l,r);
		if(K>0){
			int p=findR(1,l,r,res.mx,K);
			upd(1,l,p-1,res.mx,-1);
		}
		break;
	}
}
void magic(int i, int x) {
	updP(1,i,x);
}
long long int inspect(int l, int r) {
	return qryS(1,l,r);
}

```
