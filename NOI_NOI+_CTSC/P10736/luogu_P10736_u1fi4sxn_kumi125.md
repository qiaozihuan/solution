第一道紫题解。

# [Archeologists](https://www.luogu.com.cn/problem/P10736)
我们假设 $i$ 号格子上挖的深度为 $p_i$，则答案为：

$$\displaystyle \sum_{i=1}^n p_i \times a_i$$

然后我们发现题目中有一句话，"每个格子相邻的两个格子都与其下挖的深度的差值不超过 $1$"，所以这句话可以转换为相邻深度的差值为 $-1,0,1$，令 $diff_i$ 表示 $p_i - p_{i-1}\;(p_0 = 0)$，则原来的 $p_i$ 可以表示为：

$$p_i = (p_i - p_{i-1}) + (p_{i-1} - p_{i-2}) + \cdots + (p_2 - p_1) + (p_1 - p_0) = \displaystyle \sum_{j=1}^i diff_j$$

则将这个式子代入答案：

$$\displaystyle \sum_{i=1}^n \Big(a_i \times \sum_{j=1}^i diff_j\Big)$$

展开化简得：

$$\displaystyle \sum_{i=1}^n \Big( diff_i \times \sum_{j=i}^n a_j\Big)$$
然后我们记 $suf_i =\sum_{j=1}^i a_j$，则原式为：

$$\displaystyle \sum_{i=1}^n diff_i \times suf_i$$

然后我们根据 $p_i = \displaystyle \sum_{j=1}^i diff_j$，得知 $\displaystyle \sum_{i=1}^{n+1} diff_i = 0$，又根据 $diff_i \in [-1,1]$ 知道 $diff_i \;(i \le n + 1)$ 是成对出现的，有 $1$ 必有 $-1$，把 $1$ 当做卖出，$-1$ 当做买入，$suf_i$ 为权值，就可以转换为[股票购买](https://www.luogu.com.cn/problem/CF865D)问题。

所以问题转换为给你 $n + 1$ 天股票的价格 $a_i$，每天你可以卖出 $a_i$，或者买入 $a_i$，如果你没钱或者没有买入时，不能卖出。

实现就是先对数字做一次后缀和，接着对 $n + 1$ 天跑模版。

然后就过了一道紫了。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
const ll N = 3e5 + 5;
const ll M = 1e5 + 5;
const ll INF = 1e18;
const ll MOD = 1e9 + 7;
ll n,p[N],ans;
priority_queue<ll,vector<ll>,greater<ll>> q;
void work(){
	cin >> n;
	for(int i = 1;i <= n;i++){
		cin >> p[i];
	}
	for(int i = n;i >= 1;i--){
		p[i] += p[i + 1];
	}
	for(int i = n + 1;i >= 1;i--){
		q.push(p[i]);
		if(p[i] > q.top()){
			ans += (p[i] - q.top());
			q.pop(),q.push(p[i]);
		}
	}
	cout << ans << "\n";
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	int oT_To = 1;
	//cin >> oT_To;
	while(oT_To--){ work();}
	return 0;
}
```
