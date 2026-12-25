# 思路
首先我们发现如果能确定一维的值，那么直接在一个 set 中二分即可，因为上述思路我们考虑先确定 $b$ 的值，首先对于一个学生假设他的值为 $x,y$ 那么我们对于每一个 $y$ 值都维护一个 set，那么首先我们需要看 $s_y$ 中有没有合法的，如果有就输出，否则我们可以通过二分答案求出第一个使得 $max(mx_{y+1}\sim mx_{res})\geq x$ 的位置 $res$（这里的 $mx_i$ 表示第二维为 $i$ 中的第一维的最大值），这里我们只需要维护一棵线段树即可，线段树上二分不难求出 $res$，最后我们再在 $s_{res}$ 中找到第一个大于等于 $x$ 的点的下标即可。
# 代码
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
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
int n;
const int N=2e5+10,inf=2e9;
gp_hash_table<int,int>mp;
multiset<pair<int,int>>se[N];
int arr[N],idx;
struct node{
	int l,r;
	int mx;
}tr[N<<2];
struct nodes{
	char opt;
	int a,b;
}s[N];
void build(int u,int l,int r) {
	tr[u]={l,r};
	if(l==r) return;
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
}
void up(int x) {
	tr[x].mx=max(tr[x<<1].mx,tr[x<<1|1].mx);
}
int Ans(int u,int l,int r) {
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].mx;
	int mid=tr[u].l+tr[u].r>>1,res=0;
	if(mid>=l) res=Ans(u<<1,l,r);
	if(mid<r) res=max(res,Ans(u<<1|1,l,r));
	return res;
}
void modify(int u,int x,int y) {
	if(tr[u].l==tr[u].r) {
		tr[u].mx=max(tr[u].mx,y);
		return ;
	}
	int mid=tr[u].l+tr[u].r>>1;
	if(mid>=x) modify(u<<1,x,y);
	else modify(u<<1|1,x,y);
	up(u);
}
int Ans2(int u,int l,int r,int k) {
	if(tr[u].mx<k||tr[u].r<l||tr[u].l>r) return false;
	if(tr[u].l==tr[u].r) return tr[u].l;
	int mid=tr[u].l+tr[u].r>>1;
	int res=Ans2(u<<1,l,r,k);
	if(res) return res;
	return Ans2(u<<1|1,l,r,k);
}
int brr[N],ma[N],mpp[N],idx1;
void solve() {
	in(n);
	int idx=0;
	rep(i,1,n) {
		cin>>s[i].opt;
		if(s[i].opt=='P') {
			in(s[i].a);
			s[i].a=ma[s[i].a];
		}else in(s[i].a),in(s[i].b),arr[++idx]=s[i].b,ma[++idx1]=i,mpp[i]=idx1;
	}
	sort(arr+1,arr+1+idx);
	int mm=unique(arr+1,arr+1+idx)-arr-1;
	rep(i,1,n) if(s[i].opt!='P') {
		s[i].b=lower_bound(arr+1,arr+1+mm,s[i].b)-arr;
	}
	build(1,1,mm);
	rep(i,1,n) {
		if(s[i].opt=='P') {
			int xx=s[s[i].a].a,yy=s[s[i].a].b;
			int res=0,mx=inf;
			if(se[yy].size()>1) {
				auto to=se[yy].lower_bound({xx,-inf});
				while(to!=se[yy].end()&&to->second==s[i].a) {
					to++;
				}
				if(to!=se[yy].end()) {
					res=to->second;
					mx=to->first;
					printf("%lld\n",mpp[res]);
					continue;
				}
			}
			if(Ans(1,yy+1,mm)<xx) {
				puts("NE");
				continue;
			}
			int res1=Ans2(1,yy+1,mm,xx);
			auto it=se[res1].lower_bound({xx,-inf});
			if(it!=se[res1].end()) {
				if(mx>(it->first)) {
					mx=it->first;
					res=it->second;
				}
			}
			if(mx==inf) puts("NE");
			else printf("%lld\n",mpp[res]);
		}else {
			se[s[i].b].insert({s[i].a,i});
			modify(1,s[i].b,s[i].a);
		}
	}
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
