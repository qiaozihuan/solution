丢到平面上，转化为在两个点集中选择两个点做为矩形左下和右上端点，最大化矩形面积。

显然对于对于左下角所在点集，若一个点左下有点则一定不优，右上同理，则最后两部分点集点都同时具有 $x,y$ 的单调性。

去掉无用的点，直接做是 $O(n^2)$ 的，简单画一下发现这个具有决策单调性，直接上分治就好了。复杂度 $O(n\log n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define int long long
using namespace std;

int n,m,mx;
struct node{int x,y;};
node a[500005];
node b[500005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void solve(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=(l+r)>>1,mxx=-1e18,pos=R;
	for(int i=L;i<=R;i++){
		int x=(b[i].x-a[mid].x)*(b[i].y-a[mid].y);
		if((b[i].x>=a[mid].x||b[i].y>=a[mid].y)&&x>mxx) mxx=x,pos=i;
	}
	mx=max(mx,mxx);
	solve(l,mid-1,pos,R);
	solve(mid+1,r,L,pos);
	return ;
}

signed main(){
	in(n),in(m);
	for(int i=1;i<=n;i++) in(a[i].x),in(a[i].y);
	for(int i=1;i<=m;i++) in(b[i].x),in(b[i].y);
	int nn=1,mm=1;
	sort(a+1,a+1+n,[](node p,node q){return p.x==q.x?p.y<q.y:p.x<q.x;});
	for(int i=2;i<=n;i++) if(a[i].y<a[nn].y) a[++nn]=a[i];
	sort(b+1,b+1+m,[](node p,node q){return p.x==q.x?p.y>q.y:p.x>q.x;});
	for(int i=2;i<=m;i++) if(b[i].y>b[mm].y) b[++mm]=b[i];
	solve(1,nn,1,mm);
	printf("%lld\n",mx);

	return 0;
}
```
