# solution
答案显然有一个上界是这个树的最大匹配数，我们断言答案永远取得到这个上界。

尝试构造，不妨先求出来每个配对，这个直接自下而上贪心即可。将与某个点 $i$ 配对的点记为 $op_{i}$，若无则 $op_{i}=0$。

进行若干轮操作，每次取一个还未成功的配对的某个端点 $x$，找到等于它的另一个点 $p$，将 $p$ 与 $op_{x}$ 互换，随后将 $op_{p}$ 设为 $x$ 继续。

不过交了几发发现这样会出问题，问题在于有可能某一次换出去的不在配对内的 $p$ 会成为另一个配对需要换进去的东西，但此时它已经不能操作了。

感觉这个东西肯定可以调整，所以我们坚信最初的结论是对的，尝试调整策略。发现这个问题只会出在 $p$ 不是配对点但存在配对点 $k$ 要与 $op_{x}$ 配对。那我们直接不要用这个 $k$ 配对就行了，随便找一个非配对点 $v$ 使得某个配对需要 $v$ 即可。然后将由于总数和配对点的个数都是偶数，所以这个是一直找得到的。而我们的构造从头到尾都不会破坏配对的合法性，也总是两个两个的配对，所以我们的构造是合法的。

时间复杂度与空间复杂度均为 $O(n)$。

# code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000000;
int T,n,a[N],uu,vv,op[N],pqh[N],pos[N];
vector<int> v[N];
queue<int> kk;
queue<pair<int,int>> q;
vector<pair<int,int>> ans;
void dfs(int x,int fa)
{
	for(auto i:v[x])
	{
		if(i==fa)
		{
			continue;
		}
		dfs(i,x);
	}
	if(fa!=0&&!op[x]&&!op[fa])
	{
		op[fa]=x;
		op[x]=fa;
	}
	return;
}
void lam(int x,int y)
{
	ans.push_back(make_pair(x,y));
	pqh[x]=pqh[y]=1;
	pos[a[x]]-=x,pos[a[y]]-=y;
	pos[a[x]]+=y,pos[a[y]]+=x;
	swap(a[x],a[y]);
	return;
}
void zxy(int x)
{
	int pp=pos[a[x]]-x;
	if(op[x]==pp)
	{
		return;
	}
	if(pqh[op[x]]||pqh[pp])
	{
		return;
	}
	lam(op[x],pp);
	if(op[pp])
	{
		zxy(pp);
	}
	else
	{
		int vv=pos[a[pp]]-pp;
		if(!op[vv])
		{
			return;
		}
		while(!kk.empty())
		{
			int i=kk.front();
			kk.pop();
			if(!op[i]&&op[pos[a[i]]-i])
			{
				if(pqh[vv]||pqh[i])
				{
					continue;
				}
				lam(vv,i);	
				zxy(vv);
				break;
			}
		}
	}
	return;
}
void solve()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		pos[i]=0;
	}
	for(int i=1;i<=2*n;i++)
	{
		cin>>a[i];
		v[i].clear();
		op[i]=0;
		pqh[i]=0;
		pos[a[i]]+=i;
	}
	for(int i=1;i<=2*n-1;i++)
	{
		cin>>uu>>vv;
		v[uu].push_back(vv);
		v[vv].push_back(uu);
	}
	dfs(1,0);
	ans.clear();
	while(!q.empty())
	{
		q.pop();
	}
	while(!kk.empty())
	{
		kk.pop();
	}
	for(int i=1;i<=n*2;i++)
	{
		if(!op[i]&&op[pos[a[i]]-i])
		{
			kk.push(i);
		}
	}
	for(int i=1;i<=2*n;i++)
	{
		if(op[i]>i)
		{
			q.push(make_pair(i,op[i]));
		}
	}
	while(!q.empty())
	{
		pair<int,int> now=q.front();
		q.pop();
		int g=now.first;
		zxy(g);
	}
	cout<<ans.size()<<"\n";
	for(auto i:ans)
	{
		cout<<i.first<<" "<<i.second<<"\n";
	}
	return;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
```
