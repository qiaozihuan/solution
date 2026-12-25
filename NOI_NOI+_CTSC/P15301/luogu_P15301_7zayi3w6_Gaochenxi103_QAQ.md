## 做法
首先引入一个求 LIS 的算法。维护一个集合 $S$，按照顺序依次考虑将 $a_i$ 加入 $S$ 中。首先将 $a_i$ 直接加入 $S$，其次看看 $S$ 中是否存在大于元素 $x$。如果存在，将最小的 $x$ 从 $S$ 中删去。最后 $S$ 的大小就是 LIS 的长度。

对于这道题目，考虑一个状态 $(T,S)$，$T$ 表示已经选了的元素集合，$S$ 表示维护的 LIS 集合。看似是 $2^{n}\times 2^{n}$，实际上 $S\subseteq T$，所以每个元素用三种状态，都不属于、属于 $T$、属于 $T,S$。故合法状态是 $3^n$ 的。

考虑将上述状态表述成 DP，然后去数数。但会发现存不下。虽然合法情况是 $3^n$，但还是要开 $2^{2n}$ 的数组才行。于是考虑用```unordered_map```来存 DP 数组。例如```unordered_map<int, int> dp[1<<15];```，```dp[T]```就是存所有合法 $S$ 及其对应的方案数。

::::info[更多实现细节]
```dp[T]```就像一个```vector<pair<int,int>>```。可以用如下方式遍历。

```cpp
for(auto it:dp[T])
{
    int smsk=it.first;//对应的 S
    int val=it.second;//方案数
    ...
}
```
::::

考虑如何转移，每次 $O(n)$ 的枚举这次新增的点。注意如果枚举到的是钦定的卫兵，要专门判断是否为当前 $T$ 情况下应该选择的下一个卫兵。（即最小不属于 $T$ 的卫兵）

然后考虑转移，在已知 $S,T,a_i$ 的情况下。直接用开头讲的方式实现即可。注意常数。

::::info[转移代码细节和注释]
```cpp
for(int i=1;i<=n;i++)//考虑放 i
{
    if((msk>>(i-1))&1) continue;//放过了 
    if(ned>0&&sp[i]&&i!=a[ned]) continue;//是钦定部分卫兵点，但不是要选的点
    //msk 是选择集合 T，smsk 是 LIS 集合 S（注意二进制下 0-idx） 
    int nmsk=msk|(1<<(i-1));//在选择集合中加上 i 这个位置的值 
    int nsmsk=smsk|(1<<(i-1));//在LIS集合中加上这个 i 的位置 
    int mask_ge=~((1<<i)-1);//mask_ge 是 (+inf,i+1] 位为 1 的二进制数（注意二进制下 0-idx） 
    int tr=smsk&mask_ge;//在选择集合中，是否存在大于 i 的数 
    if(tr)//存在 
    {
        int j=__builtin_ctz(tr)+1;//将大于 i 的第一个位置记录下来 
        nsmsk&=~(1<<(j-1));//删去这个位置 
    }
    dp[nmsk][nsmsk]+=val;
}
```
::::

最后状态 $O(3^n)$，转移 $O(n)$。总体是 $O(3^n\times n)$。
## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,k,a[20],sp[20];
unordered_map<int, int> dp[1<<15];
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);

    cin>>n>>k;
    for(int i=1;i<=k;i++) cin>>a[i];
    for(int i=1;i<=k;i++) sp[a[i]]=i;

    if(k==1) 
	{
        cout<<1;
        return 0;
    }

    dp[0][0]=1;

    for(int msk=0;msk<(1<<n);msk++) 
	{
        int ned=-1;
        for(int i=1;i<=k;i++)//这一步如果要选钦定部分，要选第几个 
		{
            if(!((msk>>(a[i]-1))&1))  
			{
                ned=i;
                break;
            }
        }

        for(auto it:dp[msk])//选择集合为 msk 下的所有可能 LIS 表示集合 
		{
            int smsk=it.first;//对应的 LIS 状态 
            int val=it.second;//方案数 
            
            for(int i=1;i<=n;i++)//考虑第 msk.popcount()+1 个位置放 i 
			{
                if((msk>>(i-1))&1) continue;//放过了 
                if(ned>0&&sp[i]&&i!=a[ned]) continue;//是钦定部分点，但不是要选的点 

                int nmsk=msk|(1<<(i-1));//在选择集合中加上 i 这个位置的值 
                int nsmsk=smsk|(1<<(i-1));//在 LIS 集合中加上这个 i 的位置 
                int mask_ge=~((1<<i)-1);//mask_ge 是 (+inf,i+1] 位为 1 的二进制数（注意二进制下 0-idx） 
                int tr=smsk&mask_ge;//在选择集合中，是否存在大于 i 的数 
                if(tr)//存在 
				{
                    int j=__builtin_ctz(tr)+1;//将大于 i 的第一个位置记录下来 
                    nsmsk&=~(1<<(j-1));//删去这个位置 
                }
                dp[nmsk][nsmsk]+=val;
            }
        }
    }

    int ans=0;
    for(auto it:dp[(1<<n)-1]) 
	{
        if(__builtin_popcount(it.first)==k)ans+=it.second;//中间转移强制要求的钦定部分的单增，所以如果在 LIS 表示集合长度为 k，那么就是一个合法情况 
    }
    cout<<ans;
    return 0;
}
```
::::
