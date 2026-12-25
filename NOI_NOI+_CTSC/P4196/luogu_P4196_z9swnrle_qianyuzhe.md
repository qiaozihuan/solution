**这是一篇自适应辛普森法的题解，如果要学习正解请移步其它题解。**

虽然本题是半平面交的模板题，但是注意到熟悉的面积并和良心的数据范围，我们考虑使用[自适应辛普森法](https://www.luogu.com.cn/problem/P4525)爆算。

套上自适应辛普森法的板子，我们考虑令被积函数 $f(X)$ 表示 $x=X$ 时纵坐标的截距和。

枚举每个多边形的每条边，把其与 $x=X$ 的交点存下来排序，然后对于相邻的两个交点，所夹区间在面积并内当且仅当两个交点都在面积并内（含边界）。事实上因为是凸多边形，所以满足条件的区间不多于 $1$ 个。

于是问题转换为判断一个点是否在多边形内。为了最大限度地减少码量，我们考虑直接复用刚才的代码，使用**奇偶规则**判断射线 $(x=X,y\ge Y)$ 是否与每个多边形均有奇数个交点。事实上因为是凸多边形，所以只判是否等于 $1$ 即可。

玄学调参即可通过，目前是最劣解，当然我的实现较差，如果实现得好复杂度是可以做到接近正解的。

相比 S&I 算法，优点是码量小、思路简单，缺点是精度低。

```cpp
#include<bits/stdc++.h>
#define db long double
#define A for(j=0;j<m[i];j++)if((x[i][j]-X)*(x[i][(j+1)%m[i]]-X)<0)//判断线段是否与x=X相交
#define B (y[i][(j+1)%m[i]]-y[i][j])/(x[i][(j+1)%m[i]]-x[i][j])*(X-x[i][j])+y[i][j]//用直线的点斜式求交点纵坐标
using namespace std;
int n,i,j,m[15];
db s,x[15][55],y[15][55];
vector<db>v;
bool check(db X,db Y){//判断一点是否在所有多边形内部
	int c,i,j;
	for(i=0;i<n;i++){
		c=0;
		A c+=(B<Y);
		if(!(c&1))return 0;
	}
	return 1;
}
db f(db X){//求x=X时纵坐标的截距和
	int i,j;
	db s=0;
	vector<db>v;
	for(i=0;i<n;i++)A v.push_back(B);
	sort(v.begin(),v.end());
	for(i=1;i<v.size();i++)if(check(X,v[i-1]+1e-15)&&check(X,v[i]-1e-15))s+=v[i]-v[i-1];
	return s;
}
db simpson(db l,db r){return (f(l)+4*f((l+r)/2)+f(r))*(r-l)/6;}
db g(db l,db r,db s,db e){//自适应辛普森法
	db a=simpson(l,(l+r)/2),b=simpson((l+r)/2,r);
	return abs(a+b-s)<e?a+b:g(l,(l+r)/2,a,e/2)+g((l+r)/2,r,b,e/2);
}
mt19937 rnd(time(0));
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	for(i=0;i<n;i++){
		cin>>m[i];
		for(j=0;j<m[i];j++){
			cin>>x[i][j]>>y[i][j];
			x[i][j]+=rnd()/1e20;//随机扰动防边界 
			y[i][j]+=rnd()/1e20;
			v.push_back(x[i][j]);
		}
	}
	sort(v.begin(),v.end());
	for(i=1;i<v.size();i++)s+=g(v[i-1],v[i],0,1e-8);//对每段区间做自适应辛普森法，提高精度
	cout<<fixed<<setprecision(3)<<s;
}
```
