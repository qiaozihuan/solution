## 分析

沿用扫描线思想。假设我们已经知道哪些边是入边，哪些是出边（即扫到哪些边代表进入多边形内部，哪些是出多边形的，这里的边只平行于 $y$ 轴的边），那么给入边所在 $y$ 坐标范围加一，给出边的 $y$ 轴减一，每次修改完查询一次全局最大值即可。因为多边形最多的嵌套次数等于你最多能进入多边形几次。

那么如何求出哪些是入边哪些是出边？题目按照逆时针给出顶点，第一条边一定是入边，由此所有给出顶点与它方向相同的边都是入边，所有不同的都是出边。也就是编号小的顶点在大的的上面就是入边，否则是出边。

需要离散化。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define y1 yyyyyyyyyyyyyyyyy11111111111111
#define y2 yyyyyyyyyyyyyyyyy22222222222222
int n;
struct line
{
	int x,y1,y2,o;
	bool operator<(const line &b)const
	{
		if(x!=b.x) return x<b.x;
		return min(y1,y2)<min(b.y1,b.y2);
	}
}ln[200010];
int t[800010];
set<int> st;
map<int,int> mp;
int cnt=0,lcnt=0;
int lz[800010];
void upd(int l,int r,int c,int u=1,int v=cnt,int p=1)
{
	if(l<=u&&v<=r)
	{
		t[p]+=c;
		lz[p]+=c;
		return;
	}
	int m=u+v>>1;
	if(lz[p])
	{
		lz[p<<1]+=lz[p];
		lz[p<<1|1]+=lz[p];
		t[p<<1]+=lz[p];
		t[p<<1|1]+=lz[p];
		lz[p]=0;
	}
	if(l<=m) upd(l,r,c,u,m,p<<1);
	if(r>m) upd(l,r,c,m+1,v,p<<1|1);
	t[p]=max(t[p<<1],t[p<<1|1]);
}
struct polygon
{
	int k;
	vector<int> a;
	vector<line> l;
	void build()
	{
		l.push_back({a[0],a[k-1],a[1],0});
		for(int i=2;i<k;i+=2) l.push_back({a[i],a[i-1],a[i+1],0});
		for(int i=0;i<l.size();i++)
		{
			st.insert(l[i].y1),st.insert(l[i].y2);
			if(l[i].y1>l[i].y2) swap(l[i].y1,l[i].y2),l[i].o=1;
			else l[i].o=-1;
		}
	}
	void check()
	{
		for(int i=0;i<l.size();i++)
		{
			l[i].y1=mp[l[i].y1];
			l[i].y2=mp[l[i].y2];
			ln[++lcnt]=l[i];
		}
	}
}p[40010];
int main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>p[i].k;
		for(int j=1;j<=p[i].k;j++)
		{
			int a;
			cin>>a;
			p[i].a.push_back(a);
		}
		p[i].build();
	}
	for(auto i:st) mp[i]=++cnt;
	int ans=0;
    for(int i=1;i<=n;i++) p[i].check();
    sort(ln+1,ln+lcnt+1);
	for(int i=1;i<=lcnt;i++)
	{
		if(ln[i].o==-1)
		{
			upd(ln[i].y1,ln[i].y2,-1);
			ans=max(ans,t[1]);
		}
		else
		{
			upd(ln[i].y1,ln[i].y2,1);
			ans=max(ans,t[1]);
		}
	}
	cout<<ans;
}
