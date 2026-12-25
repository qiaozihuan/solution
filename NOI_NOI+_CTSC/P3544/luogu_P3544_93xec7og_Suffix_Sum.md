原题翻译不太严谨，$p_i$ 原意指警察人数，所以只能降到非负整数。

显然每一个联通块之间完全独立，所以我们不妨只讨论一个联通块的情况。

先把联通块的任一生成树拿出来，任选一点当根，设根最后的权值为 $x$，那么根据树边的关系我们会发现任意点 $u$ 都可以表示成 $x+a_u$ 或 $-x+a_u$。

我们再考虑其他树边，如果一个树边同时连接 $x$ 正负号相同的两点，我们直接可以解出 $x$ 的大小，直接再遍历一遍整个联通块看能否满足条件，其余边需要判断是否能满足边的条件，最后每一个点 $u$ 都有点值 $x+a_u$ 或 $-x+a_u$，那么每一个点对应的限制即为 $0 \le x+a_u \le p_u$ 或 $0 \le -x+a_u \le p_u$，我们可以解出 $x$ 的一个上界下界，因为答案是一个一次函数，所以在 $x$ 取最值时答案也取最值，对每一个联通块计算答案取和即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int p[500005];
vector<pair<int,int> >adj[500005];
int vis[500005];//1:x+a 2:-x+a
int a[500005];
int ans[500005][2];
long long anss[2];
int flag=0;
long long ans1=0,ans2=0;
void dfss(int x,int fl)
{
	if(ans[x][fl]>p[x])
	{
		flag=-1;
		return;
	}
	if(ans[x][fl]<0)
	{
		flag=-1;
		return;
	}
	anss[fl]+=p[x]-ans[x][fl];
	//cout<<"~~"<<x<<" "<<fl<<" "<<anss[fl]<<endl;
	for(auto xx:adj[x])
	{
		if(ans[xx.first][fl]!=0x3f3f3f3f)
		{
			if(ans[xx.first][fl]!=xx.second-ans[x][fl])
			{
				flag=-1;
				//cout<<"~~"<<endl;
				return;
			}
		}
		else
		{
			ans[xx.first][fl]=xx.second-ans[x][fl];
			dfss(xx.first,fl);
			if(flag==-1)
				return;
		}
	}
}
int ll,rr;
void dfs(int x,int key)
{
	if(vis[x]==1)//0<=x+a<=p[x]
	{
		rr=min(rr,p[x]-a[x]);
		ll=max(ll,-a[x]);
	}
	else//0<=-x+a<=p[x]
	{
		ll=max(ll,a[x]-p[x]);
		rr=min(rr,a[x]);
	}
	//cout<<"::"<<x<<" "<<vis[x]<<" "<<a[x]<<endl;
	for(auto xx:adj[x])
	{
		if(vis[xx.first]!=0)
		{
			if(vis[xx.first]==vis[x])
			{
				if(flag==-1)
					return;
				if(flag==1)
					continue;
				flag=1;
				//cout<<"!!"<<key<<endl;
				//cout<<"!!"<<(xx.second-a[x]-a[xx.first])<<endl;
				if((xx.second-a[x]-a[xx.first])%2!=0)
				{
					//cout<<"~~"<<endl;
					flag=-1;
					//cout<<"!!"<<flag<<endl;
					return;
				}
				if(vis[x]==1)
					ans[key][0]=(xx.second-a[x]-a[xx.first])/2;
				else
					ans[key][0]=(xx.second-a[x]-a[xx.first])/-2;
				dfss(key,0);
				ans1+=anss[0];
				ans2+=anss[0];
				if(flag==-1)
					return;
			}
			else
				if(a[xx.first]!=xx.second-a[x])
				{
					//cout<<"^"<<endl;
					flag=-1;
					return;
				}
		}
		else
		{
			vis[xx.first]=3-vis[x];
			a[xx.first]=xx.second-a[x];
			dfs(xx.first,key);
		}
		if(flag==-1)
			return;
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	memset(ans,0x3f,sizeof(ans));
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>p[i];
	int s,t,w;
	for(int i=1;i<=m;i++)
	{
		cin>>s>>t>>w;
		adj[s].push_back(make_pair(t,w));
		adj[t].push_back(make_pair(s,w));
	}
	for(int i=1;i<=n;i++)
	{
		if(vis[i]==0)
		{
			//cout<<"!!"<<i<<endl;
			vis[i]=1;
			a[i]=0;
			anss[0]=0;
			anss[1]=0;
			ll=-0x3f3f3f3f;
			rr=0x3f3f3f3f;
			flag=0;
			dfs(i,i);
			//cout<<"^^"<<flag<<endl;
			//cout<<ll<<" "<<rr<<endl;
			if(flag==-1)
			{
				cout<<"NIE"<<endl;
				//cout<<"!!"<<endl;
				return 0;
			}
			if(flag==1)
				continue;	
			if(ll>rr)
			{
				cout<<"NIE"<<endl;
				return 0;
			}
			ans[i][0]=ll;
			dfss(i,0);
			ans[i][1]=rr;
			dfss(i,1);
			if(flag==-1)
			{
				cout<<"NIE"<<endl;
				return 0;
			}
			ans1+=min(anss[0],anss[1]);
			ans2+=max(anss[0],anss[1]);
		//	cout<<ans1<<" "<<ans2<<endl;
			
		}
	}
	cout<<ans1<<" "<<ans2<<endl;
	return 0;
}
```
