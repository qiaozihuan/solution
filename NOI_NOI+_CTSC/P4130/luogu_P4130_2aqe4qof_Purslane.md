# Solution

注意到一条链不同颜色段数是相邻颜色不同的个数加一。

一个环可以在此基础上修正一下。

那么开线段树维护即可。

为了方便，维护 $\rm pos$ 表示哪个珠子现在在 $1$，并且维护 $\rm dir = \pm 1$ 表示顺方向还是反方向。

代码二十分钟很容易写完。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=500000+10;
int n,c,q,col[MAXN],a[MAXN],pos,dir;
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
struct INFO {int fcol,lcol,cnt;}t[MAXN];
INFO operator +(INFO A,INFO B) {return {A.fcol,B.lcol,A.cnt+B.cnt+(A.lcol!=B.fcol)};}
void build(int k,int l,int r) {
	if(l==r) return t[k]={a[l],a[l],0},void();
	build(lson,l,mid),build(rson,mid+1,r),t[k]=t[lson]+t[rson];
}
void push_down(int k,int l,int r) {
	if(col[k]) col[lson]=col[rson]=col[k],t[lson]=t[rson]={col[k],col[k],0},col[k]=0;
	return ;	
}
void assign(int k,int l,int r,int x,int y,int c) {
	if(x<=l&&r<=y) return col[k]=c,t[k]={c,c,0},void();
	push_down(k,l,r);
	if(x<=mid) assign(lson,l,mid,x,y,c);
	if(y>mid) assign(rson,mid+1,r,x,y,c);
	return t[k]=t[lson]+t[rson],void();
}
int query(int k,int l,int r,int pos) {
	if(l==r) return t[k].fcol;
	push_down(k,l,r);
	if(pos<=mid) return query(lson,l,mid,pos);
	return query(rson,mid+1,r,pos);	
}
int kmod(int v) {
	v=(v%n+n)%n;
	if(v==0) return n;
	return v;	
}
INFO Query(int k,int l,int r,int x,int y) {
	if(x<=l&&r<=y) return t[k];
	push_down(k,l,r);
	if(y<=mid) return Query(lson,l,mid,x,y);
	if(x>mid) return Query(rson,mid+1,r,x,y);
	return Query(lson,l,mid,x,y)+Query(rson,mid+1,r,x,y);
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>c; ffor(i,1,n) cin>>a[i];
	cin>>q;
	build(1,1,n),pos=1,dir=1;
	ffor(i,1,q) {
		string op; cin>>op;
		if(op=="R") {
			int k; cin>>k;
			if(dir==1) pos=kmod(pos-k);
			else pos=kmod(pos+k);	
		}
		else if(op=="F") dir=-dir;
		else if(op=="S") {
			int p1,p2; cin>>p1>>p2;
			p1=kmod(pos+dir*(p1-1)),p2=kmod(pos+dir*(p2-1));
			int col1=query(1,1,n,p1),col2=query(1,1,n,p2);
			assign(1,1,n,p1,p1,col2),assign(1,1,n,p2,p2,col1);
		}
		else if(op=="P") {
			int p1,p2,c;cin>>p1>>p2>>c;
			p1=kmod(pos+dir*(p1-1)),p2=kmod(pos+dir*(p2-1));
			if(dir==-1) swap(p1,p2);
			if(p1<=p2) assign(1,1,n,p1,p2,c);
			else assign(1,1,n,p1,n,c),assign(1,1,n,1,p2,c);
		}
		else if(op=="C") {
			int ans=t[1].cnt;
			if(t[1].fcol!=t[1].lcol) ans++;
			if(ans==0) ans=1;
			cout<<ans<<'\n';	
		}
		else {
			int p1,p2,c;cin>>p1>>p2;
			p1=kmod(pos+dir*(p1-1)),p2=kmod(pos+dir*(p2-1));
			if(dir==-1) swap(p1,p2);
			if(p1<=p2) cout<<Query(1,1,n,p1,p2).cnt+1<<'\n';
			else cout<<(Query(1,1,n,p1,n)+Query(1,1,n,1,p2)).cnt+1<<'\n';
		}
	}
	return 0;
}
```
