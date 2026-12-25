DP优化的超级好题。
## 做法
显然上来就有一个 $O(n^2)$ 的做法，$dp_{i,k}$ 表示 $[1,i]$ 中选择了 $k$ 个 Moo 区间的最小花费。考虑观察 $dp_i(k)$，发现在 $i$ 定的情况下对于 $k$ 是边际代价递增的。

随着 $k$ 增加，Moo 区间选择受到之前的限制。但由于所有 Moo 区间长度相同，方案之间存在交换性质。所以每次增加的代价都是当前局面最少的，之后增加代价不可能更优。形式化表达为 $dp_{i}(k)-dp_{i}(k-1)\le dp_{i}(k+1)-dp_{i}(k)$，也就是 $dp_i(k)$ 是一个下凸函数。~~实在不行 $O(n^2)$ 写出来打表观察凸性。~~

但凸性一般优化的是转移复杂度；对于状态 $O(n^2)$，转移 $O(1)$ 的 DP 显然没什么帮助。所以必须修改 DP 定义。

考虑分治，定义 $dp^{[l,r]}(k)$ 表示区间 $[l,r]$ 中选择 $k$ 个 Moo 区间的最小花费。套路的考虑先计算 Moo 区间不跨过 $\text{mid}$ 的方案 $dp^{[l,\text{mid}]}$ 和 $dp^{[\text{mid}+1,r]}$，再计算 Moo 区间跨过 $\text{mid}$ 的方案。

对于第一种，直接 $dp^{[l,\text{mid}]}$ 和 $dp^{[\text{mid}+1,r]}$ 做 $(\min,+)$ 卷积。

$$dp^{[l,r]}(k)=\min_{a+b=k}dp^{[l,\text{mid}]}(a)+dp^{[\text{mid}+1,r]}(b)$$

对于第二种，发现跨过 $\text{mid}$ 的 Moo 区间会占用 $[l,\text{mid}]$ 和 $[\text{mid}+1,r]$ 区间内一些位置。注意到 $L\le 3$，直接限制进状态。

>定义 $dp^{[l,r]}_{x,y}(k)$ 表示在区间 $[l+x,r-y]$ 中选择 $k$ 个 Moo 区间的最小花费。其中 $x,y\in[0,L-1]$。

那么第二种的转移就可以写成。

$$dp_{x,y}^{[l,r]}(k)=\min_{a+b+1=k}\min_{p\in[0,L-1]}dp^{[l,\text{mid}]}_{x,p}(a)+dp^{[\text{mid}+1,r]}_{L-p,x}(b)+w_{\text{mid}-p}$$

枚举 $p$ 表示 $[\text{mid}-p,\text{mid}-p+L-1]$ 这个区间选做 Moo 区间。$w_i$ 表示以 $i$ 作为 Moo 区间起点的花费。

考虑将两种情况归一。定义 $F_{\text{mid},p}=[0,w_{\text{mid}-p}]$。其中 $F_{\text{mid},p}(0)=0,F_{\text{mid},p}(1)=w_{\text{mid}-p}$，转移如下。

$$
dp_{x,y}^{[l,r]}(k)=\min_{a+b+c=k}\min_{p\in[0,L-1]}dp_{x,p}^{[l,\text{mid}]}(a)+ dp^{[\text{mid}+1,r]}_{L-p,y}(b)+ F_{\text{mid},p}(c)
$$

将转移看做三个下凸函数的 $(\min,+)$ 卷积。枚举 $x,y,p$，每次做两次闵可夫斯基和即可。实际上如果枚举的 $x,y,p$ 状态非法跳过即可。以免计算到非法状态导致答案偏小。

$$
dp_{x,y}^{[l,r]}=dp_{x,p}^{[l,\text{mid}]}\otimes dp^{[\text{mid}+1,r]}_{L-p,y}\otimes F_{\text{mid},p}
$$

每次合并两个凸函数的时候直接 $O(n)$ 合并即可。因为分治 DP 的层数是 $O(\log n)$ 的，每个 $[l,r]$ 内枚举 $x,y,p$ 是 $L^3$ 的。$O(n)$ 合并的次数是 $O(L^3\log n)$ 的。总时间复杂度就是 $O(L^3n\log n)$ 的。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+10;
int L,n,c[N],w[N];
string s;
struct info{
	vector<int> dp[3][3];
	info()
	{
		for(int i=0;i<L;i++)
		{
			for(int j=0;j<L;j++)
			{
				dp[i][j].push_back(0);
			}
		}
	}
};
void init()
{
	cin>>L>>n>>s;s='#'+s;
	for(int i=1;i<=n;i++)cin>>c[i];
	for(int i=1;i<=n;i++)
	{
    	if(i+L-1>n)continue;
		if(s[i]!='M')w[i]+=c[i];
		for(int j=1;j<L;j++)
		{
			if(s[i+j]!='O')
			{
				w[i]+=c[i+j];
			}
		}
	}
}
inline vector<int>merge(vector<int>a,vector<int>b)//两个下凸序列闵可夫斯基和
{
	assert(a.size()&&b.size());
	vector<int>dc;
	dc.push_back(a[0]+b[0]);
	int p=1,q=1;
	while(1)
	{
		if(p==(int)a.size()&&q==(int)b.size())break;
		
		if(q==(int)b.size()||(p<(int)a.size()&&a[p]-a[p-1]<b[q]-b[q-1]))
		{
			dc.push_back(a[p]-a[p-1]);
			p++;
		}
		else
		{
			dc.push_back(b[q]-b[q-1]);
			q++;
		}
	}
	for(int i=1;i<(int)dc.size();i++)dc[i]+=dc[i-1];
	return dc;
}
inline vector<int>Min(vector<int>x,vector<int>y)
{
	if(x.size()>y.size())swap(x,y);
	for(int i=0;i<(int)x.size();i++)y[i]=min(y[i],x[i]);
	return y;
}

info solve(int l,int r)
{
	info nw;
	if(l==r)
	{
	    if(L==1)nw.dp[0][0].push_back(w[l]);
		return nw;	
	}
	int mid=(l+r)/2;
	info ls=solve(l,mid);
	info rs=solve(mid+1,r);
	
	for(int x=0;x<L;x++)
	{
		for(int y=0;y<L;y++)
		{
			nw.dp[x][y]=merge(ls.dp[x][0],rs.dp[0][y]);
		}
	}
	for(int x=0;x<L;x++)
	{
		for(int y=0;y<L;y++)
		{
			for(int t=1;t<L;t++)
			{
    			if(mid-t+1<l+x||mid-t+L>r-y)continue;//选择区间超过了 [l+x,r-y] 这个范围 
				nw.dp[x][y]=Min(nw.dp[x][y],merge(merge(ls.dp[x][t],rs.dp[L-t][y]),{0,w[mid-t+1]})); 
			}
		}
	}
	return nw;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    info ans=solve(1,n);
    assert((int)ans.dp[0][0].size()>n/L);
    for(int i=1;i<=n/L;i++)cout<<ans.dp[0][0][i]<<"\n";
    return 0;
}
```
::::
