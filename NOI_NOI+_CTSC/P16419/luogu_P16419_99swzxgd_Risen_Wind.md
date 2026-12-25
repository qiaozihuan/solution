本文章将同步发表于[博客园](https://www.cnblogs.com/cwxcplh/p/22406543)。

[题面](https://www.luogu.com.cn/problem/P16419)

观察性质题。

首先我们会想到若 $a_i+a_j>k$，那么 $i,j$ 的相对位置不变。

那我们考虑什么时候 $a_i+a_j>k$。

有一种经典想法是以 $\lfloor\frac{k}{2}\rfloor$ 为界线来分类讨论，我们来试试：

1. 若 $a_i,a_j\le\lfloor\frac{k}{2}\rfloor$，此时 $a_i+a_j\le k$。

2. 若 $a_i,a_j>\lfloor\frac{k}{2}\rfloor$，此时 $a_i+a_j>k$。

我们将大于 $\lfloor\frac{k}{2}\rfloor$ 的叫做重元素，小于等于 $\lfloor\frac{k}{2}\rfloor$ 的叫做轻元素，那么我们就会得到：

1. 所有的重元素之间的相对顺序不变。

2. 重元素之间的轻元素可以随意换位置。

现在的问题就是这个轻元素的活动范围到底有多大。

显然每个轻元素的活动范围可以求出来，那这些活动范围有什么用呢？此时我们来观察性质：

- 性质一：若 $a_i=a_j$，则 $i$ 的活动范围与 $j$ 的活动范围要么相同，要么不交。

- 性质二：若 $a_i\not=a_j$，那么 $i$ 的活动范围与 $j$ 的活动范围要么是包含关系，要么不交。

- 性质三：若 $a_i<a_j$，那么 $i$ 的活动范围要么包含 $j$ 的活动范围，要么与 $j$ 的活动范围不交。

上面的性质比较显然，读者可以自证。

因此我们就得到了一个做法：将所有数从大到小排序，然后尝试将当前数插入进去：如果当前数是重元素，那么直接插入到相应位置；如果是轻元素，那么将活动范围一致的相同数全部合并在一起并插入到范围里。第三条性质告诉我们我们不需要考虑前面的元素可能在区间内可能不在的情况，于是这个问题就很简单了。

代码：

```cpp
const int N=3e5+6;
struct BIT1{
	int len,tr[N];
	#define lowbit(x) (x&-x)
	void init(int x)
	{
		len=x;
	}
	void update(int x,int y)
	{
		for(int i=x;i;i-=lowbit(i))
		{
			tr[i]=max(tr[i],y);
		}
	}
	int query(int x)
	{
		if(!x)
		{
			return 0;
		}
		int ans=0;
		for(int i=x;i<=len;i+=lowbit(i))
		{
			ans=max(ans,tr[i]);
		}
		return ans;
	}
}tr1;
struct BIT2{
	int len,tr[N];
	#define lowbit(x) (x&-x)
	void init(int x)
	{
		len=x;
		for(int i=1;i<=len;i++)
		{
			tr[i]=1e18;
		}
	}
	void update(int x,int y)
	{
		for(int i=x;i;i-=lowbit(i))
		{
			tr[i]=min(tr[i],y);
		}
	}
	int query(int x)
	{
		if(!x)
		{
			return 1e18;
		}
		int ans=1e18;
		for(int i=x;i<=len;i+=lowbit(i))
		{
			ans=min(ans,tr[i]);
		}
		return ans;
	}
}tr2;
struct BIT{
	int len,tr[N];
	#define lowbit(x) (x&-x)
	void init(int x)
	{
		len=x;
	}
	void update(int x,int y)
	{
		for(int i=x;i<=len;i+=lowbit(i))
		{
			tr[i]+=y;
		}
	}
	int query(int x)
	{
		int ans=0;
		for(int i=x;i;i-=lowbit(i))
		{
			ans+=tr[i];
		}
		return ans;
	}
}tr;
const int mod=1e9+7;
int n,k,a[N],L[N],R[N],fac[N],inv[N];
vector<int>v,id[N];
vector<pair<int,int>>vv[N];
int qpow(int x,int y)
{
	int z=1;
	while(y)
	{
		if(y&1)
		{
			z=z*x%mod;
		}
		x=x*x%mod;
		y>>=1;
	}
	return z;
}
int C(int x,int y)
{
	return fac[x]*inv[y]%mod*inv[x-y]%mod;
}
signed main()
{
	n=read(),k=read();
	read(a+1,a+n+1);
	fac[0]=1;
	for(int i=1;i<=n;i++)
	{
		fac[i]=fac[i-1]*i%mod;
	}
	inv[n]=qpow(fac[n],mod-2);
	for(int i=n-1;i>=0;i--)
	{
		inv[i]=inv[i+1]*(i+1)%mod;
	}
	a[0]=a[n+1]=1e18;
	for(int i=0;i<=n+1;i++)
	{
		v.push_back(a[i]);
	}
	sort(v.begin(),v.end());
	v.erase(unique(v.begin(),v.end()),v.end());
	tr1.init(v.size());
	tr1.update(v.size(),0);
	for(int i=1;i<=n;i++)
	{
		if(a[i]>k/2)
		{
			int it=lower_bound(v.begin(),v.end(),a[i])-v.begin()+1;
			tr1.update(it,i);
		}
		else
		{
			int it=upper_bound(v.begin(),v.end(),k-a[i])-v.begin()+1;
			L[i]=tr1.query(it);
		}
	}
	tr2.init(v.size());
	tr2.update(v.size(),n+1);
	for(int i=n;i>=1;i--)
	{
		if(a[i]>k/2)
		{
			int it=lower_bound(v.begin(),v.end(),a[i])-v.begin()+1;
			tr2.update(it,i);
		}
		else
		{
			int it=upper_bound(v.begin(),v.end(),k-a[i])-v.begin()+1;
			R[i]=tr2.query(it);
		}
	}
	for(int i=1;i<=n;i++)
	{
		int it=lower_bound(v.begin(),v.end(),a[i])-v.begin()+1;
		id[it].push_back(i);
		vv[it].push_back(make_pair(L[i],R[i]));
	}
	int len=v.size();
	tr.init(n+1);
	tr.update(n+1,1);
	int ans=1;
	for(int i=len-2;i>=0;i--)
	{
		if(v[i]>k/2)
		{
			for(auto j:id[i+1])
			{
				tr.update(j,1);
			}
		}
		else
		{
			map<pair<int,int>,int>cnt;
			for(auto j:vv[i+1])
			{
				cnt[j]++;
			}
			for(auto j:vv[i+1])
			{
				if(!cnt[j])
				{
					continue;
				}
				int num=tr.query(j.second)-tr.query(j.first)-1;
				ans=ans*C(num+cnt[j],cnt[j])%mod;
				tr.update(j.second,cnt[j]);
				cnt[j]=0;
			}
		}
	}
	write(ans);
	return 0;
}
```
