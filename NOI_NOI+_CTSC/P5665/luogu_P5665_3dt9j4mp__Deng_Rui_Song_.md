# preface
毒瘤题，输入卡常都毒瘤
# problem
[传送门](/problem/P5665)
# solution
## 12pts
很简单，对于每个空位，枚举它是否划分，最后验证是否满足条件，用 dfs 实现即可。

时间复杂度 $\mathcal{O}(n!\cdot n)$。
## 24pts
此时 $n\le50$，暴力过不了，需要优化。

根据**完全平方公式**，可得 $(a+b)^2>a^2+b^2(a,b>0)$，所以划分的段数越多越好，所以 dfs 时优先搜索段数多的即可。
## 36pts
此时 $n\le400$，dfs 直接寄掉，考虑 dp。

我们设 $dp_{i,j}$ 表示划分到 $j$ 且最后一段为 $[i,j]$ 的答案，所以我们枚举**倒数第二段的左端点** $k$，则转移公式为：
$$dp_{i,j}=\min\{dp_{k,j-1}+(\sum_{x=j}^ia_x)^2\}$$

其中 $\sum_{x=j}^ia_x$ 用前缀和优化，时间复杂度 $\mathcal{O}(n^3)$。
## 64pts
此时 $n\le5000$，考虑优化。

回顾 24pts 的部分，段的数量越多越好，所以转移的 $k$ 也尽量靠后，那么我们**重新设** $dp_i$ 表示划分到 $i$ 的答案，枚举**最后一段的左端点** $j$，刚才说了，转移越靠后越好，所以我们设 $lst_i$ 为划分到 $i$ 的最优方案的**最后一段的总和**。

怎么转移呢？**从大到小**枚举 $j$，若当前的 $j$ 满足 $\sum_{k=j+1}^ia_k\ge lst_j$，那么不用想，直接 $dp_i=dp_j+(\sum_{k=j+1}^ia_k)^2$，同时 $lst_i=(\sum_{k=j+1}^ia_k)^2$。

时间复杂度 $\mathcal{O}(n^2)$。

~~插个题外话，我们教练赛时打 64pts 结果全机房都拿到了 64pts 就他一个人挂了 20pts（逃~~
## 88pts
此时 $n\le5\times10^5$，接着优化。

从 64pts 部分，我们得到了满足

$$\sum_{k=j+1}^ia_k\ge lst_j$$

时，才可以转移，现在主要是怎么 $\mathcal{O}(1)$ 求出这个 $j$，我们把上面的式子拆分一下：

$$pre_i-pre_j\ge lst_j$$

注：这里 pre 指前缀和数组。

$$pre_i\ge lst_j+pre_j$$

发现了吗？$pre_i$ 和 $lst_j+pre_j$ 都是单调递增的，所以考虑单调队列，还是那句话，段越多越好，队列里的下标也是单调递增的，所以每次转移时从队头开始找到最后满足上述条件的 $j$，其它的直接踢，转移完后从队尾开始，如果队尾的 $lst_{back}+pre_{back}\ge lst_i+pre_i$，那么 $back$ 就不需要了，直接踢，直到不能踢为止，把 $i$ 放入队列。

单调队列可以用双端队列或者优先队列，由于每个状态只会进去一次出去一次，所以双端队列时间复杂度为 $\mathcal{O}(n)$，优先队列时间复杂度为 $\mathcal{O}(n\log n)$

## 100pts
此时 $n\le4\times10^7$，只能用双端队列实现，然后写一下~~毒瘤~~输入，卡一下常，最后 dp 改成 int128 即可。

### 关于卡常
- $lst$ 数组直接不要，~~pair 是个好东西~~。
- 快读快写加上。
- mod 慢死了，建议用减号。
- 边输入边算前缀和。
### 关于输入
~~服了，毒瘤输入调死我了~~

你就按题目做就行，建议用三个变量维护 $b$ 数组，就这么简（kun）单（nan）。
# code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 1 << 30;
int n,type,pre[40000005];
signed b[40000005];
__int128 dp[40000005];
deque<pair<int,int> > dq;
int read(){
	int val = 0;
	char c = getchar();
	while (!isdigit(c)) c = getchar();
	while (isdigit(c)){
		val = val * 10 + c - '0';
		c = getchar();
	}
	return val;
}
void write(__int128 x) {
	if (x > 9) write(x / 10);
	putchar(x % 10 + '0');
}
signed main(){
	n = read();
	type = read();
	if (type == 1){
		int x = read(),y = read(),z = read(),p1 = read(),p2 = read(),m = read(),p3,cur = 1;
		for(int i = 1; i <= m; i++){
			int p = read(),l = read(),r = read();
			while (cur <= p){
				if (cur == 1) p3 = p1;
				else if (cur == 2) p3 = p2;
				else{
					p3 = ((x * p2 % mod + y * p1 % mod) % mod + z) % mod;
					p1 = p2;
                    p2 = p3;
				}
				pre[cur] = pre[cur - 1] + p3 % (r - l + 1) + l;
                cur++;
			}
		}
	}// 毒瘤输入要仔细看
	else for (int i = 1,x; i <= n; pre[i] = pre[i - 1] + x,i++) x = read();
    dq.push_back({0,0});// 注意！一开始一定要先放一个 0
	for (int i = 1; i <= n; i++){
		int x,y;
		while (!dq.empty() && pre[i] >= dq.front().second){
			x = dq.front().first;
			y = dq.front().second;
			dq.pop_front();
		}// 找到 j
        __int128 num = pre[i] - pre[x];// 注意和的平方会炸 long long，我在这里卡了半天
		dp[i] = dp[x] + num * num;
		while (!dq.empty() && dq.back().second >= pre[i] + pre[i] - pre[x]) dq.pop_back();
		dq.push_back({i,pre[i] + pre[i] - pre[x]});// 入队
	}
	write(dp[n]);
	return 0;
}
```
