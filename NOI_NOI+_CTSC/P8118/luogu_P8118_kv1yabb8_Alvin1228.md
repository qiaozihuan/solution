### 题意

给定一个长度为 $n$ 的递增的序列 $A$，需要构造一个序列 $B$，满足 $\forall i, B_{i - 1} + k \le B_i$。定义两个序列的差异度 $D(A, B, m) = \sum_{i = 1}^{m} |A_i - B_i|$，对于每个 $1 \le m \le n$，求出 $\min D(A, B, m)$。

### 思路

非常厉害的技巧。

首先是一个小技巧，把 $A$ 的每一个元素 $A_i$ 变成 $A_i - ik$，$B$ 同理，这样 $D$ 的值不变，问题就变成把 $A$ 的元素 $+1, -1$，求变成非降序需要的最少次数，即 [P4597](https://www.luogu.com.cn/problem/P4597)。

考虑这个转化后的问题怎么做，先设出朴素的 DP：$F_{i, j}$ 表示第 $i$ 个数变成 $j$ 时前 $i$ 个数的最小代价。转移方程易得：

$$
F_{i, j} = |A_i - j| + \min_{k \le j} F_{i - 1, k}
$$

接下来是 Slope Trick。需要发现对于每一个 $i$，$F_{i, x}$ 是关于 $x$ 的下凸壳（这里的下凸壳即凸函数，斜率 $F_{i, x} - F_{i, x - 1}$ 非降）。用数学归纳法证明。

$i = 1$ 时，$F_{1, x} = |A_1 - x|$，显然是一个下凸壳。

$i \gt 1$ 时，设 $F_{i - 1, x}$ 的前缀 min 为 $G_{i - 1, x}$。显然在 $F_{i - 1, x}$ 的递减部分上 $G_{i - 1, x} = F_{i - 1, x}$，也为下凸壳。在递增部分上，$G_{i - 1, x}$ 保持为最小值不变，斜率为 $0$，故也为下凸壳。于是 $F_{i, x} = |A_i - x| + G_{i - 1, x}$，是两个下凸壳相加，所以也是下凸壳。

观察下凸壳的变化，分成四类讨论：

- 单调降，在 $A_i$ 左侧：$F_{i, j} = F{i - 1, j} + A_i - j$，由于多了一项 $- j$，斜率会减一。

- 单调降，在 $A_i$ 右侧：$F_{i, j} = F{i - 1, j} + j - A_i$，由于多了一项 $+ j$，斜率会加一。

- 单调非降，在 $A_i$ 左侧：找到之前最后一个降线段的末端（即下凸壳的底部）$t$，$F_{i, j} = t + A_i - j$，斜率变为 $-1$。

- 单调非降，在 $A_i$ 右侧：同理找到 $t$，$F_{i, j} = t + j - A_i$，斜率变为 $1$。

可以发现，随着更新的进行线段数量逐渐变多，但规模始终为 $O(n)$，所以直接维护这些线段可以做到 $O(n^2)$。

考虑用数据结构维护这些线段。由于更新只需要用到下凸壳最小值及之前的元素，所以只需维护降的线段。本来表示一个线段应该用 $(x, k)$ 表示线段的右端点和斜率，但是用一个很厉害的方法：去掉第二维，让堆中与 $x$ 相等的最左侧元素到堆顶的距离表示斜率（也可以理解为从左边开始，每碰到一个数斜率就加一，到堆顶的下一个正好变成 $0$）。举个例子：$\{1, 2, 3, 3\}$ 的线段的对应斜率为 $\{(1, -4), (2, -3), (2, -2), (2, -2)\}$。

考虑如何维护。设堆顶为 $t$：

- 若 $A_i \ge top$：此时所有线段都在 $A_i$ 左边，斜率需要减一，把 $A_i$ 加入堆即可，显然不需要更新答案。

- 若 $A_i \lt top$：此时绝对值函数在 $A_i$ 处斜率会变化 $1 - (-1) = 2$，所以要加入两个 $A_i$，表示斜率变化了 $2$。然后弹出堆顶。可以发现，所有小于 $A_i$ 的位置的斜率都减了一，大于 $A_i$ 的位置的斜率都加了一。弹出前更新答案。

终于写完了，有点累。中途问了好几次 AI，感觉比写之前的理解清晰且深刻了许多。

### 代码

先是 P4597 的。

```cpp
#include <iostream>
#include <queue>
using namespace std;
typedef long long ll;

int main() {
	priority_queue<int> Heap;
	int n; ll Ans=0;	cin>>n;
	
	for(int i=1, x;i<=n;i++) {
		cin>>x, Heap.push(x);
		if(x<Heap.top())	Ans+=Heap.top()-x, Heap.pop(), Heap.push(x);
	}
	
	cout<<Ans<<endl;
	return 0;
}
```

再是 P8118 的。

```cpp
#include <iostream>
#include <queue>
using namespace std;
typedef long long ll;
const int N = 1000005;
ll Arr[N];

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	
	int n, k, Tp;	ll Ans=0;	cin>>n>>k;
	for(int i=1;i<=n;i++)	cin>>Arr[i], Arr[i]-=(ll)i*k;
	cin>>Tp;
	
	priority_queue<ll> Heap;
	for(int i=1;i<=n;i++) {
		Heap.push(Arr[i]);
		if(Arr[i]<Heap.top())
			Ans+=Heap.top()-Arr[i], Heap.push(Arr[i]), Heap.pop();
		
		if(Tp==0)	cout<<Ans<<'\n';
	}
	
	if(Tp==1)	cout<<Ans<<'\n';
	return 0;
}
```
