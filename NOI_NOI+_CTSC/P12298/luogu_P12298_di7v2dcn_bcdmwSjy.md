这道题和[传送带](https://www.luogu.com.cn/problem/P2571)那道题非常相似，首先我们先求出两个金字塔的中心点的位置，再枚举 $4\times4$ 种从一个金字塔的一边下来，再从另一个金字塔的一边上去的情况（其实有用的情况只有四种，我比较懒就全写上了）。

对于每一种情况，设从第一个金字塔下来的点为 $u$，从第二个金字塔上去的点为 $v$，显然在金字塔上和在地面上都要走直线。

假设我们已经得到了 $u$，那就要计算 $dis(u,v)+\sqrt{dis(v,mid_2)^2+h_2^2}$ 的最小值，这是一个单谷（或单调，此时最优解的位置在端点处）函数，因为越远离最优解的位置答案越大，我们可以使用三分求出 $v$ 的位置。

同理，我们也可以三分出 $u$ 的位置，计算即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const double eps=1e-7;

struct Point{
	double x,y;
	inline double dis(const Point &p) const{
		return hypot(x-p.x,y-p.y);
	}
	inline Point operator + (const Point &p) const{
		return {x+p.x,y+p.y};
	}
	inline Point operator - (const Point &p) const{
		return {x-p.x,y-p.y};
	}
	inline Point operator / (double t) const{
		return {x/t,y/t};
	}
	inline Point r90() const{
		return {-y,x};
	}
};

Point a,b,c,d,u,v,mid1,mid2;
double h1,h2;

inline double get(double x){
	v.x=c.x+(d.x-c.x)*x;
	v.y=c.y+(d.y-c.y)*x;
	return u.dis(v)+hypot(v.dis(mid2),h2);
}

inline double calc(double x){
	u.x=a.x+(b.x-a.x)*x;
	u.y=a.y+(b.y-a.y)*x;
	double l=0,r=1;
	while (r-l>eps){
		double lmid=l+(r-l)/3.0;
		double rmid=r-(r-l)/3.0;
		if (get(lmid)<get(rmid)) r=rmid;
		else l=lmid;
	}
	return get(l)+hypot(mid1.dis(u),h1);
}

inline double calc_ans(){
	double l=0,r=1;
	while (r-l>eps){
		double lmid=l+(r-l)/3.0;
		double rmid=r-(r-l)/3.0;
		if (calc(lmid)<calc(rmid)) r=rmid;
		else l=lmid;
	}
	return calc(l);
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	Point v11,v12,v21,v22;
	cin>>v11.x>>v11.y>>v12.x>>v12.y>>h1;
	cin>>v21.x>>v21.y>>v22.x>>v22.y>>h2;

	Point d1=v12-v11,d2=v22-v21;
	mid1=v11+(d1+d1.r90())/2;
	mid2=v21+(d2+d2.r90())/2;
	double ans=1e100;
	a=v11;
	for (int i=0;i<4;i++){
		b=a+d1;
		d1=d1.r90();
		c=v21;
		for (int j=0;j<4;j++){
			d=c+d2;
			d2=d2.r90();
			ans=min(ans,calc_ans());
			c=d;
		}
		a=b;
	}
	cout<<fixed<<setprecision(10)<<ans;
	return 0;
}
```
