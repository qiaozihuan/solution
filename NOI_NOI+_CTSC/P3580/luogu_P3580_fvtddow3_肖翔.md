显然可以考虑 $dp_{i}$ 表示第 $i$ 个车回去需要多久。

考虑转移，枚举一个 $j$，表示从 $j+1$ 到 $i$ 的车放在同一批回。

那么则有 
$$
dp_{i}=\min\{\max(dp_{j}+i-j-1,t_{i})+2\times S+i-j-1 | 0 \le j < i \}
$$

（$t_{i}$ 更大时就等到 $t_{i}$ 时刻再转移，前面的一个一个放。不然要等到前 $j$ 个弄完了再把 $j+1$ 到 $i$ 的依次放上去）

直接做是 $O(n^2) $ 的，发现 $dp_{i} $ 与 $t_{i}$ 都具有单调性，似乎大有文章。很多同学到这里直接上了单调队列，但我比较菜，想到的是二分。

首先作小变形，把 $\min$  里面的式子变得好讨论一点。
$$
dp_{i}=\min\{\max(dp_{j}-j,t_{i}-i+1)+2\times S+2\times i-j-2 | 0 \le j < i \}
$$

（$\max$ 对加减法有分配律 ~~其实不变一样好做~~ ）

为了方便，令 $a=t_{i}-i+1,b=2\times S+2\times i-2$，可以发现对于确定的 $i$，它们都是常数。

分类讨论拆开式子:

1. 当 $a \ge dp_{j}-j$，式子变成 $a+b-j$，显然在 $j$ 最大时取得最小。
而 $dp_{j}-j$ 显然也是单调的，所以二分查找最后一个小于等于 $a$ 的 $dp_{j}-j$ 即可，后代入。

2. 当 $a < dp_{j}-j $，式子变成 $dp_{j}-2\times j+b$，可以发现 $dp_{j}-2\times j$ 也是具有单调性的。该式在 $j$ 最小时取得最小，而满足条件的 $j$ 刚好是情况 $1$ 中的 $j$ 的后一个，非常美妙，直接代入。

最后对两种情况取个最小值即可。注意处理边界，并对 $t_{i}$ 相同的情况进行处理。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=1e6+10;
int n,dp[maxn],t[maxn],s;
inline int rd(){
	int x=0,f=1;char c=getchar();
	while(!isdigit(c)){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(isdigit(c)){
		x=x*10+c-'0';
		c=getchar();	
	}
	return x*f;
}
inline int find(int x,int i){
	int l=-1,r=i,mid;
	while(l+1!=r){
		mid=l+r>>1;
		if(dp[mid]-mid<=x)l=mid;
		else r=mid;
	}
	return l;
}
signed main(){
	cin>>n>>s;
	t[0]=-1;
	for(int i=1;i<=n;i++)t[i]=max(rd(),t[i-1]+1);
	for(int i=1;i<=n;i++){
		dp[i]=0x7f7f7f7f;
		int p1=find(t[i]-i+1,i),a1=0x7f7f7f7f;
		a1=t[i]-i+1+2*s+2*i-2-p1;
		int p2=p1+1,a2=0x7f7f7f7f;
		if(p2<i)a2=dp[p2]-2*p2+2*s+2*i-2;
		dp[i]=min(a1,a2);
	}
	cout<<dp[n];
}
```
