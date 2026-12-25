### 思路

考虑 cdq 套 cdq。

先按第一维分治，设当前分治区间为 $[l,r]$ 中点为 $mid$，将 $[l,mid]$ 的修改和 $[mid+1,r]$ 的查询操作拿出来，再按第二维分治，每次将左边和右边的第三维归并，第四维写个数据结构维护即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin)),p1==p2?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,ans[400010],d[800010],c[800010];struct Info{int a,b,c,d,id;}a[800010],b[800010];
void add(int x,int y){for(;x;x-=x&-x) c[x]+=y;}
int ask(int x){int ans=0;for(;x<=n+m;x+=x&-x) ans+=c[x];return ans;}
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) a[i]={read(),read(),read(),read()};for(int i=1;i<=m;i++) a[i+n]={read(),read(),read(),read(),i};
	for(int i=1;i<=n+m;i++) d[i]=a[i].d;sort(d+1,d+1+n+m);int len=unique(d+1,d+1+n+m)-d-1;for(int i=1;i<=n+m;i++) a[i].d=lower_bound(d+1,d+1+len,a[i].d)-d;
	sort(a+1,a+1+n+m,[&](Info x,Info y){return x.a^y.a?x.a<y.a:x.b^y.b?x.b<y.b:x.c^y.c?x.c>y.c:x.d^y.d?x.d>y.d:x.id<y.id;});
	function<void(int,int)>cdq=[&](int l,int r){
		if(l==r) return ;int mid=(l+r)>>1;cdq(l,mid);cdq(mid+1,r);
		int cnt=0;for(int i=l;i<=mid;i++) if(!a[i].id) b[++cnt]=a[i];for(int i=mid+1;i<=r;i++) if(a[i].id) b[++cnt]=a[i];
		sort(b+1,b+1+cnt,[&](Info x,Info y){return x.b^y.b?x.b<y.b:x.c^y.c?x.c>y.c:x.d^y.d?x.d>y.d:x.id<y.id;});
		function<void(int,int)>Cdq=[&](int l,int r){
			if(l>=r) return ;int mid=(l+r)>>1;Cdq(l,mid);Cdq(mid+1,r);
			int i=l,j=mid+1;for(;j<=r;j++){for(;i<=mid&&b[i].c>=b[j].c;i++) if(!b[i].id) add(b[i].d,1);if(b[j].id) ans[b[j].id]+=ask(b[j].d);}
			for(int k=l;k<i;k++) if(!b[k].id) add(b[k].d,-1);inplace_merge(b+l,b+1+mid,b+1+r,[&](Info x,Info y){return x.c^y.c?x.c>y.c:x.d^y.d?x.d>y.d:x.id<y.id;});
		};Cdq(1,cnt);
	};cdq(1,n+m);for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
