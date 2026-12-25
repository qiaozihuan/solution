# 前言
好题。
# 思路
首先发现如果两个数不互质那么一定至少有一个质因数既属于第 $1$ 个也属于第 $2$ 个，所以我们考虑对于 $l\sim r$ 中看是否出现过相同的质因数，发现 $a_i$ 比较小所以考虑将每一个数拆成它的质因数然后只需要对于每一个数查找其前面与它相同的且最接近于它的数的下标是否在 $l\sim r$ 之中（如果不会[可以看一下这道题](https://www.luogu.com.cn/problem/P3901)）。

有了这种思路我们就考虑如何实现，发现我们只需要满足 $\max(pre_{a_{l,j}}\sim pre_{a_{r,k}})\leq l$ 即可这里用 $a_{i,j}$ 表示第 $i$ 个数的第 $j$ 个质因子，$pre_{x}$ 表示 $x$ 的前面第一个等于 $x$ 的位置。

对于每一次修改，发现只会有两个位置的值发生改变，但是要分类讨论一下。

- 如果当前是将 $x$ 删除，假设当前的质因子为 $j$，那么要将 $x$ 的 $j$ 所在的位置改成 $0$ 再将 $x$ 之后的第一个也拥有质因子 $j$ 的位置的最大值改为 $x$ 之前的第一个又拥有 $j$ 这个质因子的位置。
- 如果将 $x$ 加入，其实差不多，就是将当前位置改为 $x$ 之前第一个有 $j$ 这个质因子的位置，再将 $x$ 之后第一个有 $j$ 这个质因子的位置的值改为 $x$。

上述的实现也只需要用一个 set 找前驱与后记即可。

统计答案也很简单就是看 $l\sim r$ 之中的最大值是否在 $l$ 及之后，直接用线段树维护即可。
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
const int N=1e6+10;
int v[N][10],idx[N];
set<int>s[N];
int n,q,l[N],r[N];
vector<int>ve[N];
struct node{
	int l,r;
	int Max;
}tr[40000100];
il void build(int u,int l,int r) {
	tr[u]={l,r};
	if(l==r) return ;
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
}
void up(int x) {
	tr[x].Max=max(tr[x<<1].Max,tr[x<<1|1].Max);
}
il void modify(int u,int x,int k) {
	if(tr[u].l==tr[u].r) {
		tr[u].Max=k;
		return ;
	}
	int mid=tr[u].l+tr[u].r>>1;
	if(mid>=x) modify(u<<1,x,k);
	else modify(u<<1|1,x,k);
	up(u);
}
il int Ans(int u,int l,int r) {
	if(tr[u].l>=l&&tr[u].r<=r) {
		return tr[u].Max;
	}
	int mid=tr[u].l+tr[u].r>>1,ans=0;
	if(mid>=l) ans=Ans(u<<1,l,r);
	if(mid<r) ans=max(Ans(u<<1|1,l,r),ans);
	return ans;
}
int x;
int a[N];
int vis[N];
void solve() {
	in(n),in(q);
	rep(i,2,n) {
		if(!vis[i]) {
			v[i][++idx[i]]=i;
			ve[i].pb(i);
			rep(j,2,n/i) {
				vis[i*j]=1;
				v[i*j][++idx[i*j]]=i;
				ve[i*j].pb(i);
			}
		} 
	}
	int cc=1;
	rep(i,1,n) {//将 i 拆成 i 的质因子为了快速修改
		l[i]=cc;
		cc+=idx[i];
		r[i]=cc-1;
	}
	build(1,1,r[n]);
	while(q--) {
		char opt;
		cin>>opt;
		if(opt=='S') {
			int x;
			in(x);
			if(a[x]) {
				rep(j,1,idx[x]) {
					int to=v[x][j];
					auto it=s[to].find(x);
					if(s[to].size()==1) {
						s[to].erase(it);
						continue;
					}
					int p=false;
					if(it!=s[to].begin()) {
						it--;
						p=l[*it]+lower_bound(ve[*it].begin(),ve[*it].end(),to)-ve[*it].begin();
						modify(1,l[x]+j-1,0);
						it++;
					}
					auto itr=s[to].end();
					itr--;
					if(it!=itr) {
						it++;
						int kk=lower_bound(ve[*it].begin(),ve[*it].end(),to)-ve[*it].begin();
						modify(1,l[*it]+kk,p);
						it--;
					}
					s[to].erase(it);
				}
			}else {
				rep(j,1,idx[x]) {
					int to=v[x][j];
					if(s[to].size()==0) {
						s[to].insert(x);
						continue;
					}
					auto it=s[to].lower_bound(x);
					int p=false;
					if(it!=s[to].begin()) {
						it--;
						p=*it;
						int kk=lower_bound(ve[*it].begin(),ve[*it].end(),to)-ve[*it].begin();
						modify(1,l[x]+j-1,l[*it]+kk);
						it++;
					}
					auto itr=s[to].end();
					if(it!=itr) {
						int kk=lower_bound(ve[*it].begin(),ve[*it].end(),to)-ve[*it].begin();
						modify(1,l[*it]+kk,l[x]+j-1);
					}
					s[to].insert(x);
				}
			}
			a[x]^=1;
		}else {
			int l1,r1;
			in(l1),in(r1);
			int Max=Ans(1,l[l1],r[r1]);
			if(Max>=l[l1]) puts("DA");
			else puts("NE");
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
