这里介绍 $O(n^3)$ 的解法，并引出 $O(n^2\log n)$ 的解法，最后提出 $O(n^2)$ 的可能。

---

考虑建立“子集”与“正方形”的双射，即把一个“子集”归结到一个最简的“正方形”。

我们发现，如果尽量把正方形缩小，一定有一个方向（水平或竖直）会出现两个奶牛在边界上的情况。另一方向可以“滑动”。

![](https://cdn.luogu.com.cn/upload/image_hosting/6saoefwa.webp)

不妨把**最右边（$x$ 正方向）或最上面（$y$ 正方向）的**正方形设为最简的正方形，我们要对这种正方形计数。

---

量化条件，对正方形分类讨论一下是否为最简：

- 四条边上都有点的显然满足。
- 三条边或两条边上有点，选出一组**两条边都有的对边点**（选不出则不满足），尝试向上或向右滑动，若不行则满足。
- 一条或零条边上有点则不满足。

值域 $V=10^9$ 过大，无法枚举正方形，考虑确定每种情况的关键点（四条边都有归于情况 $1$）：
![](https://cdn.luogu.com.cn/upload/image_hosting/50enaxmj.webp)

很好的是，每种情况都有 $3$ 个关键点，所有考虑 $O(n^3)$ 枚举，对每一种情况判定是否能构成。判断一行或一列的数在哪，可以用哈希表实现。（这里面有巨量细节！所有我给出一份代码）

:::success[代码（已确认 AC）]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=207;
int n,m,x[N],y[N],ans;
unordered_map<int,int> mpx,mpy;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>x[i]>>y[i],mpx[x[i]]=y[i],mpy[y[i]]=x[i];
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			for(int k=1;k<=n;k++){
				if(x[i]<=x[j]&&y[i]>=y[j]&&y[k]>=y[j]&&x[k]>=x[i]){
					if(x[k]>=x[j]&&x[k]-x[i]>=max(y[i],y[k])-y[j]) ans++;
					else if(y[k]>=y[i]&&y[k]-y[j]>=max(x[k],x[j])-x[i]){
						int d=x[i]+y[k]-y[j];
						if(!mpx.count(d)||mpx[d]<y[j]||mpx[d]>y[k]) ans++;
					}
				}
				if(x[i]<x[j]&&abs(y[i]-y[j])<x[j]-x[i]&&y[k]>max(y[i],y[j])&&
				x[k]>x[i]&&x[k]<x[j]){
					int d=y[k]-1-(x[j]-x[i]);
					if(d>=y[i]||d>=y[j]) "NO";
					else if(!mpy.count(d)||mpy[d]<x[i]||mpy[d]>x[j]) ans++;
				}
				if(y[i]<y[j]&&y[j]-y[i]>abs(x[j]-x[i])&&x[k]>max(x[i],x[j])&&
				y[k]>y[i]&&y[k]<y[j]){
					int d=x[k]-1-(y[j]-y[i]);
					if(d>=x[i]||d>=x[j]) "NO";
					else if(!mpx.count(d)||mpx[d]>y[j]||mpx[d]<y[i]) ans++;
				}
			}
		}
	}
	cout<<ans+1;
	return 0;
}
```
:::

---

这个还有很大的优化空间，尝试能不能枚举两个点，统计第三点的数量。

对于 $1$、$2$ 两种情况，都将是这样的状物：
![](https://cdn.luogu.com.cn/upload/image_hosting/mj9u6i6x.webp)

这是一个经典的**斜坐标系区间二维数点问题**，经过一个坐标变换后就是纯二维数点了。

唯一的问题，就是 $4$ 个点在边上的情况会被算两次，考虑减掉一次：怎么算 $4$ 个点的答案？

![](https://cdn.luogu.com.cn/upload/image_hosting/jt1phdir.webp)

（斜线只有 $O(n^2)$ 条，而不是 $V$ 条。）

$3,4$ 两种情况是差不多的。由于 $4$ 是 $3$ 的转置，所以这里只考虑 $3$。

![](https://cdn.luogu.com.cn/upload/image_hosting/7ng71qhy.webp)

问题就这样解决了，因为巨量的边界情况和代码实现，本人实在没有精力给出代码，~~或许哪天可以拿 AI 跑一下~~。

时间复杂度 $O(n^2\log n)$，瓶颈在二维数点。斜线上的点对是能实现依次加入而不排序的，只要一开始把所有点先排序然后依次枚举点对就行。

而只有 $n$ 个点，二维数点只有 $O(n^2)$ 种答案，瓶颈在一个询问在离散化序中的二分上，看起来很脆弱？能否再优化至 $O(n^2)$？
