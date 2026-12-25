初中几何题。

如果两个点的视角在圆上的投影不相交，那么两点间的连线一定穿过圆，所以两点之间不能看见，如下图所示。![](https://cdn.luogu.com.cn/upload/image_hosting/qgpchkkl.png)如果两点之间能看到，那么两点之间的连线一定不穿过圆，因此两点的视角在圆上的投影一定相交。

考虑这段投影的辐角范围。显然为 $[a-b,a+b]$，其中 $a$ 为点的辐角，$b$ 为这段投影的弧度。

所以我们只需要计算环上有多少对相交的线段即可。按照套路，先拆环，然后排序，枚举线段的右端点，并二分即可。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define S s[i].second
using namespace std;
int n,m;double r,x,y,a,b;pair<double,double>s[1<<17];
const double P=acos(-1);
int main(){
	cin>>n>>r;
	for(int i=1;i<=n;i++){
		cin>>x>>y;
    a=atan2(y,x),b=acos(r/sqrt(x*x+y*y));
		if(a-b<0)a+=2*P;
		s[i]={a-b,a+b};
	}sort(s+1,s+n+1);
	for(int i=1;i<=n;i++)s[n+i]={s[i].first+2*P,S+2*P};
	for(int i=1;i<=n;i++)m+=lower_bound(s+1,s+2*n+1,make_pair(S,S))-s-1-i;
	cout<<m<<endl;
}
```
