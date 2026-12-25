前置知识：双指针，树状数组求逆序对，线段树，扫描线。

考虑逆序对个数在 $c$ 到 $d$ 之间的区间的分布。

考虑一个基本事实：当区间右端点 $r$ 固定时，区间逆序对个数一定随左端点的减小而减小。

将区间视为二维平面上的点，左端点和右端点分别看作横坐标和纵坐标，则满足条件的区间组成的图形为若干个宽为 $1$ 的矩形的并（如下图）。

![](https://cdn.luogu.com.cn/upload/image_hosting/o8ma66eb.png)

通过树状数组和双指针可以得出，对于每个右端点，其左端点的范围，进而知道每个矩形的信息。

树状数组和双指针的代码：

```cpp
void init(){//其中 B1 和 B2 是两颗树状数组。
	B1.clear(),B2.clear();
	int l=1,r=1;
	int cnt1=0,cnt2=0;
	for(int i=1;i<=n;i++){
		cnt1+=B1.sz-B1.sum(a[i]);
		cnt2+=B2.sz-B2.sum(a[i]);
		B1.add(a[i]);
		B2.add(a[i]);
		while(cnt1>d){
			B1.del(a[l]);
			cnt1-=B1.sum(a[l]-1);
			l++;
		}
		while(cnt2>=c){
			B2.del(a[r]);
			cnt2-=B2.sum(a[r]-1);
			r++;
		}
		L[i]=l,R[i]=r-1;
	}
}
```

对于一个询问，即询问区间右下角的矩形面积并（如下图）。

![](https://cdn.luogu.com.cn/upload/image_hosting/2bktif41.png)

考虑询问离线，按右端点排序并进行扫描线，线段树维护一个序列，每次扫过一个矩形，若矩形的横坐标在 $x$ 到 $y$ 之间，则在区间 $[x,y]$ 增加 $1$（如下图）。

![](https://cdn.luogu.com.cn/upload/image_hosting/g6yntrqe.png)

询问区间 $l,r$ 的答案就是扫描线扫到 $r$ 时，线段树维护的序列中区间 $[l,r]$ 的和（如下图）。

![](https://cdn.luogu.com.cn/upload/image_hosting/z4luj9dz.png)

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int V=5e5;
int n,c,d,a[500005];
int L[500005],R[500005];
struct bit{
	int c[500005],sz;
	void clear(){
		sz=0;
		memset(c,0,sizeof(c));
	}
	void add(int x){
		sz++;
		for(int i=x;i<=V;i+=i&-i) c[i]++;
	}
	void del(int x){
		sz--;
		for(int i=x;i<=V;i+=i&-i) c[i]--;
	}
	int sum(int x){
		int res=0;for(int i=x;i>=1;i-=i&-i) res+=c[i];
		return res;
	}
}B1,B2;
void init(){
	B1.clear(),B2.clear();
	int l=1,r=1;
	int cnt1=0,cnt2=0;
	for(int i=1;i<=n;i++){
		cnt1+=B1.sz-B1.sum(a[i]);
		cnt2+=B2.sz-B2.sum(a[i]);
		B1.add(a[i]);
		B2.add(a[i]);
		while(cnt1>d){
			B1.del(a[l]);
			cnt1-=B1.sum(a[l]-1);
			l++;
		}
		while(cnt2>=c){
			B2.del(a[r]);
			cnt2-=B2.sum(a[r]-1);
			r++;
		}
		L[i]=l,R[i]=r-1;
	}
}
vector<pair<int,int>> Qry[500005];
int ans[500005];
struct node{
	int l,r,sum,tag;
}t[2000005];
void pushup(int p){
	t[p].sum=t[p*2].sum+t[p*2+1].sum;
}
void func(int p,int v){
	t[p].tag+=v;
	t[p].sum+=v*(t[p].r-t[p].l+1);
}
void pushdown(int p){
	int tmp=t[p].tag;
	t[p].tag=0;
	func(p*2,tmp);
	func(p*2+1,tmp);
}
void build(int p,int l,int r){
	t[p].l=l,t[p].r=r;
	if(l==r) return;
	int mid=(t[p].l+t[p].r)/2;
	build(p*2,l,mid);
	build(p*2+1,mid+1,r); 
}
void modify(int p,int l,int r){
	if(l<=t[p].l&&t[p].r<=r){
		func(p,1);
		return;
	}
	pushdown(p);
	int mid=(t[p].l+t[p].r)/2;
	if(mid>=l) modify(p*2,l,r);
	if(mid<r) modify(p*2+1,l,r);
	pushup(p);
}
int query(int p,int l,int r){
	if(l<=t[p].l&&t[p].r<=r){
		return t[p].sum;
	}
	pushdown(p);
	int mid=(t[p].l+t[p].r)/2,res=0;
	if(mid>=l) res+=query(p*2,l,r);
	if(mid<r) res+=query(p*2+1,l,r);
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>c>>d;
	for(int i=1;i<=n;i++) cin>>a[i];
	init();
	int q;cin>>q;
	for(int i=1;i<=q;i++){
		int l,r;
		cin>>l>>r;
		Qry[r].push_back({l,i});
	}
	build(1,1,n);
	for(int i=1;i<=n;i++){
		if(L[i]<=R[i]) modify(1,L[i],R[i]);
		for(auto x:Qry[i]){
			ans[x.second]=query(1,x.first,i);
		}
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
