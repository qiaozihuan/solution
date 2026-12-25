## 思路

考虑一般 dp，设 $f_{i,j}$ 表示考虑到 $a_i$，且 $a_i=j$ 时满足条件的最小操作次数，显然有：

$$
f_{i,j}=\min_{j-h\le k\le j+h} f_{i-1,k}+|a_i-j|
$$

我们来考虑 $f_i\to f_{i+1}$ 时的转移特征。

首先显然有 $f_{1,j}=|a_1-j|$，是下凸函数。

对于 $f_2$，由于 $f_1$ 是一个下凸函数，所以显然有 $k$ 离 $f_1$ 取 $\min$ 的区间最近时取 $\min$。

设 $f_1$ 在 $[L,R]$ 取 $\min$，则 $\min_{j-h\le k\le j+h} f_{i-1,k}+|a_i-j|$ 可以看成原函数在 $L$ 左边的部分向左平移 $H$ 格，$R$ 右边的部分向右平移 $H$ 格，并且此时在 $[L-H,R+H]$ 取 $\min$，然后加上一个绝对值函数。

由于平移后的函数与绝对值函数均为下凸函数，所以 $f_2$ 仍为下凸函数。以此类推，可以证明 $f_i$ 一定是下凸函数，可以使用 Slope Trick 优化。

具体的，我们维护 $L,R$ 两个集合，表示斜率 $\le 0$ 和 $>0$ 的拐点集合。每次转移时，将 $L$ 中的数整体减去 $H$，$R$ 中的数整体加上 $H$，然后插入绝对值函数的拐点，再对 $L,R$ 集合进行调整。

维护集合可以使用两个堆，但是对集合中的数整体暴力加减显然不能接受，此时我们可以维护一个全局变化量，每次加减时对全局变化量操作。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,tot,a[200005];
priority_queue<int> L;
priority_queue<int,vector<int>,greater<int>> R;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(),cout.tie();
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int x,i=1;i<=n;i++){
		x=(i-1)*m,tot+=a[i]-x;
		L.push(a[i]+x),L.push(a[i]+x);
		while(L.size()<i)
			L.push(R.top()+2*x),R.pop();
		while(L.size()>i)
			R.push(L.top()-2*x),L.pop();
		while(L.size()&&R.size()&&L.top()-x>R.top()+x)
			L.push(R.top()+2*x),R.push(L.top()-2*x),L.pop(),R.pop();
	}
	while(!L.empty())
		tot-=L.top()-(n-1)*m,L.pop();
	cout<<tot;
	return 0;
}
```
