### 题意

给出 $n$ 个点，选出三个，使得这三个点两两距离之和最小，求出这个距离之和。

### 分析

类似平面最近点对的做法，进行分治。一段区间内的答案即左区间、右区间，以及跨区间的答案，三者取最小值即可。

记左右区间最小值为 $d$。

显然的，跨区间的三点必须满足其 $x$ 坐标与最中间那个点的 $x$ 坐标差小于 $\dfrac d2$。

为什么呢？

因为三角形两边之和大于第三边，所以最长边小于周长的一半。

在这些点中按 $y$ 坐标排序，就可以直接枚举三点，使得两两 $y$ 坐标之差小于 $\dfrac d2$，那么这些点就是可能可以计入答案的。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define db double
const int N=2e5+10;
int n,b[N];pair<int,int>a[N];
db dis(pair<int,int>a,pair<int,int>b){
	return sqrt(1ll*(a.first-b.first)*(a.first-b.first)+1ll*(a.second-b.second)*(a.second-b.second));
}db solve(int l,int r){
	if(r-l<=2)return r-l==2?dis(a[l],a[l+1])+dis(a[l+1],a[r])+dis(a[l],a[r]):9e18;
	int mid=l+r>>1,cnt=0;db ret=min(solve(l,mid),solve(mid+1,r));
	for(int i=l;i<=r;i++)if(abs(a[mid].first-a[i].first)<ret/2)b[++cnt]=i;
	sort(b+1,b+cnt+1,[](int x,int y){return a[x].second<a[y].second;});
	for(int i=1;i<=cnt;i++)
		for(int j=i+1;j<=cnt&&a[b[j]].second-a[b[i]].second<ret/2;j++)
			for(int k=j+1;k<=cnt&&a[b[k]].second-a[b[i]].second<ret/2;k++)
				ret=min(ret,dis(a[b[i]],a[b[j]])+dis(a[b[i]],a[b[k]])+dis(a[b[j]],a[b[k]]));
	return ret;
}int main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i].first>>a[i].second;
	sort(a+1,a+n+1,[](pair<int,int>a,pair<int,int>b){return a.first<b.first;});
	printf("%.6lf\n",solve(1,n));
	return 0;
}
```
