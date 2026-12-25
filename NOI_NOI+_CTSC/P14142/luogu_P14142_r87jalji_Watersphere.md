## Solution

[Part1 Solution](https://www.luogu.com.cn/article/g2230k93)

在 Part1 Solution 中的观察与转化这里不再赘述。

下面用迫击炮的四个参数构成的四元组 $(xl,yl,xr,yr)$ 来表示一个迫击炮。

多余的迫击炮可以设置为 $(1,1,1,1)$ 或 $(N,N,N,N)$，根据题意没有任何影响。

### Subtask 1

发现有 $K=N^2$，那么这里有两种构造方案，第一种是构造 $(1,1,N,N)$，第二种是 $(1,x,N,x)$ 或 $(x,1,x,N)$，$1 \le x \le N$，证明显然。

### Subtask 2-6

上面的两种方案面积一个为 $N^2$ 一个为 $N$，但是他们的贡献却是一样的！这引发我们的思考，在不考虑其它矩形的影响下，单独一个矩形的贡献随着它的形状是怎么改变的。

设 $n=xr-xl+1,m=yr-yl+1$，不妨让 $n \ge m$。

在 Part1 我们知道，对于这个单独的矩形，要让它变得无法通过，就要用尽可能少的斜线覆盖所有通过它的路径，每条斜线的代价为矩形面积，就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/oo4egc32.png)

稍微观察加计算，一个矩形的总代价就是 $\lceil \frac{n}{m} \rceil \times nm=O(n^2)$！

这个结论说明，单独矩形的总代价和短边 $m$ 的长度几乎无关！

考虑到如果有多个矩形重叠，他们的代价将变得难以判断，于是考虑没有矩形重叠的情况。

此时我们想让尽可能多的 $n=O(N),m=1$ 发挥用处，因为他占地少，代价不变。

稍微手玩一下就能获得一些得分不错的构造，下面直接展示 std 的构造：

![](https://cdn.luogu.com.cn/upload/image_hosting/h4pne22c.png)

在图里，每隔 $2$ 个单位距离就有一个 $(2,x,N-1,x)$，这个矩形长为 $N-2$，宽为 $1$，于是每一个代价为 $O(N^2)$。它们之间的一上一下的两个小正方形起到将最短路径从上方拉到下方（感性理解一下）的作用，于是每个矩形都能几乎跑满，忽略小正方形的贡献，总的贡献为 $O(N^2 \cdot \frac{N}{3})=O(\frac{N^3}{3})$，在 $N=1000$ 时 $T$ 约为 $3.31 \times 10^8$，可以通过。

### 代码
```
#include<bits/stdc++.h>
using namespace std;
int n,K;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>K;
	for(int i=1;i<=n;i++){
		if(i%3==1) cout<<n-1<<" "<<i<<" "<<n-1<<" "<<i<<"\n";
		else if(i%3==2) cout<<2<<" "<<i<<" "<<n-1<<" "<<i<<"\n";
		else cout<<2<<" "<<i<<" "<<2<<" "<<i<<"\n";
	}
	return 0;
}
```
