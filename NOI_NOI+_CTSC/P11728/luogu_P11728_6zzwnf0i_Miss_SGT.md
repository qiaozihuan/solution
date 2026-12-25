李超树板子题。

就是动态插入、删除函数，然后求最大值与最小值。

因为李超树不好删除，直接算出一个函数出现的时间后，上线段树分治就能过了（之前唐了这么写的）。时间复杂度 $O(C \log^2 m )$，常数很大且不好写。

注意到询问的点是不降的，所以找出所在时间后直接按板子那样插入线段就行，常数小了很多，空间线性。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=6e5+5；
int n,m,ti[N],k[N],x[N],lst[N];
long long a[N];
struct Fun{
	long long k,b;bool vis;
	inline long long f(int x){return vis?k*x+b:-(1ll<<60);}
	inline Fun operator-(){return (Fun){-k,-b,vis};}
}val[N];
struct Miss_SGT{
	#define mid ((l+r)>>1) 
	Fun t[1<<22];
	void change(int p,int l,int r,Fun v){
		if(!t[p].vis) return t[p]=v,void();
		if(t[p].f(ti[mid])<v.f(ti[mid])) swap(t[p],v);
		if(t[p].f(ti[l])<v.f(ti[l])) change(2*p,l,mid,v);
		if(t[p].f(ti[r])<v.f(ti[r])) change(2*p+1,mid+1,r,v);
	}
	void change(int p,int l,int r,int lt,int rt,Fun v){
		if(lt<=l&&r<=rt) return change(p,l,r,v),void();
		if(lt<=mid) change(2*p,l,mid,lt,rt,v);
		if(mid<rt) change(2*p+1,mid+1,r,lt,rt,v);
	}
	long long query(int p,int l,int r,int x){
		if(l==r) return t[p].f(ti[x]);
		return max(x<=mid?query(2*p,l,mid,x):query(2*p+1,mid+1,r,x),t[p].f(ti[x]));
	}
}T1,T2; 
int main(){
	read(n),read(m);
	for(int i=1;i<=n;++i) read(a[i]),val[i]={0,a[i],1};
	for(int i=1;i<=m;++i){
		read(ti[i]);
		char op=gc();
		while(op<'a'||op>'z') op=gc();
		if(op=='c') read(k[i]),read(x[i]);
	}
	for(int i=1;i<=m;++i)if(k[i]){
		int p=lst[k[i]];
		T1.change(1,0,m,p,i-1,val[k[i]]);
		T2.change(1,0,m,p,i-1,-val[k[i]]);
		a[k[i]]+=1ll*x[p]*(ti[i]-ti[p]);
		val[k[i]]={x[i],a[k[i]]-1ll*ti[i]*x[i],1};
		lst[k[i]]=i;
	}
	for(int i=1;i<=n;++i){
		int p=lst[i];
		T1.change(1,0,m,p,m,val[i]);
		T2.change(1,0,m,p,m,-val[i]);
	}
	for(int i=1;i<=m;++i) if(!k[i]) print(max(T1.query(1,0,m,i),T2.query(1,0,m,i))),pc('\n');
	return 0;
}
```
