首先考虑枚举油井经过的沉积物端点。假设当前枚举的端点为 $(p_x,p_y)$，那么一条油井就可以由它在地面上的落点 $x$ 唯一确定。

设地面高度为 $H$，油井连接 $(p_x,p_y)$ 和 $(x,H)$。根据直线的两点式，油井在高度 $y$ 处的横坐标为：

$$
X(y)=p_x+\frac{x-p_x}{H-p_y}(y-p_y)
$$

接下来考虑一条高度为 $y$、左右端点分别为 $(l,y)$ 和 $(r,y)$ 的沉积物。要使油井经过它，只需要满足：

$$
l\leq X(y)\leq r
$$

代入上面的表达式：

$$
l\leq p_x+\frac{x-p_x}{H-p_y}(y-p_y)\leq r
$$

整理一下，就能得到地面落点 $x$ 的合法范围：

$$
p_x+\frac{(l-p_x)(H-p_y)}{y-p_y}
\leq x\leq
p_x+\frac{(r-p_x)(H-p_y)}{y-p_y}
$$

如果 $y<p_y$，不等式两边的顺序需要反过来，最后统一取两个端点的较小值和较大值即可。这样每条沉积物都对应一个地面落点区间，区间的权值就是它的长度 $w=r-l$。

于是问题就变成选择一个落点 $x$，使得所有包含 $x$ 的区间权值之和最大，直接离散化所有区间端点，再用差分维护覆盖权值，扫描一遍即可得到最大值。

另外，如果某条沉积物与当前枚举的端点处于同一高度，那么油井经过该端点时，只要它包含 $p_x$，就一定能够经过这条沉积物。因此，这部分沉积物需要直接累加，记为 $sum$，最终答案就是：

$$
sum+\max_x\sum_{x\in [L_i,R_i]}w_i
$$

最后枚举每条沉积物的两个端点，分别计算答案，取最大值即可。

为什么只枚举端点就够了？如果一条最优油井没有经过任何沉积物端点，那么可以保持方向平移它，直到第一次碰到某个沉积物端点。由于原本经过的沉积物不会丢失，开采量也不会减少。因此一定存在一条经过沉积物端点的最优油井。

每次枚举一个端点，需要处理 $O(n)$ 个区间，排序和扫描的复杂度为 $O(n\log n)$，所以总时间复杂度为：$O(n^2\log n)$。

代码实现较为丑陋。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n , ans;
int mark[5005];
struct node{
	int x1 , x2 , y;
} a[5005];
struct seg{
	long double l , r;
	int val;
} b[5005];
map<long double , int> mp;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0) , cout.tie(0);
	cin >> n;
	for(int i = 1 ; i <= n ; i++){
		cin >> a[i].x1 >> a[i].x2 >> a[i].y;
		if(a[i].x1 > a[i].x2) swap(a[i].x1 , a[i].x2);
	}
	for(int i = 1 ; i <= n ; i++){
		int px = a[i].x1 , py = a[i].y;
		int sum = 0 , cnt = 0;
		mp.clear();
		for(int j = 1 ; j <= n ; j++){
			if(a[j].y == a[i].y){
				if(px >= a[j].x1 && px <= a[j].x2) sum += (a[j].x2 - a[j].x1);
			} 
			else{
				if(a[j].y > py){
					b[++cnt] = {(long double)(a[j].x1 - px) * (2000000. - py) * 1. / (1.0 * (a[j].y - py)) + px * 1.0 , (long double)(a[j].x2 - px) * (2000000. - py) * 1. / (1.0 * (a[j].y - py)) + px * 1.0 , a[j].x2 - a[j].x1};
				}
				else{
					b[++cnt] = {(long double)(px - a[j].x1) * (2000000. - a[j].y) * 1. / (1.0 * (py - a[j].y)) + a[j].x1 * 1.0 , (long double)(px - a[j].x2) * (2000000. - a[j].y) * 1. / (1.0 * (py - a[j].y)) + a[j].x2 * 1.0 , a[j].x2 - a[j].x1}; 
				}
			}
		}
		int lst = 0;
		for(int i = 1 ; i <= cnt ; i++){
			mp[b[i].l] = 1 , mp[b[i].r] = 1;
			if(b[i].l > b[i].r) swap(b[i].l , b[i].r);
		}
		for(auto i : mp) mp[i.first] = ++lst;
		for(int i = 1 ; i <= cnt ; i++){
			mark[mp[b[i].l]] += b[i].val;
			mark[mp[b[i].r] + 1] -= b[i].val;
		}
		int sss = mark[0];
		for(int i = 1 ; i <= lst + 1 ; i++){
			mark[i] += mark[i - 1];
			sss = max(sss , mark[i]);
		}
		ans = max(ans , sum + sss);
		for(int i = 0 ; i <= lst + 1 ; i++) mark[i] = 0;
		
		
		px = a[i].x2 , py = a[i].y;
		sum = 0 , cnt = 0;
		mp.clear();
		for(int j = 1 ; j <= n ; j++){
			if(a[j].y == a[i].y){
				if(px >= a[j].x1 && px <= a[j].x2) sum += (a[j].x2 - a[j].x1);
			} 
			else{
				if(a[j].y > py){
					b[++cnt] = {(long double)(a[j].x1 - px) * (2000000. - py) * 1. / (1.0 * (a[j].y - py)) + px * 1.0 , (long double)(a[j].x2 - px) * (2000000. - py) * 1. / (1.0 * (a[j].y - py)) + px * 1.0 , a[j].x2 - a[j].x1};
				}
				else{
					b[++cnt] = {(long double)(px - a[j].x1) * (2000000. - a[j].y) * 1. / (1.0 * (py - a[j].y)) + a[j].x1 * 1.0 , (long double)(px - a[j].x2) * (2000000. - a[j].y) * 1. / (1.0 * (py - a[j].y)) + a[j].x2 * 1.0 , a[j].x2 - a[j].x1}; 
				}
			}
		}
		lst = 0;
		for(int i = 1 ; i <= cnt ; i++){
			mp[b[i].l] = 1 , mp[b[i].r] = 1;
			if(b[i].l > b[i].r) swap(b[i].l , b[i].r);
		}
		for(auto i : mp) mp[i.first] = ++lst;
		for(int i = 1 ; i <= cnt ; i++){
			mark[mp[b[i].l]] += b[i].val;
			mark[mp[b[i].r] + 1] -= b[i].val;
		}
		sss = mark[0];
		for(int i = 1 ; i <= lst + 1 ; i++){
			mark[i] += mark[i - 1];
			sss = max(sss , mark[i]);
		}
		ans = max(ans , sum + sss);
		for(int i = 0 ; i <= lst + 1 ; i++) mark[i] = 0;
	}
	cout << ans;
	return 0;
}
```
