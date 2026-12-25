喜提最劣解一份。

很容易想到一个经典的模型：有一个矩形的黑白图片，如果白色无法从左边界连通到右边界，则黑色必然能从上边界连通到下边界。同理如果白色无法从左上角连通到右下角，则黑色必然能从左边界或下边界连通到右边界或上边界。

但是这道题有一个毒瘤的限制：必须只能往下或者往右。

于是略微地对模型稍加修改：对于一个点 $(r_1,c_1)$ 如果存在点 $(r_2,c_2)$ 满足 $r_2=r_1-1\land c_2\le c_1+1\lor r_2\ge r_1-1\land c_2=c_1+1$ 则从前者向后者连一条有向边。现在只需要时刻检查能否从左下边界走到右上边界。

然后就只需要建立三个集合代表可以从左下边界走到的点、可以走到右上边界的点和不知道能不能走的点。每次读入点时采用 DFS 更新集合即可。

时间复杂度 $O(k\log k)$。
```cpp
#include<iostream>
#include<set>
int n,m;
std::set<int>sr[100001],sc[100001],tr[100001],tc[100001],ur[100001],uc[100001];
void dfs(int r,int c)
{
	ur[r].erase(c),uc[c].erase(r),sr[r].insert(c),sc[c].insert(r);
	if(r)
	{
		auto it{ur[r-1].upper_bound(c+1)};
		if(it!=ur[r-1].begin())
			dfs(r-1,*--it);
	}
	if(c<m-1)
	{
		auto it{uc[c+1].lower_bound(r-1)};
		if(it!=uc[c+1].end())
			dfs(*it,c+1);
	}
	return;
}
void dft(int r,int c)
{
	ur[r].erase(c),uc[c].erase(r),tr[r].insert(c),tc[c].insert(r);
	if(r<n-1)
	{
		auto it{ur[r+1].lower_bound(c-1)};
		if(it!=ur[r+1].end())
			dft(r+1,*it);
	}
	if(c)
	{
		auto it{uc[c-1].upper_bound(r+1)};
		if(it!=uc[c-1].begin())
			dft(*--it,c-1);
	}
	return;
}
int main()
{
	std::cin.tie(nullptr)->sync_with_stdio(0);
	int k,v{};
	std::cin>>n>>m>>k;
	while(k--)
	{
		int r,c,z;
		std::cin>>r>>c>>z,r=(r^v)%n,c=(c^v)%m;
		if(sr[r].count(c)||tr[r].count(c)||ur[r].count(c))
		{
			std::cout<<"NIE\n";
			continue;
		}
		bool bs{r==n-1||!c||sr[r+1].lower_bound(c-1)!=sr[r+1].end()||sc[c-1].upper_bound(r+1)!=sc[c-1].begin()},bt{!r||c==m-1||tr[r-1].upper_bound(c+1)!=tr[r-1].begin()||tc[c+1].lower_bound(r-1)!=tc[c+1].end()};
		if(bs&&bt)
		{
			std::cout<<"TAK\n",v^=z;
			continue;
		}
		ur[r].emplace(c),uc[c].emplace(r),std::cout<<"NIE\n";
		if(bs)
			dfs(r,c);
		if(bt)
			dft(r,c);
	}
	return 0;
}
```
