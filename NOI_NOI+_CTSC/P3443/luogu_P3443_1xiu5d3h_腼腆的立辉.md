对于每一个约束链，都要出现在欧拉路径上。

所以一条边的后继如果出现了多个约束则必然无解。

多个边作为一条边的前驱也不行。

所以所有的要求必须是一条独立的链。


把这些链缩成 $u\to v$，开头和结尾保留下来并继承链上的建边关系。得到新图后跑欧拉回路即可。


如果链成了一条环则无解，因为闭合序列要求首边再走一次，但每条边只能用一次。

最终答案要转化成输出整条链。

```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
int n,m;
int u[200005],v[200005];
int ind[100005],outd[100005];
int nxt[200005],pre[200005],vis[200005];
int cnt[100005];
int seen[200005];
int tim;
map<pair<int,int>,int> mp;
vector<pair<int,int>> e[100005];
vector<vector<int>> Link;
vector<int> anss;
int s[1000005];
void dfs(int x)
{
	while(cnt[x]<e[x].size())
	{
		int y=e[x][cnt[x]].first;
		int id=e[x][cnt[x]].second;
		cnt[x]++;
		dfs(y);
		anss.push_back(id);
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		cin>>u[i]>>v[i];
		mp[{u[i],v[i]}]=i;
		outd[u[i]]++;
		ind[v[i]]++;
	}
	for(int i=1;i<=n;i++)
	{
		if(ind[i]!=outd[i])
		{
			cout<<"NIE";
			return 0;
		}
	}
	int t;
	cin>>t;
	while(t--)
	{
		int k;
		cin>>k;
		for(int j=1;j<=k;j++)
		{
			cin>>s[j];
		}
		tim++;
		for(int j=1;j<k;j++)
		{
			if(mp.count({s[j],s[j+1]})==0)
			{
				cout<<"NIE";
				return 0;
			}
			int id1=mp[{s[j],s[j+1]}];
			if(seen[id1]==tim)
			{
				cout<<"NIE";
				return 0;
			}
			seen[id1]=tim;
			if(j+1<k)
			{
				int id2=mp[{s[j+1],s[j+2]}];
				if(nxt[id1] && nxt[id1]!=id2)
				{
					cout<<"NIE";
					return 0;
				}
				if(pre[id2] && pre[id2]!=id1)
				{
					cout<<"NIE";
					return 0;
				}
				nxt[id1]=id2;
				pre[id2]=id1;
			}
		}
	}
	for(int i=1;i<=m;i++)
	{
		if(pre[i]==0)
		{
			vector<int> c;
			int x=i;
			while(x)
			{
				if(vis[x])
				{
					cout<<"NIE";
					return 0;
				}
				vis[x]=1;
				c.push_back(x);
				x=nxt[x];
			}
			Link.push_back(c);
		}
	}
	for(int i=1;i<=m;i++)
	{
		if(vis[i]==0)
		{
			cout<<"NIE";
			return 0;
		}
	}
	for(int id=0;id<Link.size();id++)
	{
		int x=u[Link[id][0]];
		int y=v[Link[id].back()];
		e[x].push_back({y,id});
	}
	dfs(1);
	reverse(anss.begin(),anss.end());
	if(anss.size()!=Link.size())
	{
		cout<<"NIE";
		return 0;
	}
	vector<int> ans;
	ans.push_back(1);
	for(int id:anss)
	{
		for(int x:Link[id])
		{
			ans.push_back(v[x]);
		}
	}
	if(ans.size()!=m+1)
	{
		cout<<"NIE";
		return 0;
	}
	cout<<"TAK\n";
	for(int x:ans)
	{
		cout<<x<<'\n';
	}
	return 0;
}
```
