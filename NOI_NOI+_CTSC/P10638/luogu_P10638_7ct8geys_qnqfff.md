### 思路

$2$ 操作相当于先区间加 $c$，在区间和 $0$ 取 $\max$，直接上吉司机，$1$ 操作其实也可以转化成区间加 $-inf$，在和 $c$ 取 $\max$，因为 $a_i$ 非负，$3$ 操作只需维护最小值和最小值出现次数即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int inf=1e18;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){char c=getchar();int p=0,flg=1;while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[300010];
struct Info{int mi,cnt;Info(){mi=cnt=0;}Info operator+(Info x){Info res;res.mi=min(mi,x.mi);res.cnt=cnt*(res.mi==mi)+x.cnt*(res.mi==x.mi);return res;}};
struct seg{int l,r,_mi,add,tag;Info x;}t[1200010];
#define lson now<<1
#define rson now<<1|1
void pushup(int now){t[now].x=t[lson].x+t[rson].x;if(t[lson].x.mi<t[rson].x.mi) t[now]._mi=min(t[lson]._mi,t[rson].x.mi);else if(t[lson].x.mi==t[rson].x.mi) t[now]._mi=min(t[lson]._mi,t[rson]._mi);else t[now]._mi=min(t[lson].x.mi,t[rson]._mi);}
void build(int now,int l,int r){
	t[now]={l,r};t[now].tag=-inf;if(l==r){t[now].x.mi=a[l];t[now].x.cnt=1;t[now]._mi=inf;return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);pushup(now);
}
void putadd(int now,int v){t[now].x.mi+=v;t[now].add+=v;if(t[now]._mi^inf) t[now]._mi+=v;if(t[now].tag^-inf)t[now].tag+=v;}
void puttag(int now,int v){if(t[now].x.mi>=v) return ;t[now].x.mi=t[now].tag=v;}
void pushdown(int now){
	if(t[now].add){putadd(lson,t[now].add);putadd(rson,t[now].add);t[now].add=0;}
	if(t[now].tag^-inf){puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=-inf;}
}
void modify(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){putadd(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);pushup(now);
}
void chkmax(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){if(t[now].x.mi>=v) return ;if(t[now]._mi>v){puttag(now,v);return ;}}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) chkmax(lson,l,r,v);if(mid<r) chkmax(rson,l,r,v);pushup(now);
}
Info query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].x;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(r<=mid) return query(lson,l,r);if(mid<l) return query(rson,l,r);return query(lson,l,r)+query(rson,l,r);
}
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) a[i]=read();build(1,1,n);
	while(m--){int opt=read(),l=read(),r=read();if(!(opt^1)){int v=read();modify(1,l,r,-1e14);chkmax(1,l,r,v);}else if(!(opt^2)){int v=read();modify(1,l,r,v);chkmax(1,l,r,0);}else{auto res=query(1,l,r);cout<<(res.mi==0)*res.cnt<<'\n';}}
	return 0;
}
```
