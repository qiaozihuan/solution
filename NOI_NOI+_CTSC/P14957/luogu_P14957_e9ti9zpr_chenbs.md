四维偏序可以使用 cdq 套 cdq 解决。

首先把值域离散化。

然后先按照第一维排序，考虑左半边对右半边的贡献，这是一个三维偏序。然后第二层 cdq 还是类似的操作，转化为一个二维偏序，可以使用排序和树状数组解决。

时间复杂度根据主定理可以推出为 $O(n \log^3 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
struct node {
	int x1,y1,x2,y2,id;
} a[800005], b[800005], c[800005];
int t[800005], ans[800005];
#define lowbit(x) x&-x
void add(int x) {
	while(x<=n+m) t[x]++, x+=lowbit(x);
}
int query(int x) {
	int s=0;
	while(x) s+=t[x], x-=lowbit(x);
	return s;
}
void clr(int x) {
	while(x<=n+m) t[x]=0, x+=lowbit(x);
}
void cdq2(int l, int r) {
	if(l==r) return;
	int mid=l+r>>1;
	cdq2(l,mid), cdq2(mid+1,r);
	int len=0;
	for(int i=l; i<=mid; i++) if(b[i].id<=n) c[++len]=b[i];
	for(int i=mid+1; i<=r; i++) if(b[i].id>n) c[++len]=b[i];
	if(!len) return;
	sort(c+1, c+1+len, [](node x, node y) {
		return x.x2<y.x2;
	});
	for(int i=1; i<=len; i++) {
		if(c[i].id<=n) add(c[i].y2);
		else ans[c[i].id]+=query(c[i].y2);
	}
	for(int i=1; i<=len; i++)
		if(c[i].id<=n) clr(c[i].y2);
}
void cdq(int l, int r) {
	if(l==r) return;
	int mid=l+r>>1;
	cdq(l,mid), cdq(mid+1,r);
	int len=0;
	for(int i=l; i<=mid; i++) if(a[i].id<=n) b[++len]=a[i];
	for(int i=mid+1; i<=r; i++) if(a[i].id>n) b[++len]=a[i];
	if(!len) return;
	sort(b+1, b+1+len, [](node x, node y) {
		return x.y1<y.y1;
	});
//	printf("len=%d\n", len);
//	for(int i=1; i<=len; i++) printf("(%d,%d,%d,%d,id=%d)\n", b[i].x1, b[i].y1, b[i].x2, b[i].y2, b[i].id);
	cdq2(1,len);
}
void init() {
	sort(a+1, a+1+n+m, [](node x, node y) {
		if(x.x1!=y.x1) return x.x1<y.x1;
		if(x.y1!=y.y1) return x.y1<y.y1;
		if(x.x2!=y.x2) return x.x2>y.x2;
		if(x.y2!=y.y2) return x.y2>y.y2;
		return x.id<y.id;
	});
	for(int i=1; i<=n+m; i++) a[i].x1=i;
	sort(a+1, a+1+n+m, [](node x, node y) {
		if(x.y1!=y.y1) return x.y1<y.y1;
		if(x.x1!=y.x1) return x.x1<y.x1;
		if(x.x2!=y.x2) return x.x2>y.x2;
		if(x.y2!=y.y2) return x.y2>y.y2;
		return x.id<y.id;
	});
	for(int i=1; i<=n+m; i++) a[i].y1=i;
	sort(a+1, a+1+n+m, [](node x, node y) {
		if(x.x2!=y.x2) return x.x2>y.x2;
		if(x.x1!=y.x1) return x.x1<y.x1;
		if(x.y1!=y.y1) return x.y1<y.y1;
		if(x.y2!=y.y2) return x.y2>y.y2;
		return x.id<y.id;
	});
	for(int i=1; i<=n+m; i++) a[i].x2=i;
	sort(a+1, a+1+n+m, [](node x, node y) {
		if(x.y2!=y.y2) return x.y2>y.y2;
		if(x.x1!=y.x1) return x.x1<y.x1;
		if(x.y1!=y.y1) return x.y1<y.y1;
		if(x.x2!=y.x2) return x.x2>y.x2;
		return x.id<y.id;
	});
	for(int i=1; i<=n+m; i++) a[i].y2=i;
}
int main() {
	cin>>n>>m;
	for(int i=1; i<=n+m; i++) {
		cin>>a[i].x1>>a[i].y1>>a[i].x2>>a[i].y2;
		a[i].id=i;
	}
	init();
	sort(a+1, a+1+n+m, [](node x, node y) {
		return x.x1<y.x1;
	});
	cdq(1,n+m);
	for(int i=n+1; i<=n+m; i++) cout<<ans[i]<<'\n';
	return 0;
}
```
