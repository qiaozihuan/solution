## sol

极角排序模板，然后我交了整整十三发才过啊！

[死亡记录](https://www.luogu.com.cn/record/list?pid=P5955&user=761444&page=1)真没招了。

所有向量平移到 $(0,0)$ 显然不会影响最后的结果。同时我们发现可以找到一条直线 $l$ 使得不存在与 $l$ 共线的向量。

这时候在 $l$ 两侧分别把向量加起来取 $\max$ 就是答案。

为什么这时候取一侧的就一定是答案？

首先，对于 $l$ 的一侧，若取另一侧向量一定不优。其次，对于 $l$ 一侧取少部分向量，我们考虑将 $l$ 一侧按照 $90^\circ$ 分割成两个部分，一个部分合出一个向量，最后顶多就是 $90^\circ$ 左、上、右三个部分。而发现三个部分任少一个向量都会导致不优。

因此取全部就可以了。

然后就是 `atan2` 函数可以在获得 $\arctan$ 的同时判断第几象限，这无疑对极角排序带来便利。

我们直接按照向量的角度排序，然后发现取得一定是个连续段，这样就可以滑动窗口做，窗口里向量最大夹角严格小于 $\pi$ 这个值。

注意一下一些角度的处理就差不多了。时间瓶颈在排序。

## ac code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double ld;
const ld pi(acos(-1)),eps(1e-8);
int n;
const int N(2e5+5);
struct node{
	int x,y;
	ld ang;
}a[N<<1];
inline bool cmp(node a,node b){
	return a.ang<b.ang;
}
ll sx,sy,ans;
int l(1),r(1);
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i(1);i<=n;++i){
		cin>>a[i].x>>a[i].y;
		a[i].ang=atan2(a[i].y,a[i].x);
	} 
	sort(a+1,a+n+1,cmp);
	for(int i(1);i<=n;++i){
		a[i+n]=a[i];
		a[i+n].ang=a[i].ang+pi+pi;
	}
	for(;l<=n;){
		if(r<=l){
			r=l;
			sx=sy=0;
		}
		for(;r<n+l && a[r].ang-a[l].ang<pi+eps;){
			sx+=a[r].x;
			sy+=a[r].y;
			++r;
			ans=max(ans,sx*sx+sy*sy);
		}
		ans=max(ans,sx*sx+sy*sy);
		sx-=a[l].x; sy-=a[l].y;
		++l;
		ans=max(ans,sx*sx+sy*sy);
	}
	cout<<ans;
	return 0;
}
```
