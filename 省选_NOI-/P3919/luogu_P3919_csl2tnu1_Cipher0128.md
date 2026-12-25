# 可持久化线段树
## 用途
如果是普通的线段树，修改后就找不到之前的信息了，除非再开一个新的线段树，空间复杂度不可接受。所以有了能以较低空间复杂度存储各个版本的可持久化线段树。
## 思想
单点修改时，我们模拟一下线段树的递归过程，不难发现只会修改包含该单点的那一条链上 $\log n$ 级别的点，其他点不会修改，如果我们重复利用那些点，把改变了的点接上去，空间就可以接受了。
## 实现
对于每个版本，用数组存下它的根，修改或查询从这个根开始就是当前版本树。要用动态开点，否则空间不能接受。如果是修改，则每次都要建一个新的点，与原来的点数据相同，然后再递归子节点更改这个新的点。那么每个点的一个子节点会是原来的子节点，另一个子节点是新建的点，就成功地把这条链接到树上了。如果是查询，除了调用外与普通线段树一样。
## 复杂度分析
每次修改和查询都是一条链，长度是 $O(\log n)$ 级别的，总时间复杂度 $O(n\log n)$。

由于是动态开点，一开始树的大小是 $O(n)$ 级别的，后来的修改每次新加一条链，是 $O(\log n)$ 级别的，所以总空间复杂度是 $O(m\log n)$ 的。
## 正确性证明
每次修改只会改动一条链上的点，把这些点接在原树上共用公共信息，除了空间更优外与多个普通线段树无异，显然正确。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define rd read()
#define md (l+r>>1)
#define for_(a,b,c) for(int a=b;a<=c;++a)
#define For_(a,b,c) for(int a=b;a>=c;--a)
using namespace std;
int n,m;
const int N=1e6+10,LG=32;
int a[N];
int tn,rt[N],t[N*LG],lc[N*LG],rc[N*LG];
inline int nd(int p){
	int id=++tn;
	return t[id]=t[p],lc[id]=lc[p],rc[id]=rc[p],id;
}
inline int build(int p,int l,int r){
	p=++tn;
	if(l==r)return t[p]=a[l],p;
	return lc[p]=build(lc[p],l,md),rc[p]=build(rc[p],md+1,r),p;
}
inline int mdf(int p,int l,int r,int x,int val){
	p=nd(p);
	if(l==r)return t[p]=val,p;
	if(x<=md)return lc[p]=mdf(lc[p],l,md,x,val),p;
	else return rc[p]=mdf(rc[p],md+1,r,x,val),p;
}
inline int qry(int p,int l,int r,int x){
	if(l==r)return t[p];
	if(x<=md)return qry(lc[p],l,md,x);
	else return qry(rc[p],md+1,r,x);
}
inline ll read(){ll d=0,f=0;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=1;ch=getchar();}while(ch<='9'&&ch>='0'){d=(d<<1)+(d<<3)+ch-'0';ch=getchar();}return f?-d:d;}
int main(){
	n=rd,m=rd;
	for_(i,1,n)a[i]=rd;
	rt[0]=build(0,1,n);
	for_(i,1,m){
		int v=rd,op=rd;
		if(op&1){
			int x=rd,val=rd;
			rt[i]=mdf(rt[v],1,n,x,val);
		}
		else{
			int x=rd;
			printf("%d\n",qry(rt[v],1,n,x));
			rt[i]=rt[v];
		}
	}
	return 0;
}
```
