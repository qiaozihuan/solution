考虑将二维上的问题转化为一维上的问题：将二维上的点 $ (x,y) $ 看作一段区间 $ [y,x] $。

那么区间查询 $ [L,R] $ 即转化为查询区间内所有被完全包含的区间的长度的最小值。

再考虑将所有的区间全部挂在右端点处考虑，用 multiset 维护所有位置作为右端点时左端点的集合。

那么查询即可转化先找一个 $ r $ 使得 $ r $ 对应的左端集合的最大值大于等于 $ L $，然后查询区间 $ [r,R] $ 内的最大值。

修改坐标直接单点修该即可。

时间复杂度 $ O(n \log n) $。

Code:
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO
} using namespace fast_IO;
const int N=5e5+10;
const int INF=2e9;

int n,m,e[N];
int x[N],y[N];
multiset<int> s[N];
struct node {
	int l,r;
	int lmax,val;
	#define ls u<<1
	#define rs u<<1|1
	#define val(u) (t[u].val)
	#define lmax(u) (t[u].lmax)
}t[N<<2];
void push_up(int u) {
	val(u)=min(val(ls),val(rs));
	lmax(u)=max(lmax(ls),lmax(rs));
	return ;
}
void build(int u,int l,int r) {
	t[u].l=l,t[u].r=r;
	if (l==r) {
		if (s[l].empty()) lmax(u)=0,val(u)=INF;
		else {
			int L=*s[l].rbegin();
			lmax(u)=L,val(u)=l-L;
		}
		return ;
	}
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
	return push_up(u);
}
void modify(int u,int p) {
	if (t[u].l==t[u].r) {
		if (s[p].empty()) lmax(u)=0,val(u)=INF;
		else {
			int L=*s[p].rbegin();
			lmax(u)=L,val(u)=p-L;
		}
		return ;
	}
	int mid=t[u].l+t[u].r>>1;
	if (p<=mid) modify(ls,p);
	else modify(rs,p);
	return push_up(u);
}
int query(int u,int l,int r) {
	if (t[u].l>=l and t[u].r<=r) return val(u);
	int mid=t[u].l+t[u].r>>1,res=INF;
	if (l<=mid) res=query(ls,l,r);
	if (r>mid) res=min(res,query(rs,l,r));
	return res;
}
int find(int u,int x) {
	if (t[u].l==t[u].r) return t[u].l;
	int mid=t[u].l+t[u].r>>1;
	if (lmax(ls)>=x) return find(ls,x);
	else return find(rs,x);
}
signed main() {
	cin>>n>>m;
	rep(i,1,n) {
		cin>>x[i]>>y[i];
		s[x[i]].insert(y[i]);
	}
	build(1,1,n);
	int lst=0;
	while (m--) {
		char op;cin>>op;
		if (op=='U') {
			int idx,a,b;cin>>idx>>a>>b;
			idx^=lst,a^=lst,b^=lst;
			s[x[idx]].erase(s[x[idx]].find(y[idx]));
			modify(1,x[idx]);
			x[idx]=a,y[idx]=b;
			s[x[idx]].insert(y[idx]);
			modify(1,x[idx]);
		} else {
			int l,r;cin>>l>>r;
			l^=lst,r^=lst;
			int pos=find(1,l);
			if (pos>r) lst=0;
			else lst=query(1,pos,r);
			cout<<lst<<endl;
		}
	}
	return (0-0);
} 
```
