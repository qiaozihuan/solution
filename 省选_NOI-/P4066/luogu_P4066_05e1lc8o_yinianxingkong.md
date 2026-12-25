# [[SHOI2003] 吃豆豆](https://www.luogu.com.cn/problem/P4066)

# 前言

太水了就直接跳了。

# 解法分析

求两条不交最长不降子序列长度和的最大值。

首先不交是假的，因为只能往右或往上，走到一个点时两条路径后面就等价了，可以把相交部分交换成不交。

然后就是两条最长不降子序列长度和最大，这需要您较为充分的理解 `LIS` 的 $O(n\log n)$ 做法。

考虑那个辅助数组 $f_i$，含义是**长度为 $i$ 的最长不降子序列的最小结尾**，这样可以使后面替换最优，本质上是一种贪心。

那如果再加入第二条呢？我们保证第一条最优，将第一条替换下来的点加入第二条的 $f$ 数组。注意两个 $f$ 数组本质上是维护最优和次优解，因为把更次的解放进序列里一定不会更优，所以我们只需要在最优与次优里面考虑。还要注意 $f$ 数组并不代表两个最长不降子序列的长度，我们相当于用最优与次优的数拼成两个序列，而这显然能拼上。

# 实现

没什么好说的。

# 代码

~~比费用流短不少。~~

```cpp
#include<bits/stdc++.h>
#define N 2005
int n,p1,p2,b1[N],b2[N],vis[N];std::pair<int,int> s[N];
signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d%d",&s[i].first,&s[i].second);
	sort(s+1,s+1+n);
	for(int i=1;i<=n;i++){
		if(s[i].second>=b1[p1]) b1[++p1]=s[i].second;
		else{
			int pos=std::upper_bound(b1+1,b1+p1+1,s[i].second)-b1;
			if(b1[pos]>=b2[p2]) b2[++p2]=b1[pos];
			else *std::upper_bound(b2+1,b2+p2+1,b1[pos])=b1[pos];
			b1[pos]=s[i].second;
		}
	}
	printf("%d",p1+p2);
	return 0;
}
```

# 后记

降黄！

欢迎 `hack`！
