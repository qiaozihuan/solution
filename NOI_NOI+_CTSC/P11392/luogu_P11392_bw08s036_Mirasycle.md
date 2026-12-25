支配对好题。

对于第一次跳跃的 $(i,j)$ 进行考虑，根据题目的跳跃约束条件 $j-i\le k-j$，我们其实是希望其间距尽可能小。同时题目要求最大化 $a_i+a_j+a_k$，我们肯定是希望 $a_i+a_j$ 尽可能大。在这两个条件之下，我们可以发现对于 $(l,r)$，如果存在 $l\le i < j\le r$，满足 $a_i+a_j\ge a_l+a_r$，这个时候 $(l,r)$ 是没有用的，因为任何时候都可以将 $(l,r,k)$ 替换为 $(i,j,k)$ 这个调整是不劣的，因为 $(i,j)$ 在区间间距和权值两个维度都比 $(l,r)$ 优秀。

所以我们其实是要找出所有点对 $(l,r)$ 满足，$\max\limits_{l<i<r} a_i< \min(a_l,a_r)$。这个条件等价于建立小根笛卡尔树之后，某个点管辖的区间为 $[l+1,r-1]$。由笛卡尔树的节点数可知，这样子的有效点对是 $O(n)$ 对的。具体来说，可以正反做两遍单调栈来找到所有支配对。

确定前两个点的最优二元组之后，第三个点 $k$ 需要满足 $k\ge 2\times j-i$。

对于区间询问转化为扫描线，用线段树下标为 $k$ 的线段树维护区间 $\max a_i+b_i$，同时支持对于 $a_i$ 进行 chkmax。

时间复杂度 $O(n\log n)$。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=5e5+10;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
vector<int> ad[maxn];
vector<pair<int,int> > q[maxn];
int c[maxn],st[maxn],ans[maxn],n,Q,top;
struct SegmentTree{
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define mid (l+r>>1)
	int b[maxn<<2],val[maxn<<2],tag[maxn<<2];
	void pushup(int p){
		b[p]=max(b[ls],b[rs]);
		val[p]=max(val[ls],val[rs]);
	}
	void upd(int p,int v){
		val[p]=max(val[p],v+b[p]); 
		tag[p]=max(tag[p],v);
	}
	void pushdown(int p){
		if(!tag[p]) return ;
		upd(ls,tag[p]); upd(rs,tag[p]); tag[p]=0;
	}
	void build(int p,int l,int r){
		val[p]=tag[p]=b[p]=0;
		if(l==r){ b[p]=c[l]; return ; }
		build(ls,l,mid); build(rs,mid+1,r);
		pushup(p); 
	}
	void modify(int p,int l,int r,int ql,int qr,int v){
		if(ql<=l&&r<=qr){ upd(p,v); return ; }
		pushdown(p);
		if(ql<=mid) modify(ls,l,mid,ql,qr,v);
		if(qr>mid) modify(rs,mid+1,r,ql,qr,v);
		pushup(p); 
	}
	int query(int p,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return val[p];
		pushdown(p);
		if(qr<=mid) return query(ls,l,mid,ql,qr);
		else if(ql>mid) return query(rs,mid+1,r,ql,qr);
		return max(query(ls,l,mid,ql,qr),query(rs,mid+1,r,ql,qr));
	}
}seg;
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>c[i];
	cin>>Q;
	for(int i=1;i<=Q;i++){
		int l,r; cin>>l>>r;
		q[l].pb(r,i);
	}
	for(int i=1;i<=n;i++){
		while(top&&c[st[top]]<c[i]) top--;
		if(top) ad[st[top]].pb(i); st[++top]=i; 
	}
	top=0;
	for(int i=n;i>=1;i--){
		while(top&&c[st[top]]<c[i]) top--;
		if(top) ad[i].pb(st[top]); st[++top]=i;
	}
	seg.build(1,1,n);
	for(int i=n;i>=1;i--){
		for(auto j:ad[i])
			if(2*j-i<=n) seg.modify(1,1,n,2*j-i,n,c[i]+c[j]);
		for(auto z:q[i]) ans[z.se]=seg.query(1,1,n,i,z.fi); 
	}
	for(int i=1;i<=Q;i++) cout<<ans[i]<<endl;
	return 0;
}
```
