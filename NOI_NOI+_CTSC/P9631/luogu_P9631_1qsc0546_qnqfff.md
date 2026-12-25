### 思路

操作 $1$ 可以使用吉司机线段树，考虑 $2$ 操作怎么做，只要先手取完石子后异或和 $sum$ 为 $0$ 就满足条件，一个点能满足要求当且仅当这堆石子能取出 $a_i\oplus sum$，即 $a_i\ge a_i\oplus sum$，考虑拉出 $sum$ 的最高位 $pos$，只需统计第 $pos$ 位为 $1$ 的 $a_i$ 即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[200010];struct seg{int l,r,mi,_mi,cnt,sum,_sum[31],tag;}t[800010];
#define lson now<<1
#define rson now<<1|1
void pushup(int now){
	t[now].mi=min(t[lson].mi,t[rson].mi);t[now].cnt=t[lson].cnt*(t[now].mi==t[lson].mi)+t[rson].cnt*(t[now].mi==t[rson].mi);if(t[lson].mi<t[rson].mi) t[now]._mi=min(t[lson]._mi,t[rson].mi);else if(t[lson].mi==t[rson].mi) t[now]._mi=min(t[lson]._mi,t[rson]._mi);else t[now]._mi=min(t[lson].mi,t[rson]._mi);
	t[now].sum=t[lson].sum^t[rson].sum;for(int i=0;i<=30;i++) t[now]._sum[i]=t[lson]._sum[i]+t[rson]._sum[i];
}
void build(int now,int l,int r){
	t[now]={l,r};if(l==r){t[now].mi=t[now].sum=a[l];t[now]._mi=1e18;t[now].cnt=1;for(int i=0;i<=30;i++) if(a[l]>>i&1) t[now]._sum[i]++;return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);pushup(now);
}
void puttag(int now,int v){
	if(t[now].mi>=v) return ;if(t[now].cnt&1) t[now].sum^=t[now].mi^v;
	for(int i=0;i<=30;i++){if(t[now].mi>>i&1) t[now]._sum[i]-=t[now].cnt;if(v>>i&1) t[now]._sum[i]+=t[now].cnt;}t[now].mi=t[now].tag=v;
}
void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
void modify(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){if(t[now].mi>=v) return ;if(t[now]._mi>v){puttag(now,v);return ;}}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);pushup(now);
}
int query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].sum;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=0;if(l<=mid) res^=query(lson,l,r);if(mid<r) res^=query(rson,l,r);return res;
}
int query(int now,int l,int r,int x){
	if(l<=t[now].l&&t[now].r<=r) return t[now]._sum[x];
	pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=0;if(l<=mid) res+=query(lson,l,r,x);if(mid<r) res+=query(rson,l,r,x);return res; 
}
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) a[i]=read();build(1,1,n);
	while(m--){
		int opt=read(),l=read(),r=read(),x=read();if(!(opt^1)) modify(1,l,r,x);
		else{int sum=query(1,l,r)^x;if(!sum){cout<<0<<'\n';continue;}for(int i=30;~i;i--) if(sum>>i&1){cout<<query(1,l,r,i)+(x>>i&1)<<'\n';break;}}	
	}
	return 0;
}
```
