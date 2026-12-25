这题要我们求矩阵与其编号更大的矩阵是否有交点。

考虑按照时间顺序倒序处理，利用树套树维护矩形赋值，矩形查询。

外层是线段树，其节点 $l,r$ 范围表示横坐标；内层是平衡树。

线段树每个节点开 $2$ 棵平衡树，$T_1$ 维护“横坐标与该区间有交集的矩形”纵坐标取值范围的并集，$T_2$ 维护“横坐标能覆盖该区间的矩形“纵坐标取值范围的并集。查询或修改时，若操作的区间能覆盖当前节点，则查 $T_1$；只要它们有交集就要查 $T_2$（$T_2$ 相当于标记永久化）。

时间，空间复杂度均为 $O(n\times(\log{n})^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100005,inf=2147483647;
struct o2{
	int l,r;
	bool operator<(const o2 &a)const{return l<a.l;}
}ls;
#define TREE set<o2>
TREE T1[N*8],T2[N*8];
int n,dx,cp[N],L[N*8],R[N*8],ls1[N*2],ls2[N*2];
struct op{
	int x[4];
}d[N];
void js(int x,int l,int r){
	L[x]=l,R[x]=r;
	T1[x].insert({0,0}),T1[x].insert({n*2+1,n*2+1});
	T2[x].insert({0,0}),T2[x].insert({n*2+1,n*2+1});
	if(l==r)return;
	int mid=(l+r)/2;
	js(x*2+1,l,mid),js(x*2+2,mid+1,r);
}
void add(TREE &T,int vl,int vr){
	auto it=T.upper_bound({vl,0}),pd=it;it--;
	ls=*it;
	if(ls2[vl]<=ls2[ls.r]+1)vl=ls.l,vr=max(vr,ls.r),T.erase(it);
	ls=*pd;
	while(ls2[vr]+1>=ls2[ls.l]){
		vr=max(vr,ls.r),it=pd,pd++;
		T.erase(it),ls=*pd;
	}
	T.insert({vl,vr});
}
void xg(int x,int l,int r,int vl,int vr){
	if(l<=L[x]&&R[x]<=r){
		add(T2[x],vl,vr);
		return;
	}
	add(T1[x],vl,vr);
	int mid=(L[x]+R[x])/2;
	if(l<=mid)xg(x*2+1,l,r,vl,vr);
	if(mid<r)xg(x*2+2,l,r,vl,vr);
}
int NTT(TREE &T,int vl,int vr){
	auto it=T.upper_bound({vl,0}),pb=it;
	it--,ls=*it;
	if(ls.r>=vl)return 1;
	if((*pb).l<=vr)return 1;
	return 0;
}
int cx(int x,int l,int r,int vl,int vr){
	int mid=(L[x]+R[x])/2;
	if(NTT(T2[x],vl,vr))return 1;
	if(l<=L[x]&&R[x]<=r)return NTT(T1[x],vl,vr);
	if(l<=mid)if(cx(x*2+1,l,r,vl,vr))return 1;
	if(mid<r)if(cx(x*2+2,l,r,vl,vr))return 1;
	return 0;
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=0;j<4;j++)scanf("%d",&d[i].x[j]);
		d[i].x[2]+=d[i].x[0],d[i].x[3]+=d[i].x[1];
		d[i].x[0]++,d[i].x[1]++;
		ls1[i*2-1]=d[i].x[0],ls1[i*2]=d[i].x[2];
		ls2[i*2-1]=d[i].x[1],ls2[i*2]=d[i].x[3];
	}
	sort(ls1+1,ls1+n*2+1),sort(ls2+1,ls2+n*2+1);
	ls2[0]=-1,ls2[n*2+1]=inf,dx=n*2;
	for(int i=1;i<n*2;i++){
		if(ls1[i]==ls1[i+1])ls1[i]=inf,dx--;
	}
	sort(ls1+1,ls1+n*2+1);
	for(int i=1;i<=n;i++){
		d[i].x[0]=lower_bound(ls1+1,ls1+dx+1,d[i].x[0])-ls1;
		d[i].x[2]=lower_bound(ls1+1,ls1+dx+1,d[i].x[2])-ls1;
		d[i].x[1]=lower_bound(ls2+1,ls2+n*2+1,d[i].x[1])-ls2;
		d[i].x[3]=lower_bound(ls2+1,ls2+n*2+1,d[i].x[3])-ls2;
	}
	js(0,1,dx);
    for(int i=n;i>=1;i--){
    	cp[i]=!cx(0,d[i].x[0],d[i].x[2],d[i].x[1],d[i].x[3]);
    	xg(0,d[i].x[0],d[i].x[2],d[i].x[1],d[i].x[3]);
	}
	for(int i=1;i<=n;i++){
		if(cp[i])printf("DA\n");
		else printf("NE\n");
	}
	return 0;
}
```
