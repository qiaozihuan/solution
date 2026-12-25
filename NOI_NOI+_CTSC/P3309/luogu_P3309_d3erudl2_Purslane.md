# Solution

本质上就是求之前所有向量在 $(x,y)$ 方向上投影的最大值。

然后很明显就是求出这些点的凸包，用三分法求解。（必定是单峰的。）

用线段树维护区间 $[l,r]$ 中所有点的凸包。

一个区间在询问中会被访问到，当且仅当里面所有点都加入。

因此每个区间在最后一个点加入的时候暴力合并即可。

这样每个点都最多被合并 $O(n \log n)$ 次。总体复杂度为 $O(n \log^2 n)$。

PS：归并一下可以做到线性，但是好像询问还是 $O(n \log^2 n)$ 的。所以我就懒得写归并了。

没调试一发过了。

```cpp
//1 up 0 down
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=4e5+10;
int n; char op;
struct Node {ll x,y;};
ll operator *(Node A,Node B) {return A.x*B.x+A.y*B.y;}
struct CONVEX {int len;vector<Node> nd;}t[MAXN<<2][2];
int tot; Node st[MAXN];
void insert(Node nd,int op) {
	if(tot==0) return st[++tot]=nd,void();
	if(st[tot].x==nd.x) {
		if(op==1) st[tot].y=max(st[tot].y,nd.y);
		else st[tot].y=min(st[tot].y,nd.y);
		return ;
	}
	if(tot==1) return st[++tot]=nd,void();
	if(op==1) {
		while(tot>=2&&(nd.y-st[tot].y)*(st[tot].x-st[tot-1].x)>=(st[tot].y-st[tot-1].y)*(nd.x-st[tot].x)) tot--;
		st[++tot]=nd;
	}
	else {
		while(tot>=2&&(nd.y-st[tot].y)*(st[tot].x-st[tot-1].x)<=(st[tot].y-st[tot-1].y)*(nd.x-st[tot].x)) tot--;
		st[++tot]=nd;
	}
	return ;
}
CONVEX merge(CONVEX A,CONVEX B,int op) {
	vector<Node> C;
	for(auto nd:A.nd) C.push_back(nd);
	for(auto nd:B.nd) C.push_back(nd);
	sort(C.begin(),C.end(),[](Node A,Node B) {if(A.x!=B.x) return A.x<B.x;return A.y<B.y;});
	tot=0; for(auto nd:C) insert(nd,op);
	CONVEX res;
	ffor(i,1,tot) res.len++,res.nd.push_back(st[i]);
	return res;
}
ll get_max(Node qr,int k,int op) {
	ll ans=max(qr*t[k][op].nd[0],qr*t[k][op].nd[t[k][op].nd.size()-1]);
	int l=0,r=t[k][op].nd.size()-1;
	while(r-l+1>3) {
		int len=(r-l+1)/3,p1=l+len-1,p2=r-len+1;
		if(t[k][op].nd[p1]*qr>t[k][op].nd[p2]*qr) r=p2-1;
		else l=p1+1;
	}
	ffor(i,l,r) ans=max(ans,qr*t[k][op].nd[i]);
	return ans;
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void update(int k,int l,int r,int pos,Node nd) {
	if(l==r) {
		t[k][0].len=t[k][1].len=1;
		t[k][0].nd.push_back(nd),t[k][1].nd.push_back(nd);
		return ;	
	}
	if(pos<=mid) update(lson,l,mid,pos,nd);
	else update(rson,mid+1,r,pos,nd);
	if(pos==r) t[k][0]=merge(t[lson][0],t[rson][0],0),t[k][1]=merge(t[lson][1],t[rson][1],1);	
	return ;
}
ll query(int k,int l,int r,int x,int y,Node nd) {
	if(x<=l&&r<=y) return max(get_max(nd,k,0),get_max(nd,k,1));
	if(y<=mid) return query(lson,l,mid,x,y,nd);
	if(x>mid) return query(rson,mid+1,r,x,y,nd);
	return max(query(lson,l,mid,x,y,nd),query(rson,mid+1,r,x,y,nd));
}
ll lstans;
int decode(int x) {    
    return x^(lstans&0x7fffffff);
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>op;
	int cnt=0;
	ffor(i,1,n) {
		char OP; cin>>OP;
		if(OP=='A') {
			int x,y; cin>>x>>y;
			if(op!='E') x=decode(x),y=decode(y);
			++cnt; update(1,1,n,cnt,{x,y});	
		}
		else {
			int x,y,l,r; cin>>x>>y>>l>>r;
			if(op!='E') x=decode(x),y=decode(y),l=decode(l),r=decode(r);
			cout<<(lstans=query(1,1,n,l,r,{x,y}))<<'\n';
		}
	}
	
	return 0;
}
```
