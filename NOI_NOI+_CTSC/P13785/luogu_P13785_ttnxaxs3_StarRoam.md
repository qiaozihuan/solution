[P13785 [eJOI 2022] Longest Unfriendly Subsequence](https://www.luogu.com.cn/problem/P13785)

模拟赛的第三题，做了好久没做出来，但是思路没有偏离正解，但是最后几步想歪了。

首先我先打了个 $O(n \times m^2)$ 的暴力，最开始设定的 $f_{i,j}$ 是当前颜色为 $i$，转移的颜色为 $j$ 的最大值，后面我发现似乎只要固定当前的颜色，选取后面不同颜色的最大值即可，似乎不要选太多，但是我发现这个思路走下去是错的，于是更改了状态，变为选了第 $i$ 个，且转移的颜色为 $j$，对几个小的样例发现似乎只要求出每个 $i$ 的最大的一个转移即可，但是发现假了，因为无法确定之前的答案是否合法。

于是赛后看了一下题解，发现我们首先要合并连续的一段，因为他们的贡献是一样的。

记 $f_{i,j}$ 为 $i$ 从 $j$ 的最大长度，这里可以发现 $j$ 能取的值必须保证 $(j,i)$ 中不能有超过 $2$ 个数与 $a_i$ 和 $a_j$ 不同，简单来说能转移给 $i$ 的最优情况下（尽可能接近 $i$）的 $j$ 一定是与 $a_i$ 不同的三个分别不相等的值的下表，于是我们预处理出这三个位置，然后转移即可。

预处理的话借鉴了一下题解区里面大神的做法，记 $lst_{i,j}$ 为 $i$ 之前第 $j$ 个与 $a_i$ 不同，且没有出现过的数。

那么对于处理后的数组显然有 $lst_{i,1}=i-1$，而此时我们只需要将 $lst_{i-1,j}$ 分别转移给 $lst_{i,j+1}$，其中如果有 $a_{lst_{i-1,j}}=a_i$ 那么我们就跳过，跳过的次数最大是 $1$ 但我们有 $4$ 个转移值去填三个，这是一定能填满的。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=2e5+5;
int n,m,a[N],b[N],f[N][5],lst[N][5];
void init(){
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=3;j++)
			f[i][j]=lst[i][j]=0;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int Tst;
	cin>>Tst;
	while(Tst--)
	{
		n=0;
		cin>>m;
		for(int i=1;i<=m;i++)
		{
			int x;
			cin>>x;
			if(x!=a[n]) a[++n]=x;
		}
		init();
		for(int i=1;i<=n;i++)
		{
			lst[i][1]=i-1;
			for(int j=1,k=2;j<=3&&k<=3;j++){
				if(a[lst[i-1][j]]!=a[i])
					lst[i][k++]=lst[i-1][j];
			}
		}
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=3;j++)
			{
				for(int k=1;k<=3;k++)
				{
					int pre=lst[i][j];
					if(a[lst[pre][k]]==a[i]) continue;
					f[i][j]=max(f[i][j],f[pre][k]);
				}
				f[i][j]++;
			}
		}
		int ans=0;
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=3;j++)
				ans=max(ans,f[i][j]);
		}
		cout<<ans<<"\n";
	} 
	return 0;
}
/*
*/
```
