# 思路
通过观察可以发现答案为每一个数能与之前的数能形成的逆序对数量的最大值，所以考虑维护每一个数逆序对的数量，然后再观察可以发现一个数能组成的逆序对数量为 $val_i=i-\sum_{j=1}^{i}(a_j\leq a_i)$ 并且我们可以发现如果一个数能组成的逆序对数量最多那么它后面一定每一任何一个数小于等于它，因为如果存在 $a_j\leq a_i,j>i$ 那么一定有 $\sum (a_x\leq a_i)\geq \sum(a_x\leq a_j)$ 又由于 $j>i$ 所以 $val_i<val_j$。

有了此结论就可以考虑用一颗权值线段树维护 $a_i=x$ 中 $val_i$ 最大的那一个，我们可以发现柿子为 $\max(id_x)-\sum(a_i\leq x)$ 所以我们考虑用一个 set 来维护每一个数出现的最后的位置，每次加入一个数 $x$ 就将 $x\sim Max$ 都减一然后将当前的最大的下标更新，而删除时就是反过来而已。

但是有人会发现一个问题如果 $x\sim Max$ 中有一个数并未在 $i$ 之后出现过但是也将它减了一不会出问题吗？答案是不会的，因为有了上面的结论可以知道如果 $x\sim Max$ 中有一个数并未在 $i$ 之后出现过就一定不可能是最大值，所以对我们的最大值取值并无影响，知道我们将 $i$ 删除时又会将 $x\sim Max$ 加一便可以抵消掉之前不该减的从而又成为正确答案了。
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
#define int long long
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
const int bufsize = 230005;
char buf[bufsize], *f1, *f2;
#define getchar() (f1 == f2 && (f2 = buf + fread(f1 = buf, 1, bufsize, stdin)) == buf? EOF: *f1++)
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=1e6+10;
int n,q;
int a[N];
struct node{
	int l,r;
	int Max,tag;
}tr[N<<2];
void up(int x) {
	tr[x].Max=max(tr[x<<1].Max,tr[x<<1|1].Max);
}
void down(int x) {
	if(tr[x].tag) {
		tr[x<<1].tag+=tr[x].tag;
		tr[x<<1|1].tag+=tr[x].tag;
		tr[x<<1|1].Max+=tr[x].tag;
		tr[x<<1].Max+=tr[x].tag;
		tr[x].tag=false;
	}
}
void build(int u,int l,int r) {
	tr[u]={l,r};
	if(l==r) return ;
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
}
void modify(int u,int l,int r,int k) {
	if(tr[u].l>=l&&tr[u].r<=r) {
		tr[u].Max+=k;
		tr[u].tag+=k;
		return ;
	}
	int mid=tr[u].l+tr[u].r>>1;
	down(u);
	if(mid>=l) modify(u<<1,l,r,k);
	if(mid<r) modify(u<<1|1,l,r,k);
	up(u);
}
int m;
set<int>s[N];
int v[N],idx;
void add(int val,int x) {//加入
	modify(1,x,m,-1);
	if(s[x].size()) modify(1,x,x,-*s[x].rbegin());
	s[x].insert(val);
	modify(1,x,x,*s[x].rbegin());
}
void del(int val,int x) {//删除
	modify(1,x,m,1);
	if(s[x].size()) modify(1,x,x,-*s[x].rbegin());
	s[x].erase(val);
	if(s[x].size()) modify(1,x,x,*s[x].rbegin());
}
vector<pair<int,int>>ss;
void solve() {
	in(n),in(q);
	rep(i,1,n) in(a[i]),v[++idx]=a[i];
	rep(i,1,q) {
		int x,k;
		in(x),in(k);
		x++;
		ss.pb({x,k});
		v[++idx]=k;
	}
	sort(v+1,v+1+idx);
	m=unique(v+1,v+1+idx)-v-1;
	rep(i,1,n) a[i]=lower_bound(v+1,v+1+m,a[i])-v;
	vector<pair<int,int>>kk;
	for(auto to:ss) kk.pb({to.first,lower_bound(v+1,v+1+m,to.second)-v});
	build(1,1,m);
	rep(i,1,n) add(i,a[i]);
	for(auto to:kk) {
		del(to.first,a[to.first]);
		a[to.first]=to.second;
		add(to.first,a[to.first]);
		printf("%lld\n",tr[1].Max);
	}
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
