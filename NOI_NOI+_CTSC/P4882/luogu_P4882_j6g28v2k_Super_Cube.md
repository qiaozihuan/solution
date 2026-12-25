# Solution

一眼数位 dp。

设 $dp_{i,j,x,y,0/1}$ 表示正在填从高到低的第 $i$ 位，之前有 $j$ 个 $6$ 或 $9$，上一位是 $x$，上上位是 $y$，是否已满足条件。

那么枚举当前位要填的数字 $k\in[[i=n],9]$，继续往下递归求解就好了。边界情况为 $i=0$ 时若 $j\ge m$ 且已满足条件答案为 $1$，否则为 $0$。

需要注意的是 $n$ 可能小于 $3$，此时总共都没有 $3$ 位用来判断，直接 ~~打表~~ 把条件设为已被满足。

看到这里，相信此时你已经能打出下面这份代码。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
ll dp[55][55][15][15][2];
int n,m;
ll dfs(int dep,int cnt,int pre1,int pre2,int ok){
	if(!dep)return cnt>=m&&ok;
	ll&res=dp[dep][cnt][pre1+1][pre2+1][ok];
	if(~res)return res;
	res=0;
	for(int i=(dep==n);i<=9;++i)
		if(~pre2)
			res+=dfs(dep-1,cnt+(i==6||i==9),i,pre1,ok||(i+pre1+pre2==6||i+pre1+pre2==9||(i&&((pre1*pre1+pre2*pre2)%i==6||(pre1*pre1+pre2*pre2)%i==9))));
		else res+=dfs(dep-1,cnt+(i==6||i==9),i,pre1,ok);
	return res;
}
int main(){
	memset(dp,-1,sizeof(dp));
	scanf("%d%d",&n,&m);
	printf("%lld",dfs(n,0,-1,-1,n<=2));
	return 0;
}
```

哪里有问题吗？

不妨输入个稍大一点的数据：`40 0`，然后你发现它输出了负数。

乐。

好吧，说明爆 `long long` 了。于是你兴致冲冲地换上了 `__int128` 并打了个输出模板，再次输入了 `40 0`，然后它又输出负数了。

所以打高精吧。
