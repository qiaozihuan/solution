考虑一个最简单的构造：直接用一个足够大的矩形来围住。但这是不优的。因为直接横向或竖向相连的相邻块只能在 $x,y$ 坐标的一个上改变 $1$，而斜着链接会同时让两个坐标改变 $1$。所以最优的构造应当用斜着的边来替代横和竖的边。

考虑如下构造：用一个倾斜 $45$ 度的矩形来围：
![](https://cdn.luogu.com.cn/upload/image_hosting/8bfduoaq.webp)

这样看上去有一些地方多伸出去了一部分，但实际上把这些部分平移回来之后形状就和题目给的那个构造相同。所以这个构造是最优的。考虑计算答案，对于这种倾斜 $45$ 度的东西有常见套路旋转坐标系（曼哈顿距离转切比雪夫距离），有新坐标 $x'=x+y,y'=x-y$。然后在新的坐标上找最大/小坐标值即可。答案即为 $4+\max x' - \min x' +\max y'-\min y'$。

但注意有这样的特殊情况：
![](https://cdn.luogu.com.cn/upload/image_hosting/16rvph90.webp)

蓝色是原本的构造。不难发现中间的关键块是不联通的，要改为红色的构造（向右平移一下）。这种情况答案要 $+1$，要特判一下。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n;cin>>n;
	int mx1=-1e18,mn1=1e18,mx2=-1e18,mn2=1e18;
	for(int i=1;i<=n;i++){
		int x,y;cin>>x>>y;
		int a=x+y,b=x-y;
		mx1=max(mx1,a),mn1=min(mn1,a);
		mx2=max(mx2,b),mn2=min(mn2,b);
	}
	int len=4+mx1-mn1+mx2-mn2;
	if((mx1==mn1||mx2==mn2)&&n>1)cout<<len+1;
	else cout<<len;
	return 0;
}
```
:::
