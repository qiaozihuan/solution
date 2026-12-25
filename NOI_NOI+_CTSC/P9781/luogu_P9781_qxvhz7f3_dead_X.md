## 前言
暴力乱杀。
## 题解
设 $f(x,y,z)$ 为当前乘积为 $x$，最后一个数为 $y$，是否已经出现过 $a_i\ge a_{i+1}$ 的方案数。

看起来状态数是 $O(n^2)$ 的，转移是 $O(n)$ 的，完全不可能通过。

但是仔细分析可以发现一些事实：

- $x$ 没有用，我们只关心 $\lfloor \frac{n}{x}\rfloor$，而这只有 $O(\sqrt n)$ 个。
- $y>\lfloor\frac{n}{x}\rfloor$ 的所有状态等价，因为下一个一定只能取 $a_i\geq a_{i+1}$，因此 $(x,y)$ 只有 $O(n)$ 个。
- 每次转移的时候使用整除分块处理 $\min(y,\lfloor\frac{n}{x}\rfloor)$ 相同的转移。

最后套一个 ``unordered_map`` 就做完啦！

复杂度玄学，能过就是赢。
## 代码
```cpp
// Problem: P9781 [HUSTFC 2023] 近似递增序列
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P9781
// Memory Limit: 512 MB
// Time Limit: 6000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

//泥の分際で私だけの大切を奪おうだなん
#include<bits/stdc++.h>
using namespace std;
#define ll long long
inline int read(){
   int s=0,w=1;
   char ch=getchar();
   while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
   while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=getchar();
   return s*w;
}
const int p=998244353;
int n,m,k;
unordered_map<ll,int> mp;
int f(int x,int y,int z)
{
	ll H=(1ll<<30)*x+(y<<1)+z;
	if(mp.count(H)) return mp[H];
	int res=1;
	if(z) res=(res+f(x,0,0))%p,res=(res+p-f(x,y,0))%p;
	for(int l=y+1,r; l<=x; l=r+1)
	{
		r=x/(x/l);
		for(int i=l; i<x/l&&i<=r; ++i)
			res=(res+f(x/l,i,z))%p;
		if(x/l<=r)
			res=(res+1ll*(r-max(x/l,l)+1)*f(x/l,x/l,z))%p;
	}
	return mp[H]=res;
}
signed main()
{
	int n=read();
	printf("%d\n",(f(n,0,1)+p-1)%p);
	return 0;
}
```
