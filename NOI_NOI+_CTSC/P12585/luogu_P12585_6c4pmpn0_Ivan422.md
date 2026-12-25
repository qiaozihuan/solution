> 哦怎么又浪费一个晚上，我还有一堆题没做呢。为什么我的暴力错了？关键观察有问题。但是~~感觉这题比较有感觉~~，只是赛时不知道为什么破防了没写出来。

~~其实可以扔 DP 豪题里面~~。把全部信息扔进去转移：$f_{h,[l,r],u}$，也就是区间 $[l,r]$ 内全部数都在 $h$ 步走到 $u$ 的最小搭建代价。不知道当时写的暴力错哪里了，反正可以直接转化为非常显然的转移方法。

::::info[可读性为 $\mathcal O$ 的文字描述]

注意到代价是 $dis^2$ 的形式，那么显然的：**方向一定是往 $u$ 走，而不跨过 $u$，来回跳显然劣于不直接跳**（但是注意，这里有一个**关键性质**在于可以利用多次跳跃，那么就可以借助一个点达到来回跳的目的，却不劣，大样例太水了）。根据这一点，那么我们就考虑枚举左侧区间的划分情况以及右侧区间的划分情况。然后划分完后两侧不相干，则优化掉一侧的范围，因为反正都是到 $u$，则我们简化为 $f_{h,u,p}$，即区间 $[p,u]$ 到 $u$ 点（或 $[u,p]$，随具体情况而定）$h$ 步之内到 $u$ 的最小贡献。

那么根据加粗字，可以给出一个推论就是 $p\le u$ 时一定是由 $[1,p]$ 内一个点的所属状态转移过来的，这也是因为来回转移（绕过目标点）是劣的。那么此时我们从 $i-1\to 1$ 考虑转移来源点。此时对于转移，$f_{h-1,j,u}$ 满足 $j\le u$ 的部分综合上未考虑的部分 $f_{h,i,u+1}$ 一起转移。这一部分的意义：先用 $\le h-1$ 步的机会走到 $u$，然后再让 $u$ 集体转移到 $i$。

这点与我的暴力不符。我们注意到，只要一个点 $i\to j$ 已经有连边了，那么此时靠近的点不一定要自力更生，而是借助这条边跳过去。

::::

具体的转移如下：

$$
\begin{aligned}
f_{h,i,u+1}+f_{h-1,j,u}+|x_j-x_i|^2 &\to f_{h,i,j} \ (j\le u)\\
\min\{f_{h,i,u+1}+f_{h-1,j,u}+|x_j-x_i|^2\}+f_{h-1,j,u}&\to f_{h,i,u} \ (j>u)
\end{aligned}
$$

右侧转移同理。最终时间复杂度 $\mathcal O(n^4)$。（阅读的时候发现题解写的地方有些不符，附上一张图片来解释 qwq）

::::success[非常好懂的图片题解]{open}

![](https://cdn.luogu.com.cn/upload/image_hosting/l8e2w3gu.webp)

字体是 Maple Mono，也是非常好看好吧。

这里其实漏掉了一个转移，但是也很好理解，就是上文转移的第二行这一类的转移。除了让一部分走左侧通道，也可以选择让 $u$ 在 $j$ 的左侧，然后走 $u\to i$ 这个 DP 的时候就可以走 $u\to j\to i$ 这个转移。鉴于这个比较好理解就不补上去了 qwq。


::::

::::success[代码（交互）]
```cpp
// #define FileIO

#include <vector>
#include <bits/stdc++.h>

void stations(std::vector<int> X);
void answer(std::vector<long long> Ans);

using namespace std;
#define il inline
#define ll long long
const int N=150+10;
// ---------------------------------------------------- //
int test_id; ll f[N][N][N],n,x[N];
il void ckmin(ll &p,ll v){ p=(p>v?v:p); }
// ---------------------------------------------------- //
void stations(vector<int> X){
    n=X.size(); for(int i=1;i<=n;++i) x[i]=X[i-1]; 
	for(int i=0;i<=n;++i) for(int j=0;j<=n;++j) for(int k=0;k<=n;++k) f[i][j][k]=1e18;
	for(int i=1;i<=n;++i) f[0][i][i]=0;
	for(int h=1;h<n;++h) for(int i=1;i<=n;++i){ // 枚举目标点进行转移
		f[h][i][i]=0;
		for(int j=i-1;j;--j){ // 左侧起始点情况 
			ll w=1e18;
			for(int u=i-1;u>=j;--u) // 枚举分界点，一部分直接走到 i，一部分先走到 j 再借助桥直接跳走
				ckmin(w,f[h][i][u+1]+f[h-1][j][u]+(x[i]-x[j])*(x[i]-x[j]));
			ckmin(f[h][i][j],w);
			for(int u=1;u<j;++u) // 或者借助之前已有的桥去跳跃（注意桥必须存在，用本轮的 w）
				ckmin(f[h][i][u],f[h-1][j][u]+w);
		}
		for(int j=i+1;j<=n;++j){ // 右侧起始点情况 
			ll w=1e18;
			for(int u=i+1;u<=j;++u) // 枚举分界点，一部分直接走到 i，一部分先走到 j 再借助桥直接跳走
				ckmin(w,f[h][i][u-1]+f[h-1][j][u]+(x[i]-x[j])*(x[i]-x[j]));
			ckmin(f[h][i][j],w);
			for(int u=n;u>j;--u) // 或者借助之前已有的桥去跳跃（注意桥必须存在，用本轮的 w）
				ckmin(f[h][i][u],f[h-1][j][u]+w);
		}		
	}
    vector<ll> ans;
	for(int h=1;h<n;++h){
        ll res=1e18;
		for(int i=1;i<=n;++i) ckmin(res,f[h][i][1]+f[h][i][n]);
	    ans.push_back(res);
    }
    answer(ans);
	return;
}

```

::::
