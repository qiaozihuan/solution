考虑整体二分。

二分天数，问题转化为矩形加矩形求和，这个可以使用二维树状数组快速解决。

整体二分部分，可以将 $[l,mid]$ 区间内的日期加入，将所有询问分为两类（仍然能盈利和不能盈利），分别递归至两边。

总复杂度 $O(q\log t\log n\log m)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define lowbit(i) (i&(-i))
using namespace std;
int a[505][505];
struct bit{
	int f[505][505];
	void change(int x,int y,int z){
		for(int i=x;i<=500;i+=lowbit(i)){
			for(int j=y;j<=500;j+=lowbit(j)){
				f[i][j]+=z;
			}
		}
	}
	int qqq(int x,int y){
		int ans=0;
		for(int i=x;i;i-=lowbit(i)){
			for(int j=y;j;j-=lowbit(j)){
				ans+=f[i][j];
			}
		}
		return ans;
	}
	int qry(int xl,int xr,int yl,int yr){
		return qqq(xr,yr)-qqq(xl-1,yr)-qqq(xr,yl-1)+qqq(xl-1,yl-1);
	}
}tree;
int ans[50005];
struct node{
	int xl,xr,yl,yr,b,pos;
}qry[50005];
struct modify{
	int p;
	vector<int> x;
	vector<int> y;
	vector<int> z;
}day[50005];
void add(modify tmp){
	for(int i=0;i<tmp.p;i++){
		tree.change(tmp.x[i],tmp.y[i],tmp.z[i]);
	}
}
void del(modify tmp){
	for(int i=0;i<tmp.p;i++){
		tree.change(tmp.x[i],tmp.y[i],-tmp.z[i]);
	}
}
void solve(int l,int r,int ql,int qr){
//	cout<<l<<" "<<r<<" "<<ql<<" "<<qr<<"\n";
//	for(int i=ql;i<=qr;i++) cout<<qry[i].pos<<" ";
//	cout<<"\n";
	if(l==r){
		add(day[l]);
		for(int i=ql;i<=qr;i++){
			ans[qry[i].pos]=l;
		}
		return ;
	}
	int mid=(l+r)>>1;
	for(int i=l;i<=mid+1;i++) add(day[i]);
	vector<node> f1,f2;
	for(int i=ql;i<=qr;i++){
		if(tree.qry(qry[i].xl,qry[i].xr,qry[i].yl,qry[i].yr)<qry[i].b) f1.push_back(qry[i]);
		else f2.push_back(qry[i]);
	}
	for(int i=l;i<=mid+1;i++) del(day[i]);
	int midp=0,it=ql-1;
	for(auto v:f1) qry[++it]=v; midp=it;
	for(auto v:f2) qry[++it]=v;
	solve(l,mid,ql,midp),solve(mid+1,r,midp+1,qr);
}
signed main(){
	int n,m; cin>>n>>m;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>a[i][j],tree.change(i,j,a[i][j]);
	int q; cin>>q;
	for(int i=1;i<=q;i++){
		cin>>qry[i].xl>>qry[i].yl>>qry[i].xr>>qry[i].yr>>qry[i].b;
		qry[i].pos=i;
	}
	int t; cin>>t;
	for(int i=1;i<=t;i++){
		cin>>day[i].p;
		for(int j=1;j<=day[i].p;j++){
			int X,Y,Z; cin>>X>>Y>>Z;
			day[i].x.push_back(X);
			day[i].y.push_back(Y);
			day[i].z.push_back(-Z);
		}
	}
	solve(0,t,1,q);
	for(int i=1;i<=q;i++){
		if(ans[i]==t) cout<<-1<<" ";
		else cout<<ans[i]<<" ";
	}
	return 0;
}
```
