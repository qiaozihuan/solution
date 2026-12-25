首先考虑如何求出 $m$，这是一个经典的贪心问题，按照 $r$ 排序，可以选就选，容易证明是对的。

考虑如何对于每一个选的区间 $[l_i,r_i]$，如果选了这个区间，则还可以选最多多少个区间并保证不会对答案产生贡献。

我们发现，如果选的相邻两个区间的编号为 $i,j$，则如果选择 $i$，$[i+1,j-1]$ 这一段编号的区间一定不会产生新的贡献。

我们只需要按照贡献从大到小排序，因为要选的是 $\frac{1}{2}$，所以说一定可以选出 $\frac{n-m}{2}$ 的不对剩下点产生贡献的点。

代码是简单的，如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int MAXN=1e5+5;
struct node{
	int l,r,id;
}p[MAXN];
struct Point{
	int l,r;
}ans[MAXN];
inline bool cmp(node x,node y){
	return x.r<y.r;
}
inline bool cmp2(Point x,Point y){
	return x.r-x.l>y.r-y.l;
}
inline void solve(){
	int n;
	scanf("%d",&n);
	for(int i=1;i<=n;++i){
		scanf("%d %d",&p[i].l,&p[i].r);
		p[i].id=i;
	}
	sort(p+1,p+n+1,cmp);
	int res=0,now=0;
	for(int i=1;i<=n;++i){
		if (p[i].l>now){
			now=p[i].r;
			ans[++res].l=i;
			ans[res-1].r=i;
		}
	}
	ans[res].r=n+1;
	int cnt=(n-res)/2;
	sort(ans+1,ans+res+1,cmp2);
	for(int i=1;i<=res/2;++i){
		printf("%d ",p[ans[i].l].id);
		for(int j=ans[i].l+1;j<=ans[i].r-1;++j){
			if (cnt==0) break;
			printf("%d ",p[j].id);
			--cnt;
		}
	}
	printf("\n");
}
int main(){
	int T;
	scanf("%d",&T);
	while (T--){
		solve();
	}
	return 0;
}
```
