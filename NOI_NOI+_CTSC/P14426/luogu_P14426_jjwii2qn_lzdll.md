## 思路
首先我们按照 $x$ 排序，然后我们要求出 $i<j,y_i<y_j$ 且不存在 $k\in (i,j)$ 使得 $y_k\in(y_i,y_j)$ 的 $(i,j)$ 二元组个数。

我们考虑如何求这个。这东西用线段树直接维护不好维护，考虑分治。对于 $[l,r]$ 这个区间，区间中点 $mid=\left\lfloor \frac{l+r}{2} \right\rfloor$，则 $[l,mid]$ 和 $[mid+1,r]$ 这两个区间的贡献可以递归下去计算，我们只需求出跨越左右的区间个数。

对于左边的每个点 $A$，求出 $v_A$ 表示 $[A,mid]$ 中 $y$ 坐标**大于** $y_A$ 的**最小值**。对于右边的每个点 $B$，求出 $v_B$  表示 $[mid+1,B]$ 中 $y$ 坐标**小于** $y_B$ 的**最大值**。




$A$ 是左边的点，$B$ 是右边的点。根据我们的假设，有：

$$v_A>y_A\\v_B<y_B$$

注意上面是前提，而同时满足以下条件的二元组会被统计：

$$v_B<y_A\\y_B<v_A$$

因为 $[A,B]$ 之间不能有别的点的 $y$ 坐标在 $[Y_A,Y_B]$ 之间，所以左边的点 $y$ 坐标都要在 $y_B$ 上面，右边的点 $y$ 坐标都要在 $y_A$ 下面。

然后就变成类似二维数点的东西了，使用树状数组即可。先按照第一维排序，另一维用树状数组维护。

然后上面没有保证 $y_A<y_B$。若 $y_A>y_B$，根据我们的前提，有 $v_A>y_A>y_B>v_B$，此时一定会满足条件。我们现在考虑把 $y_A>y_B$ 的情况减掉，这种情况是简单的，直接求全局的逆序对个数。

时间复杂度 $\mathcal O(n\log^2n)$，注意分治里边不要使用 `memset` 赋值。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define R(x) x=read()
using namespace std;
inline int read() {
	int x=0,y=1;
	char e=getchar();
	while(e<'0'||e>'9') {
		if(e=='-')y=-1;
		e=getchar();
	}
	while(e>='0'&&e<='9') {
		x=(x<<1)+(x<<3)+(e^'0');
		e=getchar();
	}
	return x*y;
}
const int N=200005,inf=0x3f3f3f3f3f3f3f3f;
int n,ans;
struct node {int x,y;} a[N];
bool cmp(node A,node B) {return A.x<B.x;}
int yy[N];
struct ttt {int x,y,id;} q[N];
bool ccf(ttt A,ttt B) {	return A.x<B.x;}
set<int>s;
int t[N];
#define lb(x) (x&(-x))
int ask(int x) {
	int res=0;
	while(x) res+=t[x],x-=lb(x);
	return res;
}
void add(int x,int k) {
	while(x<N) t[x]+=k,x+=lb(x);
}
void solve(int l,int r) {
	if(r<=l) return ;
	int mid=(l+r)>>1;
	int tot=0;
	s.clear(),s.insert(n+1);
	for(int i=mid; i>=l; --i) {
		q[++tot]= {a[i].y,*s.upper_bound(a[i].y),0};
		s.insert(a[i].y);
	}
	s.clear(),s.insert(0);
	for(int i=mid+1; i<=r; ++i) {
		q[++tot]= {*(--s.upper_bound(a[i].y)),a[i].y,1};
		s.insert(a[i].y);
	}
	sort(q+1,q+1+tot,ccf);
	for(int i=1; i<=tot; ++i) {
		if(q[i].id==0) ans+=ask(q[i].y-1);
		else add(q[i].y,1);
	}
	for(int i=1; i<=tot; ++i) if(q[i].id) add(q[i].y,-1);
	solve(l,mid),solve(mid+1,r);
}
signed main() {
	R(n);
	for(int i=1; i<=n; ++i) {
		R(a[i].x),R(a[i].y);
		yy[i]=a[i].y;
	}
	sort(yy+1,yy+1+n);
	for(int i=1; i<=n; ++i) {
		a[i].y=lower_bound(yy+1,yy+1+n,a[i].y)-yy;
	}
	sort(a+1,a+1+n,cmp);
	solve(1,n);
	for(int i=1; i<=n; ++i) {
		ans-=ask(n)-ask(a[i].y-1);
		add(a[i].y,1);
	}
	cout<<ans;
	return 0;
}
```
