### 前置题目：
[P7883 平面最近点对（加强加强版）](https://www.luogu.com.cn/problem/P7883)。
### 分析：
根据前置题目的思路，我们来分析这一题。

将题意转化一下，就变成了求平面内互不相同的三个点之间的最小距离。

还是分治，主要来讲一下左右的合并方法。首先讨论一下三点的位置关系：设当前的最小答案为 $d$，如果三点不在一条直线上，那么构成一个三角形，因为三角形两边之和大于第三边，所以最长的边 $< \dfrac{d}{2}$。如果在一条直线上，则最长的边 $\le \dfrac{d}{2}$。所以只需要筛选 $\le \dfrac{d}{2}$ 的边就行了。其他方法与前置题目一样，就不过多赘述。

时间复杂度的证明与前置题目类似，只不过是多选了几个点而已，算上排序的时间复杂度，所以最后是 $O(n\log^2n)$。
### Code:

```cpp
#include<bits/stdc++.h>
#define N 400005
#define ll long long
#define D double
using namespace std;
struct node{
	ll x,y;
}e[N],L[N],R[N];
int n;
inline bool cmpx(node x,node y){
	return x.x<y.x;
}
inline bool cmpy(node x,node y){
	return x.y<y.y;
}
inline D get(node a,node b,node c){
	return sqrt(1ll*(a.x-b.x)*(a.x-b.x)+1ll*(a.y-b.y)*(a.y-b.y))+
		   sqrt(1ll*(a.x-c.x)*(a.x-c.x)+1ll*(a.y-c.y)*(a.y-c.y))+
		   sqrt(1ll*(c.x-b.x)*(c.x-b.x)+1ll*(c.y-b.y)*(c.y-b.y));
}
D solve(int l,int r){
	if(l==r or l+1==r) return 9e18;
	if(l+2==r) return get(e[l],e[l+1],e[r]);
	int mid=l+r>>1;
	D ans=min(solve(l,mid),solve(mid+1,r));
	int cntl=0;
	for(int i=l;i<=r;i++){
		if(abs(e[mid].x-e[i].x)<ans/2){
			L[++cntl]=e[i];
		}
	}
	sort(L+1,L+cntl+1,cmpy);
	for(int i=1;i<=cntl;i++){
		for(int j=i+1;j<=cntl;j++){
			if(L[j].y-L[i].y>=ans/2) break;
			for(int k=j+1;k<=cntl;k++){
				if(L[k].y-L[i].y>=ans/2 or L[k].y-L[j].y>=ans/2) break;
				ans=min(ans,get(L[i],L[j],L[k]));
			}
			
		}
	}
	return ans;
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		scanf("%lld%lld",&e[i].x,&e[i].y);
	}
	sort(e+1,e+n+1,cmpx);
	printf("%.6lf",solve(1,n));
	return 0;
} 
```
