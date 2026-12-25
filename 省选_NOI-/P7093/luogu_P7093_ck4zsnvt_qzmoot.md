# 题解：P7093 [CERC2014] Can't stop playing
## 前言
做题单遇见的题，看完后差不多一眼秒了，但是因为细节与数据无法获取的问题导致调试中红温了。
## 题目大意
给你一个序列，在处理到第 $i$ 个数时，可以把 $a_i$ 加入你构造出的序列的左边或者右边，新序列中的元素会立马像 `2048` 一样进行合成。要求最后的新序列是否能只包含一个数，如果可以，输出方案。
## 题目分析
### 性质的思考
构造题先考虑无解情况，一般会有一个无解可以特判，一个是正解相关的。\
发现题目告诉你 $a$ 中元素都是 $2$ 的整数次幂，这个十分具有启发性，这说明每次如果能合并可以直接通过加法来进位。\
那么必然最后如果只剩一个数了，说明所有数加起来一定得是 $2$ 的整数次幂，这是一个简单的无解判断。

那么接下来就是思考正解。发现这个题目特殊在可以往两边加。

先考虑如果只能在右侧加，如果玩过 `2048` 就可以感受出，将一堆下降的数放在一行，那么就可以一直把小的数加在末端，然后不停合并。否则就是无解的。

对于这题来说，既然左右都可以加，就相当于维护一个单峰序列。因为如果中间有凹陷的话，中间的数字就一定不会被合并了，两边的数无论怎么合并，都只会变大，所以无法合并。

同时，一个数在单峰的一侧显然只会出现一次，否则就会与我们的立即合并矛盾。
### 实现的思考
那么既然是要维护一个单峰的序列，值域还只有 $2^{13}$ 那么显然是状压之类的 dp。\
一个显然的思路，将中间隔断，分成两部分状压，记录两边的数有哪些，出现过的位置就为 $1$。\
这样的空间与时间复杂度是 $2^{26}$ 的，无法通过。\
一个套路，如果在 $i$ 时刻维护的两个状态的和是定值，显然只需要枚举一个值，这道题中也是如此，$i$ 时刻两个状态的和就是 $\sum_{j=1}^i a_j$。那么就可以将两个状态只记录一个。\
那么转移是简单的，判断一下 $a_i$ 是否小于等于某一侧的 $\operatorname{lowbit}$ 就行了。

**注意**\
目前的实现是有缺陷的，若在转移中，左侧的最大值与右侧的最大值是相等的，需要立即更新，否则不满足题目要求。

为了解决这个问题，我们钦定当前合成出的最大值在左侧，每次右侧进行更新后，我们立即判断两边最大的数能否进行合并，如果可以就将更新后的最大值从右侧去掉，加入左侧。

那么最后的答案就是 $l=\sum_{i=1}^n a_i,r=0$ 状态位置的值。

对于输出方案的 dp 题，一般是记录上一个转移的位置和输出的值，然后从末状态向初状态递归输出。
## CODE
```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mp make_pair
#define pb push_back
using namespace std;
constexpr int N=1005;
bool m1;
int n,a[N];
int f[N][(1<<13)+1];
pair<pii,bool>g[N][(1<<13)+1];
bool m2;
inline void upd(int a,int b,int c,int d,bool cur)
{
	if(f[c][d])
		f[a][b]=1,g[a][b]=mp(mp(c,d),cur);
}
inline int hbit(int x)
{
	x|=x>>1,x|=x>>2,x|=x>>4,x|=x>>8,x|=x>>16;return x-(x>>1);
}
void dfs(int x,int y)
{
	if(!x)return;
	dfs(g[x][y].fi.fi,g[x][y].fi.se);
	cout<<(g[x][y].se?'r':'l');
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
//	cerr<<fabs(&m1-&m2)/1024.0/1024.0<<"MB"; 
	int T;cin>>T;
	while(T--)
	{
		cin>>n;
		int sum=0;
		for(int i=1;i<=n;i++)
			cin>>a[i],sum+=a[i];
		if(__builtin_popcount(sum)!=1){cout<<"no\n";continue;}
		f[0][0]=1;
		sum=0;
		for(int i=1;i<=n;i++)
		{
			for(int S=0;S<=sum+a[i];S++)
				f[i][S]=0,g[i][S]=mp(mp(-1,-1),0);
			for(int S=0;S<=sum;S++)
			{
				int l=S,r=sum-S;
				int low_l=l&-l,low_r=r&-r;
//				cout<<low_l<<' '<<low_r<<'\n';
				if(low_l>=a[i] || !l)
					upd(i,l+a[i],i-1,l,0);
				int d=(hbit(l)<=hbit(r+a[i])?1:0)*hbit(r+a[i]);
				//如果不把中间可以合并的合并会出现最后错算成no 
				//写代码最开始想到了，但是最后的取值写错了导致出了问题 
				if(low_r>=a[i] || !r)
					upd(i,l+d,i-1,l,1);
			}
			sum+=a[i];
		}
		if(f[n][sum])
			dfs(n,sum),cout<<'\n';
		else
			cout<<"no\n";
	}
	return 0;
}
```
## TIPS
注意一下空间问题，我本地测的空间十分极限，能少开数组就少开。\
并且多测后记得清空 dp 数组，并且使用**复杂度**正确的清空方式。

点个赞吧。
