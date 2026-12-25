可以直接将点挂在线段树上，间接进行线段树优化建图，建图后，对每个点进行 bfs，进行 0/1 染色，从线段树上找到能走的边，最后再判断同一种颜色有没有边。

为了复杂度对，在算法的前一部分我们维护区间右端点最大值，防止走向废区间，走到一个点后就删掉它。就做到每个点最多贡献 $O(\log n)$ 的复杂度了。

判断同一种颜色有没有边可以直接用 set 之类的简单实现。

:::info[Code]
```
#include<bits/stdc++.h>
#define ll long long
#define MOD 1000000007
using namespace std;
const int N=2e6+2;
int n,bel[N],col[N];
int mx[N*4][2],l[N],r[N];
vector<pair<int,int>>vec[2];
void ins(int x,int y,bool fl,int s=1,int t=n*2,int p=1)
{
	if(s==t)return void(mx[p][fl]=y);
	int m=(s+t)/2;
	if(x<=m)ins(x,y,fl,s,m,p*2);
	else ins(x,y,fl,m+1,t,p*2+1);
	mx[p][fl]=max(mx[p*2][fl],mx[p*2+1][fl]);
}
int get(int l,int r,int x,bool fl,int s=1,int t=n*2,int p=1)
{
	if(l<=s&&t<=r)
	{
		if(s==t)return mx[p][fl]>=x?bel[s]:-1;
		int m=(s+t)/2;
		if(mx[p*2][fl]>=x)return get(l,r,x,fl,s,m,p*2);
		if(mx[p*2+1][fl]>=x)return get(l,r,x,fl,m+1,t,p*2+1);
		return -1;
	}
	int m=(s+t)/2,res=-1;
	if(l<=m&&mx[p*2][fl]>=x)res=get(l,r,x,fl,s,m,p*2);
	if(m<r&&res==-1&&mx[p*2+1][fl]>=x)res=get(l,r,x,fl,m+1,t,p*2+1);
	return res;
}
void del(int x){ins(l[x],0,0);ins(r[x],0,1);}
int inv(int x){return 2*n-x+1;}
void mul(int &x){x+=x;if(x>=MOD)x-=MOD;}
signed main()
{
	ios::sync_with_stdio(false);cin.tie(),cout.tie();
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>l[i]>>r[i];
		ins(l[i],r[i],0),ins(r[i],inv(l[i]),1);
		bel[l[i]]=bel[r[i]]=i;col[i]=-1;
	}
	int ans=1;
	for(int i=1;i<=n;i++)
	if(col[i]==-1)
	{
		queue<int>q;q.push(i);col[i]=0;
		del(i);mul(ans);
		while(!q.empty())
		{
			int x=q.front();q.pop();
			while(1)
			{
				int p=get(l[x],r[x],r[x],0);
				if(p==-1)break;col[p]=!col[x];del(p);q.push(p);
			}
			while(1)
			{
				int p=get(l[x],r[x],inv(l[x]),1);
				if(p==-1)break;col[p]=!col[x];del(p);q.push(p);
			}
		}
	}
	for(int i=1;i<=n;i++)vec[col[i]].emplace_back(l[i],r[i]);
	for(int c:{0,1})
	{
		sort(vec[c].begin(),vec[c].end());
		set<int>st;
		for(auto [l,r]:vec[c])
		{
			st.insert(r);
			if(*st.lower_bound(l)<r)ans=0;
		}
	}
	cout<<ans<<'\n';
}
```
:::
