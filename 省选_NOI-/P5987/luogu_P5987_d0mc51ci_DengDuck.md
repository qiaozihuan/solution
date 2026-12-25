这题显然每一维都是独立的，我们应该单独考虑并分别最大化。

线段要么向内连，要么向外连。

我们发现，对于每个格子，想要在一条线段中，线段的状态是唯一的。

我们考虑将所有线段的状态转换为数值来保存，来表示一种方案，这一点可以考虑随机权值哈希，给每个线段随机一个权值，如果方案中线段向内连，那么就加上这个权值。

那么我们可以用点差分小科技，就可以算出每个格子对应的线段的哈希权值，进一步得出每种哈希权值对应格子长度，统计最长的即可。

时间复杂度为 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define X first
#define Y second
using namespace std;
const LL N=5e5+5;
vector<pair<LL,LL> >xl,yl,v;
map<LL,LL>ma;
LL n,x,y,xx,yy,mxx,mxy;
LL rd()
{
	LL a=rand()*rand(),b=rand()*rand();
	return a*b;
}
LL work(vector<pair<LL,LL> >li,LL Mx)
{
	ma.clear(),v.clear();
	for(auto i:li)
	{
		LL val=rd();
		v.push_back({i.X,val});
		v.push_back({i.Y,val});
	}
	v.push_back({0,0});
	v.push_back({Mx,0});
	sort(v.begin(),v.end());
	LL len=v.size(),sum=0;
	for(int i=0;i<len-1;i++)
	{
		sum^=v[i].Y;
		if(v[i].X<v[i+1].X)ma[sum]+=v[i+1].X-v[i].X;
	}
	LL mx=0;
	for(auto i:ma)
	{
		mx=max(mx,i.Y);
	}
	return mx;
}
int main()
{
	srand(time(0));
	scanf("%lld%lld%lld",&n,&mxx,&mxy);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld%lld%lld%lld",&x,&y,&xx,&yy);
		if(x>xx)swap(x,xx);
		if(y>yy)swap(y,yy);
		xl.push_back({x,xx});
		yl.push_back({y,yy});
	}
	printf("%lld",work(xl,mxx)*work(yl,mxy));
}
```
