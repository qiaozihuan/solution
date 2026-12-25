考虑枚举四边形的对角线。

分别求出对角线两侧的点中，和对角线形成三角形的面积的最大值，最后再合并两侧的答案。

假设对角线的两个点是 $(x_1,y_1),(x_2,y_2)$，则再选出点 $(x,y)$ 组成的有向面积的 $2$ 倍为

$$
((x_2,y_2)-(x_1,y_1))\times((x,y)-(x_1,y_1))\\
=(x_2-x_1,y_2-y_1)\times(x-x_1,y-y_1)\\
=(x_2-x_1)(y-y_1)-(y_2-y_1)(x-x_1)\\
=xy_1-xy_2+x_1y_2-x_1y+x_2y-x_2y_1\\
=x(y_1-y_2)+y(x_2-x_1)+x_1y_2-x_2y_1
$$

由于是有向面积，在统计一边时另一边的点形成的面积为负，不可能成为最大值，恰好没有影响。

$x_1y_2-x_2y_1$ 是常数，要维护 $x(y_1-y_2)+y(x_2-x_1)$ 的最大值，套用[这个 Trick](https://www.cnblogs.com/Jokersen/p/22879767)可以做到 $\mathcal O(\log n)$ 查询。

注意当一边三角形面积 $\le0$ 时，说明这条对角线一定是不合法的，要设置为 $-\infty$。

总时间复杂度 $\mathcal O(n^2\log n)$。

```cpp
#include<bits/stdc++.h>
#define Arr vector<Point>
using namespace std;using db=long double;db ans;
constexpr db eps=1e-7;int n;struct Point{db x,y;};Arr A,B;
db cross(Point A,Point B,Point C){return (B.x-A.x)*(C.y-A.y)-(B.y-A.y)*(C.x-A.x);}
void Gethull(Arr &A,const Arr &a,bool op){auto check=[&](db x){return op?x<eps:x>-eps;};
	for(int i=0;i<a.size();i++){for(;A.size()>=2&&check(cross(A[A.size()-2],A.back(),a[i]));A.pop_back());A.emplace_back(a[i]);}}
db qry(const Arr &a,db x,db y){
	auto f=[&](int i){return a[i].x*x+a[i].y*y;};int l=0,r=(int)a.size()-1;
	for(int mid=l+r>>1;l<=r;mid=l+r>>1) f(mid+1)-f(mid)>eps?(l=mid+1):(r=mid-1);return f(l);
}db qry(Point x,Point y){db v=qry(x.x<=y.x?A:B,x.y-y.y,y.x-x.x)+x.x*y.y-x.y*y.x;return v<eps?-INFINITY:v;}
int main(){
	scanf("%d",&n);Arr P(n);
	for(int i=0;i<n;i++) scanf("%Lf%Lf",&P[i].x,&P[i].y);
	sort(P.begin(),P.end(),[](Point x,Point y){
		return abs(x.x-y.x)<eps?x.y<y.y:x.x<y.x;
	}),Gethull(A,P,0),Gethull(B,P,1);
	for(int i=0;i<n;i++) for(int j=0;j<i;j++)
		ans=max(ans,qry(P[i],P[j])+qry(P[j],P[i]));
	printf("%.3Lf",ans/2);
	return 0;
}
```
