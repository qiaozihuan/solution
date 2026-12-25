[P3081 [USACO13MAR] Hill Walk G](https://www.luogu.com.cn/problem/P3081)

### 题目分析

给定 $n$ 条端点坐标为 $(x1,y1),(x2,y2)$ 线段，贝西从 $(0,0)$ 开始一直沿线段往前走，若走到当前线段末端则会掉下去，被其下面的第一条线段接住，被接住后继续沿线段往前走，直到没有线段可以接住贝西。求贝西走过的线段总数。

### 解题思路

做法：动态开点李超线段树。

先把给的 $n$ 条线段按左端点大小排序，从左到右遍历每次走到的线段 $i$（最开始从第一条线段开始走）。

每次判断线段 $i$ 后的线段 $x$ 的左端点是否小于等于线段 $i$ 的右端点（这样才能把贝西接住），且该线段当前（也就是横坐标为 $x2_i$ 时）的纵坐标不大于线段 $i$ 此时的纵坐标，不断向后遍历插入满足这两个条件的线段。

再求下一个 $i$，也就是所有插入线段中此时纵坐标最大的线段的编号，用李超线段树求得。每走一条线段就把答案累加，最后没有线段可走了（也就是 $i=0$ 时）就结束循环。

记得开 long double!

代码如下：
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e6+10,M=1e9+10,T=1e7+10;
const double eps=1e-14;
int idx,ans;
int ls[T],rs[T],id1[T];
struct Node{
	long double x,y,x1,y1;
	long double cal(long double t) const {
		long double k=(y1-y)/(x1-x),b=y-k*x;
		return k*t+b;
	}
}a[N];
bool cmp(Node n,Node m){
	return n.x<m.x;
}
bool check(int i,int j,int x){
	if(i==0) return false;
	if(j==0) return true;
	long double n=a[i].cal(x),m=a[j].cal(x);
	if(fabs(n-m)<eps) return i>j;
	return n>m;
}
void upd(int &x,int l,int r,int id){
	if(!x) x=++idx;
	int mid=(l+r)>>1;
	if(check(id,id1[x],mid)) swap(id1[x],id);
	if(check(id,id1[x],l)) upd(ls[x],l,mid,id);
	else if(check(id,id1[x],r)) upd(rs[x],mid+1,r,id);
}
void modify(int &x,int l,int r,int ql,int qr,int id){
	if(ql>r||qr<l) return;
	if(ql<=l&&qr>=r){
		upd(x,l,r,id);
		return;
	}
	if(!x) x=++idx;
	int mid=(l+r)>>1;
	if(ql<=mid) modify(ls[x],l,mid,ql,qr,id);
	if(qr>mid) modify(rs[x],mid+1,r,ql,qr,id);
}
int query(int x,int l,int r,int id){
	if(l==r) return id1[x];
	int mid=(l+r)>>1,res;
	if(id<=mid) res=query(ls[x],l,mid,id);
	else res=query(rs[x],mid+1,r,id);
	if(check(id1[x],res,id)) res=id1[x];
	return res;
}
int main(){
	int n,x,rt=0;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i].x>>a[i].y>>a[i].x1>>a[i].y1;
	sort(a+2,a+n+1,cmp);
	x=2;
	for(int i=1;i;i=query(rt,0,M,a[i].x1)){
		ans++;
		if(x<=i) x=i+1;
		while(x<=n&&a[x].x<=a[i].x1){
			if(a[x].cal(a[i].x1)<=a[i].y1) modify(rt,0,M,a[x].x,a[x].x1-1,x);
			x++;
		}
	}
	cout<<ans;
	return 0;
}
```
