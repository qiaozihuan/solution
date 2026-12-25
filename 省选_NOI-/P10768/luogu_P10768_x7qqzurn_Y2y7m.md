抽象，打月赛的时候交错代码了，以为做法假了，就扔了打征去了，结果交错代码了。

符合被 UNR 打爆后吃不下午饭但到了下午的时候很饿的我的精神状态。

这题先把所有点分成负点权点集和非负点权点集。

显然连边优先连负的最小的和正的最大的，这样边权最小。我们先建出一颗生成树，这是容易的，只要既有负点权点又有非负点权点，我们就用负点权点中点权最小的和所有非负点权点连边，然后再用非负点权点中点权最大的点连接负点权集中除负点权最小的那个点外的所有点即可，然后跑广搜，先跑负点和非负点之间的连边广搜，在同时跑非负点之间和负点之间的广搜即可。

如果非负点集和负点集中有一个是空的，如果是负点集为空，则选择非负点集中点权最小的点和其余点连边，然后跑广搜。非负点集为空类似。

具体可看实现：

```cpp
#include <bits/stdc++.h>

using namespace std;
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
#define mp make_pair
const int maxn=1e6+10;
int n,m;
pii a[maxn],b[maxn];
int c1,c2;
vector<pii> ans;
int sum;
void print()
{
	for(pii x:ans) cout<<x.fi<<" "<<x.se<<endl;
}
struct node
{
	int i,j,f,w;
	bool operator < (const node &x) const
	{
		return w>x.w;
	}
};
priority_queue<node> q;
void bfs(int rst)
{
	while(!q.empty())
	{
		if(rst==0)
		{
			cout<<sum<<endl;
			print();
			return ;
		}
		node t=q.top();
		q.pop();
		rst--;
		sum+=t.w;
		ans.push_back(mp(a[t.i].se,a[t.j].se));
		if(t.j+1<=c1) q.push({t.i,t.j+1,t.f,a[t.i].fi*a[t.j+1].fi});
		if(t.i+2<=c1&&t.j==t.i+1) q.push({t.i+1,t.j+1,t.f,a[t.i+1].fi*a[t.j+1].fi});
	}
	cout<<sum<<endl;
	print();
}
void sol1()
{
	for(int i=2;i<=n;i++) sum+=a[1].fi*a[i].fi,ans.push_back(mp(a[1].se,a[i].se)); 
	q.push({2,3,0,a[2].fi*a[3].fi});
	bfs(m-(n-1));
}
signed main()
{
	ios::sync_with_stdio(false);
	cin>>n>>m;
	int x;
	for(int i=1;i<=n;i++)
	{
		cin>>x;
		if(x>=0) a[++c1]=mp(x,i);
		else b[++c2]=mp(x,i);
	}
	sort(a+1,a+1+c1,greater<pii>());
	sort(b+1,b+1+c2);
	if(c2==n)
	{
		for(int i=1;i<=n;i++) a[i]=b[n-i+1];
		c1=n;
		sol1();
		return 0;
	}
	if(c1==n)
	{
		reverse(a+1,a+1+n);
		sol1();
		return 0;
	}
	for(int i=1;i<=c1;i++) sum+=b[1].fi*a[i].fi,ans.push_back(mp(b[1].se,a[i].se));
	for(int i=2;i<=c2;i++) sum+=a[1].fi*b[i].fi,ans.push_back(mp(a[1].se,b[i].se));
	int rst=m-(n-1);
	if(rst==0)
	{
		cout<<sum<<endl;
		print();
		return 0;
	}
	q.push({2,2,0,a[2].fi*b[2].fi});
	while(!q.empty())
	{
		if(rst==0)
		{
			cout<<sum<<endl;
			print();
			return 0;
		}
		node t=q.top();
		q.pop();
		if(t.i>c1||t.j>c2) continue;
		rst--;
		sum+=t.w;
		ans.push_back(mp(a[t.i].se,b[t.j].se));
		if(t.j<=c2) q.push({t.i,t.j+1,0,a[t.i].fi*b[t.j+1].fi});
		if(t.j==2&&t.i<c1) q.push({t.i+1,2,0,a[t.i+1].fi*b[2].fi});
	}
	if(rst==0)
	{
		cout<<sum<<endl;
		print();
		return 0;
	}
	reverse(a+1,a+1+c1);
	reverse(b+1,b+1+c2);
	q.push({1,2,0,a[1].fi*a[2].fi});
	q.push({1,2,1,b[1].fi*b[2].fi});
	while(!q.empty())
	{
		if(rst==0)
		{
			cout<<sum<<endl;
			print();
			return 0;
		}
		node t=q.top();
		q.pop();
		if(t.f==0)
		{
			if(t.j>c1) continue;
			sum+=t.w;
			rst--;
			ans.push_back(mp(a[t.i].se,a[t.j].se));
			if(t.j+1<=c1) q.push({t.i,t.j+1,t.f,a[t.i].fi*a[t.j+1].fi});
			if(t.i+2<=c1&&t.j==t.i+1) q.push({t.i+1,t.j+1,t.f,a[t.i+1].fi*a[t.j+1].fi});
		}
		else
		{
			if(t.j>c2) continue;
			sum+=t.w;
			rst--;
			ans.push_back(mp(b[t.i].se,b[t.j].se));
			if(t.j+1<=c2) q.push({t.i,t.j+1,t.f,b[t.i].fi*b[t.j+1].fi});
			if(t.i+2<=c2&&t.j==t.i+1) q.push({t.i+1,t.j+1,t.f,b[t.i+1].fi*b[t.j+1].fi});			
		}
	}
	cout<<sum<<endl;
	print();
	return 0;
}
```
