好像是回滚莫队板子。

有的时候，莫队在更新左右边界时，加操作容易维护答案，减操作却难以在正确的复杂度内实现，回滚莫队便因此产生。

考虑最基础的莫队：左端点所在按块为第一关键字，右端点为第二关键字排序（右端点统一升序），左右边界的移动是 $O(n\sqrt{n})$ 级别的。

对于询问 $[l,r]$。若 $l,r$ 位于同一块，暴力计算的复杂度为 $O(n\sqrt{n})$，对于不在一块的情况，则一定有 $l\le p<r$，其中 $p$ 是 $l$ 所在块的最后一个位置。

把所有在同一块的 $l$ 对应的询问 $[l,r]$ 放在一起处理。

因为这些询问中 $r$ 单调不增，所以维护一个指针从 $p+1$ 开始扫描，把元素加入到集合，处理所有询问即可，右边界移动的复杂度为 $O(n\sqrt{n})$。

这些询问中 $l$ 与 $p$ 之间的距离不超过 $\sqrt{n}$，对于这一部分可以暴力，对于每个询问都从 $p$ 到 $l$，复杂度 $O(n\sqrt{n})$。

这时候发现，在不借助减操作的情况下，仅在集合内添加元素，左右边界的移动复杂度依然达到了 $O(n\sqrt{n})$。

这就是回滚莫队。下面给出本题的代码。

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <vector>
#include <cmath>
using namespace std;
const int N=1e5+10;
int n,q,a[N],b[N],t,B,mx;
struct node{int l,r,id;};
long long ans[N],c[N];
bool cmp(node a,node b){
	return a.r<b.r;
}
void add(int x,long long &u){
	c[x]++;
	u=max(u,c[x]*b[x]);
	return;
}
void del(int x){
	c[x]--;
	return;
}
vector<node>Q[N];
int main(){
	scanf("%d %d",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%d",a+i);
		b[i]=a[i];
	}
	sort(b+1,b+1+n);B=sqrt(n);
	t=unique(b+1,b+1+n)-(b+1);
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+1+t,a[i])-b;
	}
	for(int i=1;i<=q;i++){
		int l,r;
		long long res=0;
		scanf("%d %d",&l,&r);
		if((l-1)/B==(r-1)/B){
			for(int j=l;j<=r;j++){
				c[a[j]]++;
				res=max(res,c[a[j]]*b[a[j]]);
			}
			for(int j=l;j<=r;j++){
				c[a[j]]--;
			}
			ans[i]=res;
		}else{
			Q[(l-1)/B+1].push_back(node{l,r,i});
			mx=max(mx,(l-1)/B+1);
		}
	}
	long long res=0,tmp=0,cnt=0;
	for(int i=1;i<=mx;i++){
		sort(Q[i].begin(),Q[i].end(),cmp);
		int r=i*B,l=r+1;res=0;
		for(auto j:Q[i]){
			int ql=j.l,qr=j.r;tmp=0;
			while(r<qr)add(a[++r],res);tmp=res;
			while(l>ql)add(a[--l],tmp),++cnt;
			for(int j=1;j<=cnt;j++)del(a[l++]);
			ans[j.id]=max(ans[j.id],tmp),cnt=0;
		}
		while(r>i*B)del(a[r--]);
	}
	for(int i=1;i<=q;i++){
		printf("%lld\n",ans[i]);
	}
	return 0;
}
```


如有错误，请指出。
