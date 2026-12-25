## 题意
二人博弈。坐标系上有 $n$ 个不同的黑格。两人轮流操作每次可选一个黑格 $(x,y)$，反转满足 $0\le i,j<\min(x,y)$ 的所有 $(x-i,y-j)$ 的黑白状态。不能操作者败。
## 分析
利用二维前缀和的博弈。

容易发现，初始每个黑格的游戏是独立的。那么根据 SG 定理每个子游戏异或起来就是总的 $SG$ 值。下面考虑子游戏 $(x,y)$。

不妨设 $x>y$，则 $\min(x,y)=y$，所以操作之后 $x - y<i\le x,0<j\le y$ 的 $(i,j)$ 都被翻转了。

这个东西看上去很连续可以二维前缀和，所以我们设 $s_{x,y}=\bigoplus_{1\le i\le x,1\le j\le y} sg_{i,j}$。那么就有 $sg_{x,y}=s_{x,y}\oplus s_{x-y,y}\oplus sg_{x,y}\oplus1$。得到 $s_{x,y}=s_{x-y,y}\oplus1$。这不是辗转相除吗，于是你就可以 $O(\log V)$ 求 $s_{x,y}$ 了。

然后二维差分还原回 $sg_{x,y}=s_{x,y}\oplus s_{x-1,y}\oplus s_{x,y-1}\oplus s_{x-1,y-1}$。做完了。
## 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
int s(int x,int y)
{
	if(!y) return 0;
	return ((x / y) & 1) ^ s(y,x % y);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	int t,n;
	cin>>t;
	while(t --)
	{
		cin>>n;
		int res = 0;
		for(int i = 1,x,y; i <= n; i ++) cin>>x>>y,res ^= s(x,y) ^ s(x - 1,y) ^ s(x,y - 1) ^ s(x - 1,y - 1);
		if(res) cout<<"FIRST\n";
		else cout<<"SECOND\n";
	}
	return 0;
}
```
