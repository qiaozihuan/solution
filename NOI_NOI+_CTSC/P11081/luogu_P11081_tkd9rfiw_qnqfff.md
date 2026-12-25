### 思路

先设 $a_x$ 表示第 $x$ 行最后被清空的时间，$b_y$ 表示第 $y$ 列最后被清空的时间，对于一个点 $(x,y)$，需要满足 $\max(a_x,b_y)\ge T-k$，其中 $T$ 为当前时间。

若一直走同一行或同一列我们称做一段，则至多走三段，因为多出的一段用来找大于 $k$ 的数，而找到后就可以直接到达终点，于是分讨一下即可，需要支持求区间 $\min$，区间 $\max$，区间第一个或最后一个大于等于 $k$ 的位置，线段树维护。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,q,a[1000010],b[1000010];
struct Segtree{
	struct seg{int l,r,mi,mx;}t[4000010];
	#define lson now<<1
	#define rson now<<1|1
	void build(int now,int l,int r){
		t[now]={l,r};if(l==r) return; 
		int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);
	}
	void modify(int now,int x,int v){
		if(t[now].l==t[now].r){t[now].mi=t[now].mx=v;return ;}
		int mid=(t[now].l+t[now].r)>>1;if(x<=mid) modify(lson,x,v);else modify(rson,x,v);t[now].mi=min(t[lson].mi,t[rson].mi);t[now].mx=max(t[lson].mx,t[rson].mx);
	}
	int Qmx(int now,int l,int r){
		if(l<=t[now].l&&t[now].r<=r) return t[now].mx;
		int mid=(t[now].l+t[now].r)>>1,res=0;if(l<=mid) res=max(res,Qmx(lson,l,r));if(mid<r) res=max(res,Qmx(rson,l,r));return res;
	}
	int Qmi(int now,int l,int r){
		if(l<=t[now].l&&t[now].r<=r) return t[now].mi;
		int mid=(t[now].l+t[now].r)>>1,res=1e18;if(l<=mid) res=min(res,Qmi(lson,l,r));if(mid<r) res=min(res,Qmi(rson,l,r));return res;
	}
	int findl(int now,int l,int r,int v){
		if(l<=t[now].l&&t[now].r<=r&&t[now].mx<v) return 0;if(t[now].l==t[now].r) return t[now].l;
		int mid=(t[now].l+t[now].r)>>1,res=0;if(mid<r) res=findl(rson,l,r,v);if(l<=mid&&!res) res=findl(lson,l,r,v);return res;
	}
	int findr(int now,int l,int r,int v){
		if(l<=t[now].l&&t[now].r<=r&&t[now].mx<v) return 0;if(t[now].l==t[now].r) return t[now].l;
		int mid=(t[now].l+t[now].r)>>1,res=0;if(l<=mid) res=findr(lson,l,r,v);if(mid<r&&!res) res=findr(rson,l,r,v);return res;
	}
}A,B;
signed main(){
	n=read();m=read();q=read();A.build(1,1,n);B.build(1,1,m);
	for(int T=1;T<=q;T++){
		int op=read();
		if(op==1){int x=read();a[x]=T;A.modify(1,x,T);}else if(op==2){int x=read();b[x]=T;B.modify(1,x,T);}
		else{
			int x=read(),y=read(),X=read(),Y=read(),k=T-read(),ans=1e18;
			auto cA=[&](int y,int x,int X){if(x>X) swap(x,X);return max(A.Qmi(1,x,X),b[y])>=k;};
			auto cB=[&](int x,int y,int Y){if(y>Y) swap(y,Y);return max(B.Qmi(1,y,Y),a[x])>=k;};
			if(cA(y,x,X)&&cB(X,y,Y)) ans=min(ans,abs(x-X)+abs(y-Y));
			if(cB(x,y,Y)&&cA(Y,x,X)) ans=min(ans,abs(x-X)+abs(y-Y));
			int Qy=B.findr(1,min(y,Y),max(y,Y),k);
			if(Qy&&cB(x,y,Qy)&&cA(Qy,x,X)&&cB(X,Qy,Y)) ans=min(ans,abs(x-X)+abs(y-Y));
			int Qx=A.findr(1,min(x,X),max(x,X),k);
			if(Qx&&cA(y,x,Qx)&&cB(Qx,y,Y)&&cA(Y,Qx,X)) ans=min(ans,abs(x-X)+abs(y-Y));
			int Py=(y<Y?B.findl(1,1,y,k):B.findr(1,y,m,k));
			if(Py&&cB(x,y,Py)&&cA(Py,x,X)&&cB(X,Py,Y)) ans=min(ans,abs(x-X)+abs(y-Py)+abs(Py-Y));
			Py=(y<Y?B.findr(1,Y,m,k):B.findl(1,1,Y,k));
			if(Py&&cB(x,y,Py)&&cA(Py,x,X)&&cB(X,Py,Y)) ans=min(ans,abs(x-X)+abs(y-Py)+abs(Py-Y));
			int Px=(x<X?A.findl(1,1,x,k):A.findr(1,x,n,k));
			if(Px&&cA(y,x,Px)&&cB(Px,y,Y)&&cA(Y,Px,X)) ans=min(ans,abs(y-Y)+abs(x-Px)+abs(Px-X));
			Px=(x<X?A.findr(1,X,n,k):A.findl(1,1,X,k));
			if(Px&&cA(y,x,Px)&&cB(Px,y,Y)&&cA(Y,Px,X)) ans=min(ans,abs(y-Y)+abs(x-Px)+abs(Px-X));
			cout<<(ans==1e18?-1:ans)<<'\n';
		}
	}
	return 0;
}
```
