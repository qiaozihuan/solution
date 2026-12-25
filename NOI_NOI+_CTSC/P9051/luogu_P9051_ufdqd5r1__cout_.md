审核题解，管理员辛苦了！

考虑最大值最小，直接二分（不要在意什么是最大子段和）。

我们考虑正常的最大连续子段和怎么做。

设 $dp_i$ 表示前 $i$ 个数，钦定第 $i$ 个数必选的最大后缀和。

转移显然是好转的，但在这道题中，我们需要加上一位选择 $a$ 还是 $b$。

所以我们设 $dp_{i,j}$ 为前 $i$ 个数，我们选了 $j$ 次 $a$ 序列。

那么 $dp_{i,j}=\max(\max(dp_{i-1,j}+b_i,b_i),\max(dp_{i-1,j-1}+a_i,a_i))$，轻松转移。

二分答案是需要特殊判断加进来的值是否小于二分的 $mid$。

我们会了 $O(n^2 \log W)$，$W$ 表示最大连续子段和最大值。

之后我们考虑一件事情，我们对于一个点，我们能不能不区分 $a$ 序列和 $b$ 序列呢。

显然可以，我们将 $a$ 序列钦定每一个 $a_i$ 都小于等于 $b_i$。

之后怎么区分呢，我们考虑这与 $a$ 序列原本的大小有关。

我们设 $a$ 序列中原来就满足 $a_i \le b_i$ 的有 $d$ 个。

当 $d<k$ 时，说明 $a$ 不够满足 $k$ 的限制，我们要将 $k-x$ 个较大 $a$ 值选择。

否则，我们将选 $d-k$ 个较大的 $b$。

之后我们记录一下哪些点没被交换（输出答案并记录哪些点无法交换）

之后我们发现我们要申请图灵奖了，因为我们要将一个类似背包的东西优化成 $O(n)$ 我们考虑有没有什么单调性之类的东西。

我们发现我们每次的增加值是单调递增的，简单把式子拆开即可。

我们发现我们的式子的取 max 时可以把 $a_i$ 提出来，相当于前一个 $dp$ 与 $0$ 取 max。

我们考虑与 $0$ 取 max 只发生在一个前缀，值超过 $m$ 则是一个后缀。

我们考虑对于每一层转移，都将增加值扔到 set 里，当该点可以选择时，将 $b_i-a_i$ 扔到 set 里（后文的 $a$，$b$ 都是预处理过的）。

如果当前值超过 $mid$ 我们从后往前弹出 set 中的值。

如果值小于 $0$，分类讨论，如果加上该起点就能大于 $0$ 了，我们将这个点扔到可选的集合中。

如果不行，就将该点贡献扣除，继续减。

我们成功完成了第一个询问，之后第二个怎么做呢，我们只保留可选集合的前 $k$ 位负成一即可，之后按照交换输出 $A$，$B$ 即可。

```cpp
#include <bits/stdc++.h>
#define int long long
#define N 100005
using namespace std;
int n,k;
int a[N],b[N],op[N];
vector <int> mp;
struct node
{
	int w,i;
	bool operator < (const node&x)const
	{
		if(w==x.w)
			return i<x.i;
		return w<x.w;
	}
};
set <node> s;
bool check(int mid)
{
	mp.clear();
	s.clear();
	int pre=0,sum=0;
	for(int i=1;i<=n;i++)
	{
		pre+=a[i];
		if(op[i])
		{
			s.insert({b[i]-a[i],i});
			sum+=b[i]-a[i];
		}
		while(pre+sum>mid)
		{
			if(s.empty())
				return 0;
			auto it=s.end();
			it--;
			sum-=(*it).w;
			s.erase(it);
		}
		while(pre<0)
		{
            if(s.empty())
			{
				pre=0;
				break;
			}
            if(pre+(*s.begin()).w<0)
			{
                pre+=(*s.begin()).w;
				sum-=(*s.begin()).w;
                mp.push_back((*s.begin()).i);
                s.erase(s.begin());
            }
            else
			{
                int w=(*s.begin()).w,id=(*s.begin()).i;
                s.erase(s.begin());
				sum-=w;
                w+=pre;
				pre=0;
				s.insert({w,id});
				sum+=w;
            }
        }
	}
	auto it=s.begin();
	while(it!=s.end())
	{
		mp.push_back((*it).i);
		it++;
	}
	return mp.size()>=k;
}
char ans[N];
signed main()
{
	cin>>n>>k;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=n;i++)
		cin>>b[i];
	int cnt1=0,cnt2=0,d=0;
	for(int i=1;i<=n;i++)
	{
		if(a[i]<=b[i])
			cnt1++;	
	} 
	if(cnt1<k)
	{
		k=n-k;
		d=1;
		cnt1=0;
		for(int i=1;i<=n;i++)
			swap(a[i],b[i]),cnt1+=(a[i]<=b[i]);
	}
	k=cnt1-k;
	for(int i=1;i<=n;i++)
	{
		if(a[i]>b[i])
			swap(a[i],b[i]);
		else
			op[i]=1;
	}
	int l=-1,r=1e14+1;
	while(l+1<r)
	{
		int mid=(l+r)>>1;
		if(check(mid))
			r=mid;
		else
			l=mid;
	}
	check(r);
	cout<<r<<endl;
	for(int i=1;i<=n;i++) 
		ans[i]=op[i]^1;
    while(mp.size()>k) mp.pop_back();
    for(int i=0;i<k;i++)
    	ans[mp[i]]=1;
    for(int i=1;i<=n;i++) 
    {
    	if((ans[i]^d))
    		cout<<"B";
    	else
    		cout<<"A";
	}
}
```
