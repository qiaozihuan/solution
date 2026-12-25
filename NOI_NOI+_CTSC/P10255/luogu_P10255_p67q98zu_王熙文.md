## 思路

先将 $a$ 差分（直接在 $a$ 数组上进行），那么区间加变为单点加。对于 $a$ 上的一段极长不为 $0$ 的段，设长度为 $len$，那么它对 $b$ 的贡献是：$b_i \gets b_i + \max(len+1-i+1,0)$。

因为极长的段的总长度 $\le n$，所以 $len$ 不同的只有 $\mathcal O(\sqrt{n})$ 种。可以使用 `set` 大力维护出每一种 $len$ 以及它出现的个数。具体而言，对于某次将 $a_i$ 从 $0$ 修改为 $1$ 或者相反的操作，使用 `set` 找到 $i$ 左、右连续 $1$ 的个数，并合并或分裂即可。现在可以将问题转化成：有一个序列 $b$ 初始为 $0$，有 $\mathcal O(\sqrt{n})$ 个二元组 $(x,y)$（满足 $\sum xy \le \mathcal n+1$），每个二元组对每个 $b_i$ 的贡献为 $y \cdot \max(x-i+1,0)$，求 $b$ 的异或和。这个转化实际上是加强了问题，因为每次操作只会修改 $\mathcal O(1)$ 个二元组，而这里我们要认为这些二元组都是新的，重新求一遍。但因为加法和异或很难放在一起做，所以修改 $\mathcal O(1)$ 个二元组也会产生很大的代价，不如放在一起做。

因为等差数列对应项加起来后仍然是等差数列，所以 $b$ 最终会形成 $\mathcal O(\sqrt{n})$ 个等差数列，而且这是容易求出来的（按 $x$ 从小到大遍历二元组，并维护当前段的左端点的 $b_i$ 值以及 $x$ 大于等于当前段的 $y$ 之和，后者是这一段的公差）。接下来要分析这些等差数列有什么性质。可以发现 $\sum [x >B]y \le \dfrac{n+1}{B}$。因此大于 $B$ 的公差较小。考虑根号分治，小于等于 $B$ 时可以暴力求出 $b$ 并异或起来，大于 $B$ 时求出公差 $\le \dfrac{n+1}{B}$ 的等差数列异或和即可。这个问题可以预处理。预处理 $vis_{i,j}$ 表示 $j,j-i,j-2i,\cdots$（直到最后一个大于 $0$ 的数结束）这个等差数列的异或和，那么上面问题的异或和可以将左右端点的 $vis$ 值异或得出（相当于前缀和的减）。

## 代码

代码中的 `B` 是 $\dfrac{n+1}{B}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int B=200;
int vis[210][200010];
int n,m;
int a[200010];
int b[200010];
int cnt[200010];
set<int> stlen;
void add(int x)
{
	if(x==1) return;
	if(++cnt[x]==1) stlen.insert(x);
}
void del(int x)
{
	if(x==1) return;
	if(--cnt[x]==0) stlen.erase(x);
}
int get_ans()
{
	auto now=stlen.begin();
	int sum=0,ccnt=0;
	while(now!=stlen.end()) sum+=((*now)-1)*cnt[*now],ccnt+=cnt[*now],++now;
	int wz=2,ans=0;
	now=stlen.begin();
	while(now!=stlen.end())
	{
		if(ccnt>B)
		{
			for(int i=wz; i<=(*now); ++i) ans^=sum,sum-=ccnt;
			ccnt-=cnt[*now];
		}
		else
		{
			ans^=vis[ccnt][sum];
			sum-=((*now)-wz+1)*ccnt;
			ans^=vis[ccnt][sum];
			ccnt-=cnt[*now];
		}
		wz=(*now)+1,++now;
	}
	return ans;
}
set<pair<int,int>> st;
void change(int wz,int x)
{
	if(a[wz]==0) // 0->1
	{
		auto wwz=st.lower_bound({wz,0});
		int l=0,r=0,ll=wz,rr=wz;
		if(wwz!=st.end() && (*wwz).first==wz+1)
		{
			r=(*wwz).second-(*wwz).first+1,rr=(*wwz).second;
			wwz=st.erase(wwz);
		}
		if(wwz!=st.begin() && (*--wwz).second==wz-1)
		{
			l=(*wwz).second-(*wwz).first+1,ll=(*wwz).first;
			st.erase(wwz);
		}
		del(l+1),del(r+1),add(l+r+2);
		st.insert({ll,rr});
	}
	else if(a[wz]+x==0) // 1->0 
	{
		auto wwz=st.lower_bound({wz,(int)1e9}); --wwz;
		pair<int,int> now=(*wwz);
		st.erase(wwz);
		del(now.second-now.first+2);
		if(now.first!=wz) add(wz-now.first+1),st.insert({now.first,wz-1});
		if(wz!=now.second) add(now.second-wz+1),st.insert({wz+1,now.second});
	}
	a[wz]+=x;
}
signed main()
{
	ios::sync_with_stdio(false),cin.tie(0);
	cin>>n>>m;
	for(int i=1; i<=B; ++i)
	{
		for(int j=1; j<=n+5; ++j) vis[i][j]=j^(j>i?vis[i][j-i]:0);
	}
	for(int i=1; i<=n; ++i) cin>>a[i];
	for(int i=n; i>=2; --i) a[i]-=a[i-1];
	for(int i=2; i<=n; ++i)
	{
		if(a[i]==0) continue;
		int now=i;
		while(now<=n && a[now]!=0) ++now;
		--now;
		add(now-i+2);
		st.insert({i,now});
		i=now;
	}
	cout<<(get_ans()^n)<<'\n';
	for(int i=1; i<=m; ++i)
	{
		int l,r,x; cin>>l>>r>>x;
		if(x!=0)
		{
			if(l!=1) change(l,x);
			if(r!=n) change(r+1,-x);
		}
		cout<<(get_ans()^n)<<'\n';
	}
	return 0;
}
```
