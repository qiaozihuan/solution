upd on 2026.11.18：把几处“并”改成了“交”，无需改成[题解爆破贴](https://www.luogu.com.cn/discuss/1435357)的写法。

[题目传送门](https://www.luogu.com.cn/problem/P10624)

## 前置知识

- 自适应辛普森法。
- 二维计算几何基础。

## 题意简述

求给定半圆和多边形的面积交。

## 题目分析

这个图形很不规则，考虑直接定积分爆算。设 $f(x)$ 表示横坐标为 $x$ 时纵坐标的截距和，如果我们能知道 $f(x)$ 的值，我们就可以枚举每一段长为 $0.5$（~~别问为什么是 $0.5$，交了好几发~~）的区间，然后用**自适应辛普森法**求出这段区间对应的面积。

对于 $f(x)$，注意到多边形边数较少，考虑所有与过 $(x,0)$ 垂直于 $x$ 轴直线相交的边，计算出对应的 $y$，然后**奇内偶外**做一下即可，注意由于是和半圆的面积交，每段的长度都要与 $[0,\sqrt{r^2-x^2}]$ 取交。

时间复杂度取决于参数。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,i;
long double r,s,j;
struct P{long double x,y;}p[105];
long double f(long double x){
	int i;
	long double s=0,y=sqrt(r*r-x*x);
	vector<long double>v;
	for(i=0;i<n;i++)
		if((p[i].x-x)*(p[(i+1)%n].x-x)<0)
			v.push_back((p[(i+1)%n].y-p[i].y)/(p[(i+1)%n].x-p[i].x)*(x-p[i].x)+p[i].y);
			//代入直线的两点式算交点纵坐标
	sort(v.begin(),v.end());
	for(i=1;i<v.size();i+=2)
		s+=max(min(v[i],y)-max(v[i-1],(long double)0),(long double)0);//奇内偶外
	return s;
}
long double simpson(long double l,long double r){return (f(l)+4*f((l+r)/2)+f(r))*(r-l)/6;}
long double g(long double l,long double r,long double s,long double e){
	long double a=simpson(l,(l+r)/2),b=simpson((l+r)/2,r);
	if(fabs(a+b-s)<e)return a+b;
	return g(l,(l+r)/2,a,e/2)+g((l+r)/2,r,b,e/2);
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	srand(time(0));
	cin>>n>>r;
	for(i=0;i<n;i++){
		cin>>p[i].x>>p[i].y;
		p[i].x+=rand()*1e-15/RAND_MAX;//随机扰动防止/0
		p[i].y+=rand()*1e-15/RAND_MAX;
	}
	for(j=-r;j<r;j+=0.5)s+=g(j,j+0.5,f(j+0.5)-f(j),1e-6);//对每一段区间做自适应辛普森法
	cout<<fixed<<setprecision(5)<<s;
}
```
