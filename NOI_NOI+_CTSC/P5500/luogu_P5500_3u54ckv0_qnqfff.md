### 思路

容易发现做多次翻转操作是没有意义的，因为操作后将原序列整个翻转过来发现等同于将前 $p$ 个数移到末尾，因此只要考虑做一次翻转操作。

显然翻转后的答案是最长相同的前缀加后缀的和，要保证区间第一个数和最后一个数相等。

那么直接线段树维护一下最长相同前缀，最长相同后缀，最长相同字串，左端点颜色和右端点颜色即可。

注意，翻转后的答案要和区间长度取 $\min$。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m;struct node{int pre,suf,res,lc,rc,len;};struct seg{int l,r,tag;node x;}t[800010];
#define lson now<<1
#define rson now<<1|1
node merge(node a,node b){node c;c.lc=a.lc;c.rc=b.rc;c.pre=a.pre+(a.pre==a.len&&a.rc==b.lc)*b.pre;c.suf=b.suf+(b.suf==b.len&&b.lc==a.rc)*a.suf;c.res=max({a.res,b.res,(a.rc==b.lc)*(a.suf+b.pre)});c.len=a.len+b.len;return c;}
void build(int now,int l,int r){
	t[now].l=l;t[now].r=r;if(l==r){int v=read();t[now].x={1,1,1,v,v,1};return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);t[now].x=merge(t[lson].x,t[rson].x);
}
void puttag(int now,int v){t[now].tag=v;t[now].x={t[now].x.len,t[now].x.len,t[now].x.len,v,v,t[now].x.len};}
void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
void modify(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);t[now].x=merge(t[lson].x,t[rson].x);
}
node query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].x;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(r<=mid) return query(lson,l,r);else if(mid<l) return query(rson,l,r);else return merge(query(lson,l,r),query(rson,l,r));
}
signed main(){
	n=read();m=read();build(1,1,n);while(m--){char opt;cin>>opt;int l=read(),r=read(),k=read();if(opt=='R') modify(1,l,r,k);else{auto tmp=query(1,l,r);if(!k||tmp.lc!=tmp.rc) cout<<tmp.res<<'\n';else cout<<max(tmp.res,min(tmp.len,tmp.pre+tmp.suf))<<'\n';}}
	return 0;
}
```
