这种构造题还是多看看部分分比较好做。
1. 考虑 $\forall i\in [1,n],a_i > 0$ 怎么做？

这个应该是普及组难度的构造题，可以直接构造单调递减的排列，这样每个位置的数会被算最多次，所以答案就是：
$$\sum_{i = 1} ^ n a_i (i - 1)$$
2. 考虑 $\forall i\in [1,n],a_i < 0$ 怎么做？

不妨猜测最后答案是个生成树最优，即只有 $n - 1$ 条边顶到上界。

此时我们尽可能让每个位置的数被选的次数都要少，事实上，最优策略是对每个位置自己来说（别的点连向它的不算），只往前或者往后连一条边，否则如果 $p_i > p_j > p_k,i < j < k$，那么会形成三元环，调整可得是不优的。

具体的，我们设一个位置 $i$ 的 $suf_i$ 表示后缀 $i$ 的最大值，即：
$$suf_i = \max_{j = i} ^ n a_j$$
即，如果 $suf_i = a_i$，就让 $i$ 向前连边，否则连后面最大权值的位置，此时贡献是后面的那个点。

那么答案的上界应该为：
$$\sum_{i = 2} ^ n suf_i$$
下面考虑如何构造一组解得到答案的上界。
![](https://cdn.luogu.com.cn/upload/image_hosting/9uzr1sax.png)
假设这些红点就是后缀最大值的位置，根据上式，可知我们要让两个红点之间之间的黑点都算后面那个红点的贡献，因为这些黑点后面最近的红点就是后缀最大值。

比如我们把上面的图从左到右标号为 1 到 10，那么我们要求 $p_8 > p_{10},p_9 > p_{10}$，还需要不能让任意黑点直接互相有贡献，比如 $p_8 < p_9$，那么如果我们把其中一个后缀看成一个子问题的话，比如 8 到 10 这段区间，我们就要求 $p_{10} < p_8 < p_9$，归纳一下可以发现，如果我们想让一段区间 $[l,r]$ 满足条件，如果把他们从 1 到 $r - l + 1$ 编号，那么一定是这样的：
$$2,3,\cdots ,r - l + 1,1$$
那么对于更一般的情况，也就是有多个区间，由于我们也不能让前面区间中的点对后面区间的黑点作出贡献，不然显然答案会大于上式，我们可以倒着从大到小编号，这样每个区间形成了单独的联通块，且都是一个生成树。

但是题目要求图联通，所以我们要将联通块合并，显然一个联通块和下一个联通块的最大值合并是最优的，因为此时就是后缀最大值，其实这条边就是下一个联通块最大值位置向前连的边，此时如果这个联通块大小为 1，那么直接交换这两个联通块最大值的编号即可，否则就把这个联通块最大编号的位置和下一个联通块最大值位置交换编号，画出图来容易证明这样是合法的。

对于上面那个图，连边方式是这样的：
![](https://cdn.luogu.com.cn/upload/image_hosting/xohb9yby.png)

浅绿色的是联通块内部连边，深绿色是两两相邻联通块合并的那条边。

考场上想到这就不会了，其实正解已经很近了。

3. 考虑正解怎么做？

:::success[Hint]
如果原序列以非负数结尾改怎么做？
:::
先考虑如果原序列以非负数结尾怎么做？

可以先思考一下答案的上界是什么？

显然是：
$$\sum_{i = 1} ^ n ((i - 1) \times a_i )[a_i\ge 0]$$
一个比较简单的构造是可以把非负数拿出来，设有 $m$ 个，我们把他们从原序列位置的前到后依次标号为 $m$ 到 1，这样后面的非负数可以贡献前面的所有非负数，然后对于负数，我们从前往后依次标号为 $m + 1$ 到 $n$，这样任意两个负数之间不会有边，且每个非负数都可以连向他前面的所有点，此时顶到上界，且显然此时图是联通的。

那么对于更一般的情况，可以找到原序列的一段后缀全是负数，设这个后缀是 $[p + 1,n]$，那么对于前缀 $[1,p]$ 我们使用上述方式让这个前缀顶到上界，对于这个后缀，我们使用全是负数的方式顶到上界，并且，前缀不能向后缀连边，所以应该先给前缀标号再给后缀标号，即保证任意前缀的一个位置的编号小于任意后缀的一个位置的编号。

但是这样完了吗？

我们发现这样图是一定不联通的，所以我们可以把后缀编号的最小值的位置和后缀最大值的位置交换一下编号，这样只会添加一条边就能把两个联通块连起来了，且边权最小，同样画个图会发现并不会产生新的边，符合条件。

代码：
```cpp
#include <iostream>
#include <cstdio>
#include <cmath>
#include <algorithm>
#include <ctime>
#include <utility>
#include <queue>
#include <vector>
#include <stack>
#include <climits>
#include <list>

#define int long long
constexpr int N = 2e5 + 5;

int n,a[N],P[N],T;
bool vs[N];
signed main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	std::cin >> T;
	while(T -- ){
		std::cin >> n;
		
		for(int i = 1; i <= n; ++ i){
			std::cin >> a[i];
			vs[i] = false;
		}
		if(n == 1){
			std::cout << 0 << '\n' << 1 << '\n';
			continue;
		}
		if(n == 2){
			std::cout << a[2] << '\n' << "2 1\n";
			continue;
		}
		int ans = 0,p = n,ma = -2e9,now = n + 1,last = n;
		while(p && a[p] < 0) -- p;
		for(int i = n; i > p; -- i){
			if(a[i] > ma){
				ma = a[i];
				vs[i] = true;
			}
			ans += ma;
		}
		if(!p){
			int ma = -2e9,ans = 0,now = n + 1,last = 0;
			for(int i = n; i > 1; -- i){
				if(a[i] > ma){
					ma = a[i];
					vs[i] = true;
				}
				ans += ma;
			}
			for(int i = n; i >= 1; -- i){
				if(vs[i]){
					int j = i - 1;
					while(j && !vs[j]){
						P[j] = -- now;
						-- j;
					}
					P[i] = -- now;
					++ j;
					if(i < n){
						if(j == i) std::swap(P[i],P[last]);
						else std::swap(P[i - 1],P[last]);
					}
					last = i;
				}
			}
			std::cout << ans << '\n';
			for(int i = 1; i <= n; ++ i) std::cout << P[i] << ' ';
			std::cout << '\n';
			continue;
		}
		for(int i = n; i > p; -- i){
			if(vs[i]){
				int j = i - 1;
				while(j > p && !vs[j]){
					P[j --] = -- now;
				}
				++ j;
				P[i] = -- now;
				if(i < n){
					if(i == j) std::swap(P[i],P[last]);
					else std::swap(P[i - 1],P[last]);
				}
				last = i;
			}
		}
		if(p == n - 1) P[n] = n,last = n;
		now = 0;
		for(int i = 1; i <= p; ++ i) now += a[i] >= 0;
		int cnt = now;
		for(int i = 1; i <= p; ++ i){
			if(a[i] >= 0) P[i] = now --,ans += (i - 1) * a[i];
			else P[i] = ++ cnt;
		}
		if(p > 0 && p < n){
			for(int i = p; i >= 1; -- i){
				if(a[i] < 0){
					std::swap(P[i],P[last]);
					goto nxt;
				}
			}
			std::swap(P[1],P[last]);
		}
		nxt:;
		std::cout << ans << '\n';
		for(int i = 1; i <= n; ++ i){
			std::cout << P[i] << ' ';
			vs[i] = false;
		}
		std::cout << '\n';
	}
	return 0;
}
```
