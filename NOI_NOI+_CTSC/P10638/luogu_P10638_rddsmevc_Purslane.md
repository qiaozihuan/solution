# Solution

相信大家都会 $\rm Segment \ tree \ beats$ 了。

如何把代码写的简洁一点（尽管常数略大）？

事实上，我们只有两种修改操作：区间加，区间取 $\max$。

对于区间覆盖操作（操作 $2$），等价于区间加 $- \infty$，区间对 $c$ 取 $\rm max$；

对于操作 $3$，等价于区间加 $c$，区间对 $0$ 取 $\max$。

值得注意的是，注意你的 $\rm INF$ 的实现。比如，如果区间没有次小值，你又偏要设为 $\rm INF$，那么在区间减 $\rm INF$ 不能修改他。

代码只有 $96$ 行，$\rm 2.9 \ Kb$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10,INF=0x3f3f3f3f3f3f3f3f;
int n,q,a[MAXN];
struct INFO {
	int len,sum;
	int mn,smn,mncnt;
}t[MAXN<<2];
struct TAG {
	int midad,mnad;
}tag[MAXN<<2];
INFO operator +(INFO A,TAG B) {
	A.sum+=1ll*A.mncnt*B.mnad+1ll*(A.len-A.mncnt)*B.midad;
	if(A.mncnt!=A.len) A.smn+=B.midad;
	A.mn+=B.mnad;
	return A;
}
TAG operator +(TAG A,TAG B) {
	return {A.midad+B.midad,A.mnad+B.mnad};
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
	return {A.len+B.len,A.sum+B.sum,min(A.mn,B.mn),calc_smn(A.mn,B.mn,A.smn,B.smn),(A.mn<=B.mn?A.mncnt:0)+(A.mn>=B.mn?B.mncnt:0)};	
}
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void push_down(int k,int l,int r) {
	int mn=min(t[lson].mn,t[rson].mn);
	TAG lad,rad;
	if(t[lson].mn==mn) lad=tag[k];
	else lad={tag[k].midad,tag[k].midad};
	t[lson]=t[lson]+lad,tag[lson]=tag[lson]+lad;
	if(t[rson].mn==mn) rad=tag[k];
	else rad={tag[k].midad,tag[k].midad};
	t[rson]=t[rson]+rad,tag[rson]=tag[rson]+rad;
	return tag[k]={0,0},void();
}
void update(int k,int l,int r,int x,int y,int v) {
	if(x<=l&&r<=y) return t[k]=t[k]+TAG{v,v},tag[k]=tag[k]+TAG{v,v},void();
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,v);
	if(y>mid) update(rson,mid+1,r,x,y,v);
	return t[k]=t[lson]+t[rson],void();	
}
void get_max(int k,int l,int r,int x,int y,int v) {
	if(t[k].mn>=v) return ;
	if(x<=l&&r<=y) {
		int val=v-t[k].mn;
		if(t[k].mncnt==r-l+1||t[k].smn>v) return t[k]=t[k]+TAG{0,val},tag[k]=tag[k]+TAG{0,val},void();
		push_down(k,l,r);
		return get_max(lson,l,mid,x,y,v),get_max(rson,mid+1,r,x,y,v),t[k]=t[lson]+t[rson],void();
	}
	push_down(k,l,r);
	if(x<=mid) get_max(lson,l,mid,x,y,v);
	if(y>mid) get_max(rson,mid+1,r,x,y,v);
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
	if(l==r) return t[k]={1,a[l],a[l],INF,1},void();
	return build(lson,l,mid),build(rson,mid+1,r),t[k]=t[lson]+t[rson],void();
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>a[i];
	build(1,1,n);
	ffor(i,1,q) {
		int op,l,r,c;
		cin>>op>>l>>r;
		if(op==1) cin>>c,update(1,1,n,l,r,-INF),get_max(1,1,n,l,r,c);	
		else if(op==2) cin>>c,update(1,1,n,l,r,c),get_max(1,1,n,l,r,0);
		else {
			auto info=query(1,1,n,l,r);
			if(info.mn==0) cout<<info.mncnt<<'\n';
			else cout<<0<<'\n';	
		}
	}
	return 0;
}
```
