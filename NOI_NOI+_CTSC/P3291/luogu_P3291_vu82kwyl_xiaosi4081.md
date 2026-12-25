显然的进行一些推导，贪心的想一方要获得最大肯定要牺牲完另一方。

设攻击力和防御力分别为 $c_1, c_2$。

则当取最大攻击力时，$kb = c_2$，则 $k = \frac{c_2}b$，此时攻击力为 $c_1+ka = c_1+\frac{c_2a}b = \frac{c_1b+c_2a}{b}$。

同理的也能得到最大防御力为 $\frac{c_1b+c_2a}a$

化简得到战斗力为 $c_1+c_2+\frac{c_1a}{b}+\frac{c_2b}a$。

不妨设 $x = \frac a b$，则战斗力为 $c_1+c_2+c_1x+\frac{c_2}x$。

则此时二分答案 $ans$，则要求所有的妖怪 $c_1+c_2+c_1x+\frac{c_2}x \leq ans$，两边同乘 $x$（因为 $a, b > 0$ 所以 $x > 0$）后变成了二次函数题，因为 $c_1 > 0$ 这个二次函数上开口，$x$ 肯定是在一段连续的区间内，且 $x$ 的最小取值和最大取值是 $c_1x^2+(c_1+c_2-ans)x+c_2 = 0$ 的两个根，这个可以直接硬算。

最后，把枚举每个妖怪求出来的 $x$ 的区间并起来，然后判断 $x$ 是否有解即可。


```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6+5; 
int n, c1[N], c2[N];
bool chk(double ans){
	double minx, maxx;
	minx = -1e9, maxx = 1e9;
	for(int i = 1; i <= n; i++){
		double a = c1[i], b = c1[i]+c2[i]-ans, c = c2[i];
		double delta = b*b-4*a*c;
		if(delta < 0) return 0;
		delta = sqrt(delta); 
		minx = max(minx, (-b-delta)/a);
		maxx = min(maxx, (-b+delta)/a);
		if(minx > maxx) return 0;
	} return 1;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> c1[i] >> c2[i];
	double l = 0, r = 1e9;
	while(r-l > 1e-6){
		double mid = (l+r)/2;
		if(chk(mid)) r = mid;
		else l = mid;
	}
	cout << fixed << setprecision(4) << r << '\n';
	return 0;
}
```
