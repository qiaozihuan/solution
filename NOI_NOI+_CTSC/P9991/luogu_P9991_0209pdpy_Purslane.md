# Solution

考虑区间 $[l,r]$ 中一个合法的区间 $[l',r']$，它必定夹在同一个数相邻两次出现之间（我们默认 $l-1$ 和 $r+1$ 都出现一次）。这时候如果一个数相邻两次出现是 $p_1$ 和 $p_2$，则区间长度可以最大做到 $p_2-p_1-1$，而且这时候一定满足要求。

考虑分类讨论，假设每个位置相同数上一次出现位置是 $lst_i$。（我们分别考虑枚举 $l \le i \le r$）

1. $lst_i \ge l$，则可以做到 $i-lst_i-1$。这个和 $l$ 无关，我们可以算出来。把每个点在二维平面上描出 $(lst_i,i)$ 这些点，事实上我们就是求横坐标在大于等于 $l$，纵坐标小于等于 $r$ 的矩形内的权值最大值。
2. $lst_i < l$。这些数可以做到 $i-l$。我们批量找出这样的 $i$。事实上，还是二维数点，平面上描出 $(lst_i,i)$，我们查询横坐标小于等于 $l-1$，纵坐标在 $[l,r]$ 中的点的权值（就是 $i$ ）的最大值。
3. 这个数在区间里面没有后继。非常简单，全部翻转一次变成情况 $2$。

这些矩形有一个特点：它们一边贴着坐标轴。因此可以扫描线。

这时候你发现你被卡常了。然后你发现第一种基本上就是二维数点改不了，那我们尝试把情况 2 变成线性。

非常简单，我们从右往左扫描，本质上就是求每个位置左边第一个没有被删除的数。直接上并查集即可。

我爱 Easy Round。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e6+10;
int n,m,a[MAXN],lst[MAXN],cur[MAXN],l[MAXN],r[MAXN],ans[MAXN],len[MAXN],rev[MAXN];
int mx[MAXN<<2];
vector<pair<int,int>> qr1[MAXN],qr2[MAXN],upd[MAXN];
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
inline int read(void) {
	char ch=getchar();
	int s=0;
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') s=(s<<1)+(s<<3)+(ch^48),ch=getchar();
	return s;	
}
void build(int k,int l,int r) {
	if(l==r) return rev[l]=k,void();
	build(lson,l,mid),build(rson,mid+1,r);
	return ;
}
void update(const int pos,const int v) {
	int k=rev[pos];
	while(k) {
		if(mx[k]>v) break;
		mx[k]=v,k>>=1;	
	}
	return ;	
}
int nxt[MAXN];
int find(int k) {return (nxt[k]==k)?k:(nxt[k]=find(nxt[k]));}
void solve(int op=0) {
	memset(cur,0,sizeof(cur));
	if(op) ffor(i,0,n) qr2[i].clear();
	ffor(i,1,m) qr2[l[i]].push_back({r[i],i});
	ffor(i,1,n) nxt[i]=i;
	roff(i,n,1) {
		if(cur[a[i]]) nxt[cur[a[i]]]=cur[a[i]]-1;
		cur[a[i]]=i;
		for(auto pr:qr2[i]) {
			int r=pr.first,id=pr.second;
			int R=find(r);
			ans[id]=max(ans[id],R-i);
		}
	}
	return ;
}
int query(const int k,const int l,const int r,const int x,const int y) {
	if(x<=l&&r<=y) return mx[k];
	if(y<=mid) return query(lson,l,mid,x,y);
	if(x>mid) return query(rson,mid+1,r,x,y);
	return max(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	n=read(),m=read(); ffor(i,1,n) a[i]=read();
	build(1,1,n);
	ffor(i,1,n) lst[i]=cur[a[i]],cur[a[i]]=i,len[i]=i-lst[i]-1,upd[lst[i]].push_back({i,i});
	ffor(i,1,m) l[i]=read(),r[i]=read(),qr1[r[i]].push_back({l[i],i});
	ffor(i,1,n) {
		if(lst[i]) update(lst[i],len[i]);
		for(auto pr:qr1[i]) ans[pr.second]=max(ans[pr.second],query(1,1,n,pr.first,i));
	}
	solve();
	memset(cur,0,sizeof(cur)),memset(mx,0,sizeof(mx));
	ffor(i,0,n) upd[i].clear(),qr2[i].clear();
	ffor(i,1,n) if(n-i+1>=i) swap(a[i],a[n-i+1]);
	ffor(i,1,n) lst[i]=cur[a[i]],cur[a[i]]=i,upd[lst[i]].push_back({i,i});
	ffor(i,1,m) {int L=n+1-r[i],R=n+1-l[i]; l[i]=L,r[i]=R;}
	solve(1);
	ffor(i,1,m) printf("%d\n",ans[i]);
	return 0;
}
```
