### 思路

离线扫描线，钦定右端点为最大值，另一种情况把每个值变成最大值减它自己在做一边就行了。

考虑扫到 $r$，那么维护一个单调递减的单调栈 $st$ 则 $l\in(st_{top},i]$，但还要保证左端点是最小值，也可以维护一个单调递增的单调栈即可。

考虑线段树维护每个左端点的答案，因为答案形如 $r-l+1$，$r$ 是你扫的，于是只要维护 $l$ 的最小值即可。

### 代码

```cpp
#include<bits/stdc++.h>
const int inf=1e9;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[1000010],s1[1000010],t1,s2[1000010],t2,ans[1000010];struct Q{int l,r,id;}q[1000010];struct seg{int l,r,mi,mx,tag;}t[4000010];
#define lson now<<1
#define rson now<<1|1
void pushup(int now){t[now].mi=min(t[lson].mi,t[rson].mi);t[now].mx=max(t[lson].mx,t[rson].mx);}
void build(int now,int l,int r){
	t[now].l=l;t[now].r=r;t[now].mi=t[now].mx=t[now].tag=0;if(l==r) return ;
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);
}
void puttag(int now,int v){t[now].tag=v;t[now].mx=max(t[now].mx,v-t[now].mi+1);}
void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
void modify(int now,int x,int v){
	if(t[now].l==t[now].r){t[now].mi=v;return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(x<=mid) modify(lson,x,v);else modify(rson,x,v);pushup(now);
}
void cover(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) cover(lson,l,r,v);if(mid<r) cover(rson,l,r,v);pushup(now);
}
int query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].mx;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1,res=1;if(l<=mid) res=max(res,query(lson,l,r));if(mid<r) res=max(res,query(rson,l,r));return res;
}
void upd(){
	build(1,1,n);t1=t2=0;for(int i=1,j=1;i<=n;i++){
		while(t1&&a[s1[t1]]<=a[i]) t1--;while(t2&&a[s2[t2]]>a[i]){modify(1,s2[t2],1e9);t2--;}
		modify(1,i,i);cover(1,s1[t1]+1,i,i);s1[++t1]=s2[++t2]=i;for(;j<=m&&q[j].r==i;j++) ans[q[j].id]=max(ans[q[j].id],query(1,q[j].l,i));
	}
}
int main(){
	n=read();int mx=0;for(int i=1;i<=n;i++) a[i]=read(),mx=max(mx,a[i]);m=read();for(int i=1;i<=m;i++) q[i]={read(),read(),i};sort(q+1,q+1+m,[&](Q x,Q y){return x.r<y.r;});
	upd();for(int i=1;i<=n;i++) a[i]=mx-a[i]+1;upd();for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
