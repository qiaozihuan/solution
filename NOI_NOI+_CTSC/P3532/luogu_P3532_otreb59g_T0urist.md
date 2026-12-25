#### 写在前面

看不懂其他题解和代码请看这。

感谢 [傅思维 666](https://www.luogu.com.cn/user/175131) 大佬的思路。

#### 暴力

根据题意在模拟一下能够很轻松地得出一个式子：

$$
d_{x, y} = cnt_{\frac{x}{\gcd(x, y)}} + cnt_{\frac{y}{\gcd(x, y)}}
$$

其中 $cnt_x$ 数组为 $x$ 的质因数个数，注意**不是不同**的质因数，相同的多个质因数也要算，也就是那个质因数指数和。

为什么呢？

因为相同的质因数部分我们不需要动，只需要在不同的质因数部分改动，这就是取最大公约数的原因。

质因数个数在线性筛的时候就可以预处理了。

然后能写出 40 pts 的 $O(n^2)$ 暴力。

#### 优化

我们在细看一下上面的式子，发现它可以写成这个：

$$
d_{x, y} = cnt_x + cnt_y - 2 \times cnt_{\gcd(x, y)}
$$

因为原式减少了 $2$ 个 $cnt_{\gcd(x, y)}$，所以可以这样写。

这里我莫名想到了三维偏序的 CDQ 分治做法，回想一下，不就是把一维排序掉，剩下的再用树状数组拍掉一维，最后统计吗？三元问题一般就是这样，枚举一个不行，就尝试优化或者变枚举的东西。那对于每一个 $x$，我们尝试枚举 $\gcd(x, y)$。

对于序列 $a$，枚举每个 $a_i$ 的因数，尝试将其作为 $\gcd$，此时两个数都已确定，那找一个 $\gcd \mid a_j$，并且 $cnt_{a_j}$ 最小。另外要求 $i \not = j$，所以还需要次小值。

对于每个 $a_i$ 我们枚举因数，把上述式子的值计算出来即可。

#### Code

```c++
# include <bits/stdc++.h>
# define eb emplace_back
# define rep(i, a, b) for(int i = (a); i <= (b); ++ i)
using namespace std;

using LL = long long;

const int N = 1e5 + 10, P = 8e4 + 10, AI = 1e6 + 10, INF = 0x3f3f3f3f;

int n, ans, tot, minn, maxx;
int a[N], cnt[AI], min1[AI], min2[AI], prime[P];//min1 最小值的下标，min2 次小值的下标 

vector<int> fct[N];//储存因数，就不用再次 sqrt(n) 枚举了 

void get_prime(int n){//线性筛 
	rep(i, 2, n){
		if(!cnt[i]) cnt[i] = 1, prime[++ tot] = i;
		for(int j = 1; prime[j] * i <= n; j ++){
			cnt[i * prime[j]] = cnt[i] + 1;//多了 prime[j] 这个质数 
			if(i % prime[j] == 0) break;
		}
	}
}

void update(int i, int gcd){//更新 
	if(cnt[a[i]] < cnt[a[min1[gcd]]]) min2[gcd] = min1[gcd], min1[gcd] = i;//记得更新 min2 
	else if(cnt[a[i]] < cnt[a[min2[gcd]]]) min2[gcd] = i;
}

void query(int i, int gcd){//查询 
	int j = min1[gcd] == i ? min2[gcd] : min1[gcd];
	int val = cnt[a[i]] + cnt[a[j]] - 2 * cnt[gcd];
	if(val < minn || (val == minn && j < ans)) minn = val, ans = j;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cnt[0] = INF;
	
	cin >> n;
	rep(i, 1, n){
		cin >> a[i];
		maxx = max(maxx, a[i]);
	}
	
	get_prime(maxx);
	
	rep(i, 1, n){
		for(int j = 1; j * j <= a[i]; j ++){
			if(a[i] % j) continue;
			fct[i].eb(j);
			update(i, j);
			if(j * j == a[i]) continue;//刚好相等可能会把次小值也变成最小值 
			update(i, a[i] / j);
		}
	}
	
	rep(i, 1, n){
		minn = INF;
		
		for(int x : fct[i]){
			query(i, x);
			if(x * x == a[i]) continue;
			query(i, a[i] / x);
		}
		
		cout << ans << "\n";
	}
	
	return 0;
}
```

如有错误欢迎指出。

**感谢观看！！！**
