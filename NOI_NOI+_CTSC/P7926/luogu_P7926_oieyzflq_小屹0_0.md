设 $f_i$ 表示将前 $i$ 个分好段了的方案数。

$$
f_i = \min\limits_{j \leq i} \{ f_{j - 1} + (pre_i - pre_{j - 1} - L)^2 \}
$$

诶，然后你发现这个玩意要求最小和次小，于是你设 $f_{i, 0 / 1}$ 表示第 $i$ 个的最小答案和次小答案。

然后有转移：

$$
f_{i, 0} = \min\limits_{j \leq i} \{ f_{j - 1, 0} + (pre_i - pre_{j - 1} - L)^2 \} \\
f_{i, 1} = \min \{ \min\limits_{j \leq i} \{ f_{j - 1, 1} + (pre_i - pre_{j - 1} - L)^2 \}, \operatorname{nxt}_{j \leq i} \{ f_{j - 1, 0} + (pre_i - pre_{j - 1} - L)^2 \} \}
$$

~~然后就会有一个人在机房惊呼我去这咋做！？DP 倒闭了怎么办 /jk。~~

第一个式子就是显然的斜率优化，第二个呢？

然后你会发现第二个的第一种也是简单斜率优化。

:::info[如果你想看这个“简单”部分的式子]{open}
由于 $f_{i, 0}$ 的转移和 $f_i{, 1}$ 的第一部分是一样的，只是 $0 \rightarrow 1$ 而已，于是令 $f_i$ 为你要算的。

$$
f_i = \min \{ f_{j - 1} + (pre_i - pre_{j - 1} - L)^2 \}
$$

假设最优转移点在 $j$，那么：

$$
\begin{aligned}
f_i &= f_{j - 1} + (pre_i - pre_{j - 1} - L)^2 \\
    &= f_{j - 1} + pre_i^2 + pre_{j - 1}^2 + L^2 - 2pre_ipre_{j - 1} - 2Lpre_i + 2Lpre_{j - 1} \\
\end{aligned}
$$

移项，得到：

$$
(f_i - pre_i^2 - L^2 + 2Lpre_i) = (f_{j - 1} + pre_{j - 1}^2 + 2Lpre_{j - 1}) - 2pre_ipre_{j - 1}
$$

于是：

$$
\begin{cases}
b = f_i - pre_i^2 - L^2 + 2Lpre_i \\
y = f_{j - 1} + pre_{j - 1}^2 + 2Lpre_{j - 1} \\
k = 2pre_i \\
x = pre_{j - 1}
\end{cases}
$$

$k$ 递增，维护的是下凸壳，最优决策点向右，所以是双端队列。
:::

那第二个的第二种呢？

不难发现，第二大的点不一定就在凸壳上最优决策点的两端。

这里给个图，因为不好理解了。

![](https://cdn.luogu.com.cn/upload/image_hosting/n5pvoupf.png)

如图，黄色的是凸壳（$ABCD$），红色的是凸壳中舍去的点（$KLM$）。直线 $BF$ 是最优，$NL$ 是次优的。

而你发现 $NL$ 其实不是 $B$ 两端的 $A$ 或是 $C$，而是 $f_{i, 0}$ 组成的凸包中被舍弃的点中的最优决策点。

为了方便叙述，我们设 $f_{i, 0}$ 组成的凸包是 $t_1$，而 $f_{i, 1}$ 组成的是 $t_2$，$f_{i, 0}$ 舍弃的组成的是 $t_3$。

那么 $t_1$ 和 $t_2$ 不用多说，$t_3$ 怎么搞。

不难发现 $t_1$ 每次弾栈都需要对 $t_3$ 进行更新。

首先，$t_1$ 的最后一个点的 $x$ 坐标一定比 $t_3$ 的最后一个点的 $x$ 坐标大，否则 $t_3$ 的最后一个点肯定可以加入 $t_1$ 中。

然后，不难发现，$t_1$ 每次会被弹出一个连续后缀，而这个后缀会直接断掉 $t_3$ 的一个后缀。

原因是我们首先会断掉 $t_3$ 中横坐标大于 $t_1$ 中断掉后缀的第一个点的横坐标的所有点，因为 $t_3$ 是 $t_1$ 淘汰掉的，所以显然直接插进去更优。

然后就可以直接用 $t_1$ 中第一个点去淘汰 $t_3$ 中暂未断掉的部分的后缀，然后就直接每个点依次加入并维护凸包即可。

当然这里官解不知道是不是脑抽写了一个 $O(n \log n)$ 的，反正我的是 $O(n)$ 的，完全不需要二分这个点啊。

注意如果这次斜率没有弹出凸包中任何一个点，那么需要拿上次弹出的最后一个点（如果存在）尝试更新次小值。

$O(n)$ 写法就是一大坨，如果想要不那么大就可以去看出题人题解。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
#define int long long
#define pii pair<int, int>
#define pll pair<ll, ll>
#define fi first
#define se second
const int N = 2e5 + 5, M = 1e6 + 5;
const int inf = 1e9, mod = 998244353;
const ll INF = 1e18;

int n, L, a[N], f[N][2], pre[N];

// X1 -> f[i][0]
// X2 -> f[i][1]
// X3 -> f[i][0] pass
deque <int> q1, q2, q3; 
int X1(int i){
	return pre[i - 1];
}
int Y1(int i){
	return f[i - 1][0] + pre[i - 1] * pre[i - 1] + 2 * pre[i - 1] * L;
}
int X2(int i){
	return pre[i - 1];
}
int Y2(int i){
	return f[i - 1][1] + pre[i - 1] * pre[i - 1] + 2 * pre[i - 1] * L;
}
int X3(int i){
	return pre[i - 1];
}
int Y3(int i){
	return f[i - 1][0] + pre[i - 1] * pre[i - 1] + 2 * pre[i - 1] * L;
}
pii slope1(int i, int j){
	return {Y1(i) - Y1(j), X1(i) - X1(j)};
}
pii slope2(int i, int j){
	return {Y2(i) - Y2(j), X2(i) - X2(j)};
}
pii slope3(int i, int j){
	return {Y3(i) - Y3(j), X3(i) - X3(j)};
}
bool cmp(pii a, pii b){
	bool flg = (a.se < 0) ^ (b.se < 0);
	if (flg) return 1.0 * a.fi * b.se > 1.0 * b.fi * a.se;
	return 1.0 * a.fi * b.se < 1.0 * b.fi * a.se;
}

void init(){
}
void solve(){
	cin >> n >> L;
	for (int i = 1; i <= n; i ++ ) cin >> a[i], pre[i] = pre[i - 1] + a[i];
	for (int i = 0; i <= n; i ++ ) f[i][0] = f[i][1] = INF;
	f[0][0] = 0;

    int lsta = -1, lstb = -1;
	for (int i = 1; i <= n; i ++ ){
		vector <int> v;
		while (q1.size() >= 2 && !cmp(slope1(q1[q1.size() - 2], q1[q1.size() - 1]), slope1(q1[q1.size() - 1], i))) v.push_back(q1[q1.size() - 1]), q1.pop_back();
		q1.push_back(i);
		while (q2.size() >= 2 && !cmp(slope2(q2[q2.size() - 2], q2[q2.size() - 1]), slope2(q2[q2.size() - 1], i))) q2.pop_back();
		q2.push_back(i);
		if (v.size()){
			while (q3.size() && X3(q3[q3.size() - 1]) >= X3(v[v.size() - 1])) q3.pop_back();
			while (q3.size() >= 2 && !cmp(slope3(q3[q3.size() - 2], q3[q3.size() - 1]), slope3(q3[q3.size() - 1], v[v.size() - 1]))) q3.pop_back();
			while (v.size()) q3.push_back(v[v.size() - 1]), v.pop_back();
		}
		
		if (i == 1){
			f[i][0] = (a[i] - L) * (a[i] - L);
			f[i][1] = INF;
		}
		else{
			int k = 2 * pre[i], j = 0;

            if (q1.size() < 2 || cmp({k, 1}, slope1(q1[0], q1[1]))){
                if (lsta != -1){
                    j = lsta;
                    f[i][1] = min(f[i][1], f[j - 1][0] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
                }
            }
			while (q1.size() >= 2 && !cmp({k, 1}, slope1(q1[0], q1[1]))){
				j = q1[0], lsta = j;
//				cout << i << ",1 from " << j << ",0 q1\n";
				f[i][1] = min(f[i][1], f[j - 1][0] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
				q1.pop_front();
			}
			if (q1.size()){
				j = q1[0];
//				cout << i << ",0 from " << j << ",0 q1\n";
				f[i][0] = min(f[i][0], f[j - 1][0] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
			}
			if (q1.size() > 1){
				j = q1[1], lstb = j;
//				cout << i << ",1 from " << j << ",0 q1\n";
				f[i][1] = min(f[i][1], f[j - 1][0] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
			}
            else{
                if (lstb != -1){
                    j = lstb;
    				f[i][1] = min(f[i][1], f[j - 1][0] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
                }
            }
            
			while (q2.size() >= 2 && !cmp({k, 1}, slope2(q2[0], q2[1]))) q2.pop_front();
			if (q2.size()){
				j = q2[0];
//				cout << i << ",1 from " << j << ",1 q2\n";
				f[i][1] = min(f[i][1], f[j - 1][1] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
			}
			
			while (q3.size() >= 2 && !cmp({k, 1}, slope3(q3[0], q3[1]))) q3.pop_front();
			if (q3.size()){
				j = q3[0];
//				cout << i << ",1 from " << j << ",0 q3\n";
				f[i][1] = min(f[i][1], f[j - 1][0] + (pre[i] - pre[j - 1] - L) * (pre[i] - pre[j - 1] - L));
			}
		} 
	}
	
	cout << f[1][0] << "\n";
	for (int i = 2; i <= n; i ++ ) cout << f[i][0] << " " << f[i][1] << "\n";
}

signed main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while (T -- ) init(), solve();
}
```
:::

## 后记

本篇题解复制粘贴自本人创作的文章[斜率优化学习笔记](https://www.luogu.com.cn/article/710inl1i)。
