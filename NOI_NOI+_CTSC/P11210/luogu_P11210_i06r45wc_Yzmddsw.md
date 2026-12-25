# P11210 题解

## 解法
![](https://cdn.luogu.com.cn/upload/image_hosting/kx5r6v2h.png?x-oss-process=image/resize,m_lfit,h_570,w_555)

放一张可以直观理解的图。

考虑先找到矩形内横坐标最小的点，即纵坐标满足 $l \leq y \leq r$ 的横坐标 $x$ 最小的点 $P(x_0,y_0)$，从而筛去一些可能对答案造成影响的点（例如上图点 $Q$）。若查找到的 $x_0>r$，则矩形内**没有点**。

显然矩形里所有合法的点的横坐标 $x \ge x_0$，然后查找矩形中 $x-y$ 最小的点。

考虑判断所有横坐标在 $[x_0,r]$ 的所有点，如果点 $(x_i,y_i)$ 的纵坐标 $y_i<l$，则 $x_i-y_i>x_0-y_i>x_0-y_0$，所以即使选择了该点也不会对答案产生影响，于是我们可以直接找出横坐标在 $[x_0,r]$ 中的最小的 $x-y$。

我们就可以使用线段树来维护上面两个信息。

第一棵线段树维护纵坐标区间的 $x$ 的最小值。

第二棵线段树维护横坐标区间的 $x-y$ 最小值。

叶节点使用 multiset 直接存点修改。

修改和查询复杂度 $O(\log n)$，总复杂度 $O((n+q) \log n)$。

## 代码


```cpp
#include <iostream>
#include <set>
using namespace std;
const int N=500005;
multiset<int>a[N],b[N];
int w[N<<2],v[N<<2],f[N<<2];
int n,q;
int read() {
	int x=0,w=1;char ch=0;
	while (ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+(ch-'0');ch=getchar();}
	return x*w;
}
void upd1(int L,int R,int p,int x,int y,int idx){
	if(L==R){
		if(y)a[L].erase(a[L].find(y));
		if(x)a[L].insert(x);
		w[p]= (*a[L].begin());
		if(!(*a[L].begin()))w[p]=998244353;
		return ;
	}
	int mid=(L+R)>>1;
	if(idx<=mid)upd1(L,mid,p<<1,x,y,idx);
	if(idx>mid)upd1(mid+1,R,(p<<1)|1,x,y,idx); 
	w[p]=min(w[p<<1],w[(p<<1)|1]);
}
void upd2(int L,int R,int p,int x,int y,int idx){
	if(L==R){
		if(y)b[L].erase(b[L].find(y));
		if(x)b[L].insert(x);
		if(!b[L].empty()) v[p]=idx-(*b[L].rbegin());
		else v[p]=998244353;
		return ;
	}
	int mid=(L+R)>>1;
	if(idx<=mid)upd2(L,mid,p<<1,x,y,idx);
	if(idx>mid)upd2(mid+1,R,(p<<1)|1,x,y,idx);
	v[p]=min(v[p<<1],v[(p<<1)|1]);
}
int get1(int L,int R,int l,int r,int p){
	if(l<=L&&R<=r){
		return w[p];
	}
	int mid=(L+R)>>1;
	int c=998244353;
	if(l<=mid)c=get1(L,mid,l,r,p<<1);
	if(mid<r)c=min(c,get1(mid+1,R,l,r,(p<<1)|1));
	return c;
}
int get2(int L,int R,int l,int r,int p){
	if(l<=L&&R<=r){
		return v[p];
	}
	int mid=(L+R)>>1;
	int c=998244353;
	if(l<=mid)c=get2(L,mid,l,r,p<<1);
	if(mid<r)c=min(c,get2(mid+1,R,l,r,(p<<1)|1));
	return c;
}
int x[N],y[N];
int main(){
	n=read(),q=read();
	for(int i=0;i<=2000005;i++){
		w[i]=v[i]=998244353;
	}
	for(int i=1;i<=n;i++){
		x[i]=read();y[i]=read();
		upd1(1,n,1,x[i],0,y[i]);
		upd2(1,n,1,y[i],0,x[i]);
	}
	int ans=0;
	while(q--){
		char opt;
		cin>>opt;
		if(opt=='U'){
			int i=read(),l=read(),r=read();
			i^=ans,l^=ans,r^=ans;
			upd1(1,n,1,0,x[i],y[i]);
			upd2(1,n,1,0,y[i],x[i]);
			x[i]=l;y[i]=r; 
			upd1(1,n,1,l,0,r);
			upd2(1,n,1,r,0,l);
		}
		else {
			int l=read(),r=read();
			l^=ans,r^=ans;
			int yl=get1(1,n,l,r,1);
			if(yl>n||yl>r)ans=0;
			else ans=get2(1,n,max(l,yl),r,1); 
			if(ans>n)ans=0;
			printf("%d\n",ans);
		}
	}
	return 0;	
}
```
