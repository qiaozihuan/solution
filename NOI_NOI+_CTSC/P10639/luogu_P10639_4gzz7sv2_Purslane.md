# Solution

你说的对，但是我写了 $\rm 4.62 \ Kb$ 的代码。

$\rm Segment \ Tree \ beats$ 模板题。

这类题当然要在线段树节点上维护**区间最大值、次大值、最小值、次小值**，以及总和、最大值个数、最小值个数。

在懒标记部分，要记录最大值增加量、最小值增加量、中间平凡值的增加量。

但是这有一个麻烦的地方：在进行 `push_down` 的时候，父区间的最大值最小值增加量也许不能直接加到子区间上。因此下传的时候要考虑一下到底怎么加。

用势能分析法可以证明，这么做复杂度是 $O(n \log^2 n)$ 的。

把代码改改顺便可以把 [BZOJ4355](https://www.luogu.com.cn/problem/P10638) 给过了。

放一个巨大多抽象的代码（请忽略 `push_down` 部分的实现）：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e5+10,INF=0x3f3f3f3f;
int n,q,a[MAXN];
struct INFO {
	int len;
	ll sum;
	int mx,smx,mxcnt;
	int mn,smn,mncnt;
}t[MAXN<<2];
struct TAG {
	int mxad,midad,mnad;
}tag[MAXN<<2];
INFO operator +(INFO A,TAG B) {
	if(A.mx==A.mn) return A.sum+=1ll*A.len*B.midad,A.mn+=B.midad,A.mx+=B.midad,A;
	A.sum+=1ll*A.mxcnt*B.mxad+1ll*A.mncnt*B.mnad+1ll*(A.len-A.mxcnt-A.mncnt)*B.midad;
	if(A.smx==A.mn) A.smx+=B.mnad,A.smn+=B.mxad;
	else A.smx+=B.midad,A.smn+=B.midad;
	A.mx+=B.mxad,A.mn+=B.mnad;
	return A;
}
TAG operator +(TAG A,TAG B) {
	return {A.mxad+B.mxad,A.midad+B.midad,A.mnad+B.mnad};
}
int calc_smx(int a,int b,int c,int d) {
	int mx=max(max(a,b),max(c,d)),ans=-INF;
	if(a!=mx) ans=max(ans,a);
	if(b!=mx) ans=max(ans,b);
	if(c!=mx) ans=max(ans,c);
	if(d!=mx) ans=max(ans,d);
	return ans;
}
int calc_smn(int a,int b,int c,int d) {
	int mn=min(min(a,b),min(c,d)),ans=INF;
	if(a!=mn) ans=min(ans,a);
	if(b!=mn) ans=min(ans,b);
	if(c!=mn) ans=min(ans,c);
	if(d!=mn) ans=min(ans,d);
	return ans;	
}
INFO operator +(INFO A,INFO B) {
	return {A.len+B.len,A.sum+B.sum,
	max(A.mx,B.mx),calc_smx(A.mx,B.mx,A.smx,B.smx),(A.mx>=B.mx?A.mxcnt:0)+(A.mx<=B.mx?B.mxcnt:0),
	min(A.mn,B.mn),calc_smn(A.mn,B.mn,A.smn,B.smn),(A.mn<=B.mn?A.mncnt:0)+(A.mn>=B.mn?B.mncnt:0)
	};	
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void push_down(int k,int l,int r) {
	int mn=min(t[lson].mn,t[rson].mn),mx=max(t[lson].mx,t[rson].mx);
	TAG lad,rad;
	if(t[lson].mn==mn) lad.mnad=tag[k].mnad;
	else if(t[lson].mn==mx) lad.mnad=tag[k].mxad;
	else lad.mnad=tag[k].midad;
	if(t[lson].mx==mn) lad.mxad=tag[k].mnad;
	else if(t[lson].mx==mx) lad.mxad=tag[k].mxad;
	else lad.mxad=tag[k].midad;
	if(lad.mxad==lad.mnad) lad.midad=lad.mxad;
	else lad.midad=tag[k].midad;
	t[lson]=t[lson]+lad,tag[lson]=tag[lson]+lad;
	if(t[rson].mn==mn) rad.mnad=tag[k].mnad;
	else if(t[rson].mn==mx) rad.mnad=tag[k].mxad;
	else rad.mnad=tag[k].midad;
	if(t[rson].mx==mn) rad.mxad=tag[k].mnad;
	else if(t[rson].mx==mx) rad.mxad=tag[k].mxad;
	else rad.mxad=tag[k].midad;
	if(rad.mxad==rad.mnad) rad.midad=rad.mxad;
	else rad.midad=tag[k].midad;
	t[rson]=t[rson]+rad,tag[rson]=tag[rson]+rad;
	return tag[k]={0,0,0},void();
}
void update(int k,int l,int r,int x,int y,int v) {
	if(x<=l&&r<=y) return t[k]=t[k]+TAG{v,v,v},tag[k]=tag[k]+TAG{v,v,v},void();
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,v);
	if(y>mid) update(rson,mid+1,r,x,y,v);
	return t[k]=t[lson]+t[rson],void();	
}
void get_max(int k,int l,int r,int x,int y,int v) {
	if(t[k].mn>=v) return ;
	if(x<=l&&r<=y) {
		int val=v-t[k].mn;
		if(t[k].mn==t[k].mx) return t[k]=t[k]+TAG{val,val,val},tag[k]=tag[k]+TAG{val,val,val},void();
		if(t[k].smn>v) return t[k]=t[k]+TAG{0,0,val},tag[k]=tag[k]+TAG{0,0,val},void();
		push_down(k,l,r);
		return get_max(lson,l,mid,x,y,v),get_max(rson,mid+1,r,x,y,v),t[k]=t[lson]+t[rson],void();
	}
	push_down(k,l,r);
	if(x<=mid) get_max(lson,l,mid,x,y,v);
	if(y>mid) get_max(rson,mid+1,r,x,y,v);
	return t[k]=t[lson]+t[rson],void();
}
void get_min(int k,int l,int r,int x,int y,int v) {
	if(t[k].mx<=v) return ;
	if(x<=l&&r<=y) {
		int val=v-t[k].mx;
		if(t[k].mn==t[k].mx) return t[k]=t[k]+TAG{val,val,val},tag[k]=tag[k]+TAG{val,val,val},void();
		if(t[k].smx<v) return t[k]=t[k]+TAG{val,0,0},tag[k]=tag[k]+TAG{val,0,0},void();
		push_down(k,l,r);
		return get_min(lson,l,mid,x,y,v),get_min(rson,mid+1,r,x,y,v),t[k]=t[lson]+t[rson],void();
	}
	push_down(k,l,r);
	if(x<=mid) get_min(lson,l,mid,x,y,v);
	if(y>mid) get_min(rson,mid+1,r,x,y,v);
	return t[k]=t[lson]+t[rson],void();
}
INFO query(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return t[k];
	push_down(k,l,r);
	if(y<=mid) return query(lson,l,mid,x,y);
	if(x>mid) return query(rson,mid+1,r,x,y);
	return query(lson,l,mid,x,y)+query(rson,mid+1,r,x,y);	
}
void build(int k,int l,int r) {
	if(l==r) return t[k]={1,a[l],a[l],-INF,1,a[l],INF,1},void();
	return build(lson,l,mid),build(rson,mid+1,r),t[k]=t[lson]+t[rson],void();
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>a[i];
	build(1,1,n);
	cin>>q;
	ffor(i,1,q) {
		int op,l,r,x;
		cin>>op>>l>>r;
		if(op==1) cin>>x,update(1,1,n,l,r,x);
		else if(op==2) cin>>x,get_max(1,1,n,l,r,x);
		else if(op==3) cin>>x,get_min(1,1,n,l,r,x);
		else {
			auto info=query(1,1,n,l,r);
			if(op==4) cout<<info.sum<<'\n';
			else if(op==5) cout<<info.mx<<'\n';
			else if(op==6) cout<<info.mn<<'\n';	
		}
	}
	return 0;
}
```
