第一眼看到这个题数据范围，发现 $V$ 下界很大，所以考虑到贪心是否正确。

我们设最有性价比的那个物品作为基准，其单位体积是 $m$ 单位价值是 $v$。

那么有一个比较简单的同余最短路的做法，就是对于 $i\in [0,m]$ 每个数，都让他去连 $v_j,j\in [1,n]$ 连向的位置为 $(i + v_j)\bmod m$ 权值是 $c_j$。

但是我们应该怎么确定什么情况才是最优的呢？

假如存在 $(v_1,w_1)$ 和 $(v_2,w_2)$ 在同一个位置，那么哪个更优？首先，最后的答案一定是 $\frac{V - used}{m}\times v + f_{V\bmod m}$ 的，由于 $\frac{V}{m}\times v$ 是定值，所以只需要最大化 $f_{V\mod m} - \frac{used}{m} v$ 的值即可。

换到我们图论中就是求解最长路。具体转移就是当我们新加入物品 $(v_i,c_i)$ 的时候，有 $f_x → f_{(x + v_i) \bmod m} + c_i - \frac{x + v_i}{m} v$ 也就是占用了几倍的 $m$。

然后直接跑 SPFA 可能会被卡，所以我们考虑转圈法解决。

转圈就是，当前物品体积是 $v$ 那么他会产生 $\gcd (v,m)$ 个环，因为最短路/最长路不会经过同一个点两次，如果经过，可以用基准物品去替换，所以没加入一个物品会加入 $\frac{m}{\gcd(v,m)}$ 个环，这里有个小技巧就是遍历两边环可以把环上所有点都更新到，代码部分参考了 [Alex_Wei](https://www.luogu.com.cn/user/123294) 大佬的代码。时间复杂度是 $\mathcal O(nm)$ 的。

代码：
```cpp
#include<iostream>
#include<algorithm>
#include<cmath>
#define int long long
const int N = 1e5 + 5;

int m,w,n,q,v[N],c[N],f[N];
//f[i] 表示 % m 是 i 的最大价值 

int32_t main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	std::cin >> n >> q;
	double ans = 0;
	for(int i = 1;i <= n; ++ i){
		std::cin >> v[i] >> c[i];
		if((double)(c[i] * 1.0 / v[i]) > ans){
			ans = c[i] * 1.0 / v[i];
			m = v[i];w = c[i];
		}	
	}
	for(int i = 1;i < m; ++ i) f[i] = -1e18;
	for(int i = 1;i <= n; ++ i){
		int len = std::__gcd(v[i],m);
		for(int j = 0;j < len; ++ j){
			for(int _ = 0,t = j;_ < 2;_ += t == j){
				int p = (t + v[i] % m),cnt = 0;
				if(p >= m) p %= m,++ cnt;
				f[p] = std::max(f[p],f[t] + c[i] - w * (v[i] / m + cnt));
				t = p;
			}
		}
	}
	for(int i = 1;i <= q; ++ i){
		int V;
		std::cin >> V;
		int p = V % m;
		if(f[p] < -1e17){
			std::cout << "-1\n";
		}else{
			std::cout << f[p] + V / m * w << '\n';
		}
	}
	return 0;
}
```
