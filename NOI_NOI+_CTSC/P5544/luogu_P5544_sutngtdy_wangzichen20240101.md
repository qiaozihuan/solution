模拟退火，一种高级的骗分方法。

在这题中，我们只需对某点为起始点做模拟退火，从而求出最终答案。

发现起点过于随机可能会导致答案区域离敌人太远，导致无法求出最终答案。

考虑对所有 $q_i,p_i$ 做模拟退火，这样就可以覆盖所有敌人。但是由于 $M\le 10^3$，时间会超过限制。因此我们以 $\frac{3}{4}$ 的概率做模拟退火，再调一下参就可以了。

代码的参数参考了二楼大佬的题解。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1010;
const double Mx = RAND_MAX;
int n,m,r,ans;
struct build{
	int x,y,rr;
}a[N];
struct s{
	int p,q;
}b[N];
struct str{
	double x,y;
};
inline double dis(double x,double y,double nx,double ny){
	return sqrt((x - nx) * (x - nx) + (y - ny) * (y - ny));
}
inline int f(double x,double y){
	double nr = r;
	int cnt = 0;
	for(int i = 1;i <= n;++i){
		nr = min(nr,dis(x,y,a[i].x,a[i].y) - a[i].rr);
	}
	for(int i = 1;i <= m;++i){
		if(dis(x,y,b[i].p,b[i].q) <= nr) cnt++;
	}
	return cnt;
}
inline void SA(double x,double y){
	str ld = {x,y};
	for(double t = 2000;t >= 1e-10;t *= 0.999){
		int ldv = f(ld.x,ld.y);
		str nw;
		nw.x = ld.x + (rand() * 2.0 - Mx) * t;
		nw.y = ld.y + (rand() * 2.0 - Mx) * t;
		int nwv = f(nw.x,nw.y);
		int dt = nwv - ldv;
		if(dt >= 0 || exp(-((double)dt / t)) * Mx < rand()){
			ld = nw;
			ldv = nwv;
		}
		if(ldv > ans) ans = ldv;
	}
}
int main(){
	srand(132052);
	cin >> n >> m >> r;
	for(int i = 1;i <= n;++i){
		cin >> a[i].x >> a[i].y >> a[i].rr;
	}
	for(int i = 1;i <= m;++i){
		cin >> b[i].p >> b[i].q;
	}
	for(int i = 1;i <= m;++i){
        if(((double)clock() / CLOCKS_PER_SEC) > 0.94) break;
		if((int)rand() % 4 != 0) SA(b[i].p,b[i].q);
	}
	cout << ans;
	return 0;
}
```
