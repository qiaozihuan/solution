[题目传送门](https://www.luogu.com.cn/problem/P11731)

# 前置知识

[拓展：前缀线性基](https://oi-wiki.org/math/linear-algebra/basis/#%E6%8B%93%E5%B1%95%E5%89%8D%E7%BC%80%E7%BA%BF%E6%80%A7%E5%9F%BA)

# 解法

经典 Trick 多合一。

同 [luogu P11620 [Ynoi Easy Round 2025] TEST_34](https://www.luogu.com.cn/problem/P11620) 考虑维护差分序列的线性基。因 $n,q$ 数据范围较小不妨考虑暴力进行操作 $1,2$，执行完操作后更新差分数组。

乍一看每次都更新差分数组的复杂度很假，但是由 [luogu P4690 [Ynoi2016] 镜中的昆虫](https://www.luogu.com.cn/problem/P4690) 可知此时区间推平次数为 $O(n+q)$，即差分数组最多修改 $O(n+q)$ 次。这样就保证了正确的复杂度。

对于线性基的删除操作，硬套线段树分治可能会有点卡常，写个可删线性基即可。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
#define ull unsigned long long
#define sort stable_sort 
#define endl '\n'
int op[2010],st[2010],m;
bitset<2010>a[2010],d[2010],s;
vector<pair<bitset<2010>,int> >e[2010];
void print(bitset<2010>x)
{
	for(int i=m-1;i>=0;i--)  cout<<x[i];
	cout<<endl;
}
struct Liner_Base
{
	int t[2010];
	bitset<2010>d[2010];
	void insert(bitset<2010>v,int now)
	{
		for(int i=m-1;i>=0;i--)
		{
			if(v[i]==1)
			{
				if(t[i]==0)
				{
					d[i]=v;  t[i]=now;
					break;
				}
				if(now>t[i])
				{
					swap(v,d[i]);  swap(now,t[i]);
				}
				v^=d[i];
			}
		}
	}
	void del(int now)
	{
		for(int i=m-1;i>=0;i--)  if(t[i]==now)  
		{
			d[i].reset();  t[i]=0;
		}
	}
	bitset<2010>query()
	{
		bitset<2010>ans;
		for(int i=m-1;i>=0;i--)  if(ans[i]==0&&t[i]!=0)  ans^=d[i];
		return ans;
	}
}L;

int main()
{
// #define Isaac
#ifdef Isaac
	freopen("in.in","r",stdin);
	freopen("out.out","w",stdout);
#endif
	int n,q,l,r,i,j;
	cin>>n>>m>>q;
	for(i=1;i<=n;i++)
	{
		cin>>a[i];  d[i]=a[i-1]^a[i];
	}
	for(i=1;i<=q;i++)
	{
		cin>>op[i];
		if(op[i]<=2)  cin>>l>>r>>s;
		if(op[i]==1)  for(j=l;j<=r;j++)  a[j]^=s;
		if(op[i]==2)  for(j=l;j<=r;j++)  a[j]=s;
		if(op[i]<=2)  for(j=l;j<=min(r+1,n);j++)
		{
			s=a[j]^a[j-1];
			if(d[j]!=s)
			{
				if(d[j].any()==1)  e[st[j]].push_back(make_pair(d[j],i));
				d[j]=s;  st[j]=i;
			}
		}
	}
	for(i=1;i<=n;i++)  if(d[i].any()==1)  e[st[i]].push_back(make_pair(d[i],q+1));
	for(i=0;i<=q;i++)
	{
		L.del(i);
		for(j=0;j<e[i].size();j++)  L.insert(e[i][j].first,e[i][j].second);
		if(op[i]==3)  print(L.query());
	}
	return 0;
}
```
