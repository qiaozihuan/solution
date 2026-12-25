# [P4563 [JXOI2018] 守卫](https://www.luogu.com.cn/problem/P4563)
## by jr_zch

## 思路 & 解法

当你看见数据范围中有 $1$ 档比较重要的分数：

$$n \leq 500$$

这不就是为区间 dp 量身定制的吗？所以可以先从区间 dp 的方面入手，然后从某个角度去优化成 $O(n^2)$。

设状态 $f_{i,j}$ 表示区间 $i \sim j$ 所有点都被覆盖的最小价值，其实并不是很好转移，所以说可以自己造组数据手玩一下。比如下面这个：

![](https://cdn.luogu.com.cn/upload/image_hosting/gdecyp0x.png)

* 定理 $1$：在一个区间内，**最右边的点一定会被选中**。
> 因为所有点都是往左边延伸的，所以最右边的点一定会被选中。

那么可以思考最右边的点可以覆盖到哪些点：

![](https://cdn.luogu.com.cn/upload/image_hosting/l0u8lr7y.png)

那么除开这些已经被覆盖掉的点，剩下的点似乎可以分段处理，毕竟我们现在是在考虑 $O(n^3)$ 的算法。考虑每一段的未盖点由哪些点去覆盖。设区间 $l \sim r$ 这段区间未被覆盖，那么显然可以选择其区间内的点，或者是 $r$ 右边的点，但经过模拟，对于区间右边，似乎只有 $r + 1$ 可以产生贡献（是产生贡献，并不一定可以完全覆盖）。即要么从 $f_{l,r}$ 转移过来，要么从 $f_{l,r+1}$ 转移过来。

![](https://cdn.luogu.com.cn/upload/image_hosting/1tz96exe.png)

绿色边是 $j$ 能看见的，红色边是 $j$ 看不见的，即 $l$，$r$，浅蓝边是 $r+1$ 能看见的。

* 定理 $2$：每段 $j$ 看不见的区间 $l \sim r$，要么选择 $r+1$，要么选择其区间内的点。
> 需要证明 $r+2 \sim j$ 这段区间中所有 $j$ 可见的点都看不见 $l \sim r$ 中的任何一个点。
> 
> 考虑反证法，假设有这样的一个点能看见 $r$，设它是 $k$，那么因为 $j$ 能看见 $r+1$，所以 $slope(j,r+1)>slope(k,r+1)$。又因为 $k$ 能够看见 $r$，那么 $slope(k,r+1)>slope(r,r+1)$，所以 $slope(j,r+1)>slope(r+1,r)$，即 $j$ 可以看见 $r$，与定义相矛盾，得证。
>
> ![](https://cdn.luogu.com.cn/upload/image_hosting/wj2wozxc.png)
>
> 可能会有人疑惑，$j$ 和 $r$ 只是不经过 $r+1$ 这个点，如果经过了其他点呢？后文会提到关于该问题的细节以及证明。

如果有 $m$ 段 $j$ 看不见的点，那么现在的方程就是 $f_{i,j}=\sum_{k=1}^{m} \min(f_{l_k,r_k},f_{l_k,r_k+1})+1$。即每段代价和加上选择了右端点。

### 优化

前面已经说过了，每个区间的右端点是一个很重要的点，稍加分析后可知，在右端点固定的情况下，看不见的区间也是固定的，但是却进行了重复计算。从这方面入手，可以固定右端点往左边扫描，来去除重复计算。

```cpp
if(now==-1||k(j,now)>k(now,i)) f[i][j]=f[i+1][j],now=i;
else f[i][j]=min(f[i][now],f[i][now-1])+f[now+1][j];
```

如果 $i$ 可见，那么 $f_{i,j}=f_{i+1,j}$，如果 $i$ 不可见，将最左边一段不可见的算作一个整体进行更新：$f_{i,j}=f_{now,j}+\min(f_{i,now},f_{i,now-1})$。其中 $now$ 是当前 $j$ 能看见得最远左端点的位置。

注意到判断是否可见时，我使用的是和上文证明过程中类似的方法，都是只看两点连线会不会被最左边的点挡住。要解释这个问题，首先得弄清楚：从一个点出发，与左边点的连线的斜率是递减的。

结合判断两点是否可见的方法，我们要判断 $p_1$，$p_3$ 是否可见，需要满足对于中间的任意一点 $p_2$，满足 $slope(p_1,p_2) > slope(p_1,p_3) > slope(p_2,p_3)$ 三条不等关系中的任意一条即可，在这道题的代码实现过程中，$slope(p_1,p_3)$ 相当于是定值，那它只需要小于最小的 $slope(p_1,p_2)$，这个 $p_2$ 就是最左边的那一个 $p_1$ 可见的点。所以在判断右端点是否可见一个点时，只需经过当前可见的最远点即可。

那么这道题就做完了。

## Code：
```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn=5e3+7,inf=0x3f3f3f3f;
int n,now,ans=0;
int h[maxn],f[maxn][maxn];
vector<int> e[maxn];

double k(int x,int y){
	return double(h[x]-h[y])/double(x-y);	
}

int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&h[i]);
	for(int j=1;j<=n;j++){
		f[j][j]=1,now=-1;
		for(int i=j-1;i;i--){
			if(now==-1||k(j,now)>k(now,i)) f[i][j]=f[i+1][j],now=i;
			else f[i][j]=min(f[i][now],f[i][now-1])+f[now+1][j];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++) ans^=f[i][j];
	}
	printf("%d",ans);
	return 0;
}
```
