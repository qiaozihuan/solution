# 前言
没脑子题。
# 思路
首先我们发现如果对于一个区间去求有多少个点不太好求，所以考虑计算每一个点能对那些询问区间产生贡献，我们考虑定义 $l_i,r_i$ 表示 $i$ 左边和右边第一个使得 $x_{l_i}\geq x_i,y_{l_i}\geq y_i$ 的点，那么我们考虑如何求出这个东西，首先我们发现这个式子就是一个三维偏序，即 $i<j,x_i\leq x_j,y_i\leq y_j$ 那么我们只需要跑两遍三维偏序就可以求出 $l_i,r_i$，然后考虑求 $i$ 的贡献我们发现但询问区间满足 $l_i<l\leq i,i\leq r<r_i$ 时 $i$ 对此询问有贡献，所以考虑离线之后转成差分即可。
# 代码
因为是 $O(n{\log^2{n}})$ 的所以略需卡常。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    while (ch < '0' || ch > '9') {ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
}
int T=1;
const int N=1e6+10;
struct node{
	int x,y;
	int id;
}s[N];
bool cmp(node a,node b) {
	return a.x>b.x;
}
int tr[N];
int lowbit(int x) {
	return x&-x;
}
void add(int x,int k) {
	x=1000001-x;
	for(;x<=1000001;x+=lowbit(x)) tr[x]=max(tr[x],k);
}
int Ans(int x) {
	x=1000001-x;
	int res=0;
	for(;x;x-=lowbit(x)) res=max(res,tr[x]);
	return res;
}
void clr(int x) {
	x=1000001-x;
	for(;x<=1000001;x+=lowbit(x)) tr[x]=false;
}
void add1(int x,int k) {
	x=1000001-x;
	for(;x<=1000001;x+=lowbit(x)) tr[x]=min(tr[x],k);
}
int Ans1(int x) {
	x=1000001-x;
	int res=1e18;
	for(;x;x-=lowbit(x)) res=min(res,tr[x]);
	return res;
}
void clr1(int x) {
	x=1000001-x;
	for(;x<=1000001;x+=lowbit(x)) tr[x]=1e18;
}
int vl[N],vr[N];
il void cdq(int l,int r) {
	if(l==r) return;
	int mid=l+r>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	stable_sort(s+l,s+mid+1,cmp);
	stable_sort(s+mid+1,s+r+1,cmp);
	int j=l;
	rep(i,mid+1,r) {
		while(s[j].x>=s[i].x&&j<=mid) {
			add(s[j].y,s[j].id);
			j++;
		}
		vl[s[i].id]=max(vl[s[i].id],Ans(s[i].y));
	}
	rep(x,l,j-1) clr(s[x].y);
}
il void cdq1(int l,int r) {
	if(l==r) return;
	int mid=l+r>>1;
	cdq1(l,mid);
	cdq1(mid+1,r);
	stable_sort(s+l,s+mid+1,cmp);
	stable_sort(s+mid+1,s+r+1,cmp);
	int j=l;
	rep(i,mid+1,r) {
		while(s[j].x>=s[i].x&&j<=mid) {
			add1(s[j].y,s[j].id);
			j++;
		}
		vr[s[i].id]=min(vr[s[i].id],Ans1(s[i].y));
	}
	rep(x,l,j-1) clr1(s[x].y);
}
bool cmp1(node a,node b) {
	return a.id>b.id;
}
struct nodes{
	int l,r,r1,v;
	int id;
	friend bool operator<(const nodes&a,const nodes&b) {
		if(a.l!=b.l) return a.l<b.l; 
		return a.id<b.id;
	}
}qr[N*4];
int idx;
int ans[N];
int tt[N],n,q;
void pl(int x,int k) {
	for(;x<=1000001;x+=lowbit(x)) tt[x]+=k;
}
int aa(int x) {
	int res=0;
	for(;x;x-=lowbit(x)) res+=tt[x];
	return res;
}
void solve() {
	in(n),in(q);
	rep(i,1,n) in(s[i].x),s[i].id=i;
	rep(i,1,n) in(s[i].y);
	cdq(1,n);
	memset(tr,0x3f,sizeof tr);
	rep(i,1,n) vr[i]=n+1;
	sort(s+1,s+1+n,cmp1);
	cdq1(1,n);
	rep(i,1,n) vl[i]++,vr[i]--;
	rep(i,1,q) in(qr[i].l),in(qr[i].r),qr[i].id=i;
	idx=q;
	rep(i,1,n) {
		qr[++idx]={vl[i],i,vr[i],1,0};
		qr[++idx]={i+1,i,vr[i],-1,0};
	}
	sort(qr+1,qr+1+idx);
	rep(i,1,idx) {
		if(qr[i].id) {
			ans[qr[i].id]+=aa(qr[i].r); 
		}else {
			pl(qr[i].r,qr[i].v);
			pl(qr[i].r1+1,-qr[i].v);
		}
	}
	rep(i,1,q) printf("%d\n",ans[i]);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
