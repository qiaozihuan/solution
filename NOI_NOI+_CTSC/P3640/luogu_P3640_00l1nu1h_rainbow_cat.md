### Test 1 & 3
这两个点很好做 Floyd 复杂度为 $O(V^3)$ 构造 $101$ 个点和 $1$ 个询问即可。
### Test 7
这种回溯算法应该会被完全图卡飞，往完全图上再挂些点凑满刚好 $1501$ 条边即可。
### Test 8
为了避免回溯，只构造两种颜色，也就是说二分图，$T=3004$ 所以 $E=1501$。
### Test 2 & 5
注意到优化的 BellmanFord 是只要没有变化就退出，为了让最短路每次都有变化，考虑负环，同时要避免源点在负环里面，这样就可以卡到 $O(QVE)$。
```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
	freopen("5.txt","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cout<<300<<'\n';
	cout<<"1 1 -1\n1 2 -1\n1 0 -1\n";
	int st=4,ed=0;
	for(int i=3;i<=3;i++)
	{
		cout<<299<<' ';
		for(int j=0;j<300;j++)if(i!=j)cout<<j<<' '<<1<<' ';
		cout<<'\n';
	}
	for(int i=4;i<=40;i++)cout<<"1 4 1\n";
	for(int i=41;i<=299;i++)cout<<0<<'\n';
	cout<<10<<'\n';
	for(int i=1;i<=10;i++)cout<<99<<' '<<i<<'\n';
	return 0;
}
```
### Test 4 & 6
正边权是无法卡的，考虑负边权。   
这个算法不是堆优化 dijkstra，而是堆优化 spfa。  
具体的可以看这个博客：https://blog.csdn.net/Python13131313/article/details/143192182 。   
![](https://cdn.luogu.com.cn/upload/image_hosting/eory8k0z.png)   
这样构造即可，因为 SPFA 就会被骗去走更远的路而每次都要重复入堆，自然就变为指数级的了。   
这里 $V=33,Q=6$。
```cpp
#include<bits/stdc++.h>
using namespace std;
int cnt;
int main()
{
	freopen("6.txt","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cout<<33<<'\n';
	for(int i=0;i<=30;i+=2)
	{
		if(i)cout<<2<<' '<<i-2<<' '<<0<<' '<<i-1<<' '<<1<<'\n';
		else cout<<0<<'\n';
		cout<<1<<' '<<i<<' '<<(-1<<++cnt)<<'\n';
	}
	cout<<2<<' '<<30<<' '<<0<<' '<<31<<' '<<1<<'\n';
	cout<<6<<'\n';
	for(int i=1;i<=6;i++)cout<<32<<' '<<0<<'\n';
	return 0;
}
```
