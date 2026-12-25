# P10812 【MX-S2-T3】跳 题解

自我感觉本场比赛 T3 难度小于 T2。

这是一道好玩的 dp 题。

## 思路

我刚开始时的思路是这样的，设状态 $f(i)$ 表示从 $i$ 号点开始往 $1$ 跳的方案个数，然后发现一维的状态难以转移，再结合数据范围 $n\le5000$，猜测是二维状态，开始寻找关系。

我们重新审视一遍这几种转移方式：

- $x \rightarrow x-1$：这其实是最好分析的转移，因为到达 $x-1$ 号点后无法到达任何大于 $x-1$ 号点的位置了，并且如果我们通过该操作到达了 $j$ 号点，**所有小于 $j$ 的点我们一定都没有去过**。

-  $x \rightarrow x+1$：这一步其实很关键，我们设我们**本来在位置 $j$，通过数次该操作到达 $i$ 号点，可以知道的是所有小于 $j$ 的点我们一定都没有去过**。

- $x\rightarrow d,d \mid x$：与上述两种操作一样，如果我们通过该操作到达 $j$ 号点，**所有小于 $j$ 的点我们一定都没有去过**。

不难发现这三者都满足**所有小于某个点的点一定都没有去过**这一条件，所以我们可以根据这个来进行转移。

我们设状态 $f(i,j)$ 表示**在一个范围是 $1\sim j$ 的坐标轴上，从位置 $i$ 通过数次 $x\rightarrow x+1$ 操作到达 $j$ 号点后，再从 $j$ 号点到达 $1$ 号点的方案数**。根据定义，我们有 $f(n,n)$ 为最终的答案。这样设计状态有一个好处，那就是**所有小于 $i$ 的点我们一定都没有去过**。考虑如何对 $f(i,j)$ 进行计算。

当 $i\not=j$ 时，我们只能进行操作 $x\rightarrow d,d \mid x$，对于一个 $d$ 来说，它能够被走到当且仅当 $d\mid j$ 且 $d<i$，于是我们考虑枚举所有满足条件的 $d$。我们到达 $d$ 号点之后两种选择：要么向更小的点移动，要么向 $d+1$ 号点移动。我们可能经过多次向上移动后才会向下移动，不妨再枚举一个 $t$，表示经过了多少次向上移动后才向更小的点走，我们有 $t\geq0$ 且 $d+t<i$，对于每个 $t$ 都有 $f(d,d+t)$ 种走法，于是我们便得到了状态转移方程：

$$f(i,j)=\sum_{d\mid j,d<i}\sum_{t=0}^{i-d-1}f(d,d+t)$$

特别的，当 $i=j$ 时还可以额外进行 $x\rightarrow x-1$ 这一操作，方案数为 $f(i-1,j-1)$。综上，我们便得到了完整的状态转移方程：

$$
f(i,j)=
\begin{cases}
\sum_{d\mid j,d<i}\sum_{t=0}^{i-d-1}f(d,d+t) & i\not=j,\\
f(i-1,j-1)+\sum_{d\mid j,d<i}\sum_{t=0}^{i-d-1}f(d,d+t) & i=j.
\end{cases}
$$

这样暴力进行转移的时间复杂度约为 $O(n^4)$，但实际运行时会比理论复杂度小很多，足够通过前 3 个 subtask。

现在我们考虑优化，采用两个优化方式即可：

- 预处理出每个数的约数集合，每次使用约数时直接从对应集合中枚举即可，时间复杂度 $O(n^4)\rightarrow O(n\ln n+n^3\cdot d(n))$。

- 注意到枚举 $t$ 的实质是对 $f$ 的第二维进行区间求和，我们不妨采用前缀和优化，时间复杂度 $O(n\ln n+n^3\cdot d(n))\rightarrow O(n\ln n+n^2\cdot d(n))$。

优化后我们便能够通过第 4 个 subtask，要想通过第 5 个 subtask 要稍微卡下常。众所周知对一个变量进行取模运算是特别慢的，所以我们只需要把取模运算变成减法就能过了（详细的说就是当当前变量大于模数的时候，减去一个模数即可）。

## 代码

其实码量也不是很大。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#define ll int
using namespace std;
const ll N=5e3+10;
ll n,p;
ll f[N][N],sum[N][N];
vector<ll> D[N];
void init(){
	for(ll i=1;i<=n;i++){
		for(ll j=1;j*i<=n;j++) D[i*j].push_back(i);
	}
} 
int main(){
	cin>>n>>p;
	init();
	for(register ll i=1;i<=n;i++){
		for(register ll j=i;j<=n;j++){
			if(i==1&&j==1) f[i][j]=1;
			else{
				if(i==1) f[i][j]=0;
				else{
					f[i][j]=0;
					if(i==j) f[i][j]=(f[i][j]+f[i-1][j-1]<p)?(f[i][j]+f[i-1][j-1]):(f[i][j]+f[i-1][j-1])-p;
					ll gt=D[j].size();
					for(ll d=0;D[j][d]<i&&d<gt;d++){
						if(D[j][d]==1) f[i][j]+=1;
						else{
							f[i][j]=f[i][j]+sum[D[j][d]][i-1]-sum[D[j][d]][D[j][d]-1];
							f[i][j]=(f[i][j]<0)?f[i][j]+p:(f[i][j]<p?f[i][j]:f[i][j]-p);
						}
					}
				}
			}
			sum[i][j]=sum[i][j-1]+f[i][j];
			sum[i][j]=sum[i][j]<p?sum[i][j]:sum[i][j]-p;
		}
	}
	cout<<f[n][n]%p; 
	return 0;
} 
```
