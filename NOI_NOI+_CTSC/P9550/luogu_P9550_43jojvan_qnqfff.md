二维线段树模板题。

### 思路

设 $\_w_{i,j}=w_i+w_j-i-j$，则 $dis_{i,j}=\min\limits_{x \in [l1_i,r1_i],y \in [l2_j,r2_j]}dis_{x,y}+\_w_{x,y}+\_w_{i,j}$，直接把 $dis_{i,j}+\_w_{i,j}$ 挂二维线段树上即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,l[1010],r[1010],_l[1010],_r[1010],w[1010],_w[1010][1010];
#define lson now<<1
#define rson now<<1|1
struct seg{
	int t[4010];
	void build(int now,int l,int r){
		t[now]=2e9;if(l==r) return ;
		int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);
	}
	void modify(int now,int l,int r,int x,int v){
		if(l==r){t[now]=min(t[now],v);return; }
		int mid=(l+r)>>1;if(x<=mid) modify(lson,l,mid,x,v);else modify(rson,mid+1,r,x,v);t[now]=min(t[lson],t[rson]);
	}
	int query(int now,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return t[now];
		int mid=(l+r)>>1,res=2e9;if(ql<=mid) res=min(res,query(lson,l,mid,ql,qr));if(mid<qr) res=min(res,query(rson,mid+1,r,ql,qr));return res;
	}
}T[4010];
void build(int now,int l,int r){
	T[now].build(1,0,n);if(l==r) return ;
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);
}
void modify(int now,int l,int r,int x,int _x,int v){
	T[now].modify(1,0,n,_x,v);if(l==r) return ;
	int mid=(l+r)>>1;if(x<=mid) modify(lson,l,mid,x,_x,v);else modify(rson,mid+1,r,x,_x,v);
}
int query(int now,int l,int r,int ql,int qr,int _ql,int _qr){
	if(ql<=l&&r<=qr) return T[now].query(1,0,n,_ql,_qr);
	int mid=(l+r)>>1,res=2e9;if(ql<=mid) res=min(res,query(lson,l,mid,ql,qr,_ql,_qr));if(mid<qr) res=min(res,query(rson,mid+1,r,ql,qr,_ql,_qr));return res;
}
signed main(){
	n=read();for(int i=1;i<=n;i++) l[i]=read();for(int i=1;i<=n;i++) r[i]=read();for(int i=1;i<=n;i++) _l[i]=read();for(int i=1;i<=n;i++) _r[i]=read();for(int i=1;i<=n;i++) w[i]=read();
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) _w[i][j]=w[i]+w[j]-i-j;build(1,0,n);for(int i=1;i<=n;i++,cout<<'\n') for(int j=1;j<=n;j++){if(!(i^1)&&!(j^1)){modify(1,0,n,1,1,_w[1][1]);cout<<0<<' ';continue;}int res=query(1,0,n,l[i],r[i],_l[j],_r[j]);if(res>=1e9) cout<<"inf ";else cout<<res+_w[i][j]<<' ',modify(1,0,n,i,j,res+2*_w[i][j]);}
	return 0;
}
```
