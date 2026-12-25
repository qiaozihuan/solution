求最长路需要在原图上拓扑排序，由于规定了 $u<v$，因此只需要从小到大枚举点并求解 dp 值即可。

对于黑点 $b$，我们可以将前面的白点 $w$ 按照 dp 值从大到小排序，使用 `in` 操作二分出 dp 值最大的，可以转移到 $w$ 的白点，这是容易的。

但是白点没有这么好做，我们只能通过黑点去更新多个白点，考虑按 $B$ 个白点分一块来更新。

发现有一个分治的做法，就是如果区间内已经没有 $w$ 可以被 $b$ 到达了，那么就直接返回，否则将区间分成两半继续递归。这样更新的时间复杂度是 $O(out_b\log n)$，$out$ 是出度，可以较快求出可以更新的点。

观察到将这一块前面的所有黑点按照 dp 值从大到小排序。那么再按照上述做法去更新，每个白点最多被更新一次，其他更新都是无用的。

这样就可以在 $\frac{n^2}{B}+\frac{n}{B}B\log n$ 次询问内完成更新。

对于块内的点，直接暴力更新可以做到 $B^2\frac{n}{B}$。

取 $B=\sqrt n$ 可以做到 $n\sqrt n+n\log n$ 次询问。

```cpp
#include<bits/stdc++.h>
#define N 505
using namespace std;
int n,cnt,B,L[N],R[N],f[N],g[N];
char c[N];
vector<int>ask;
bool cmp(int x,int y){return f[x]>f[y];}
void update(int x,int y)
{
	if(f[x]+1>f[y]) f[y]=f[x]+1,g[y]=x;
	return;
}
bool query(string id,int k,vector<int>ask)
{
	bool a[N];
	int res;
	for(int i=1;i<=n;i++) a[i]=0;
	for(int now:ask) a[now]=1;
	cout<<id<<" "<<k<<" ";
	for(int i=1;i<=n;i++) cout<<a[i];
	cout<<endl;
	cin>>res;
	return res;
}
void dfs(int k,vector<int>ask)//通过 dfs 找到可以更新的位置，均摊 n^2/B+nlogn
{
	if(!query("out",k,ask)) return;
	if(ask.size()==0) return;
	if(ask.size()==1) {update(k,ask[0]);return;}
	int len=ask.size();
	vector<int>ylc,cx;
	for(int i=0;i<(len+1)/2;i++) ylc.push_back(ask[i]);
	for(int i=(len+1)/2;i<len;i++) cx.push_back(ask[i]);
	dfs(k,ylc),dfs(k,cx);
	return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>c[i];
	B=sqrt(n),cnt=1;
	int tot=0;
	L[1]=1;
	for(int i=1;i<=n;i++)//B个白点一块 
	{
		if(c[i]=='0') tot++;
		if(tot==B)
		{
			R[cnt]=i;
			cnt++;
			L[cnt]=i+1;
			tot=0;
		}
	}
	R[cnt]=n;
//	for(int i=1;i<=cnt;i++) cout<<L[i]<<" "<<R[i]<<endl;
	for(int i=1;i<=cnt;i++)
	{
		vector<int>v;
		for(int j=1;j<=R[i-1];j++) if(c[j]=='1') v.push_back(j);
		sort(v.begin(),v.end(),cmp);
		for(int now:v)//使用 L[i] 之前的黑点，去更新 [L,R] 的白点 
		{
			ask.clear();
			for(int j=L[i];j<=R[i];j++) if(c[j]=='0'&&f[now]+1>f[j]) ask.push_back(j);//找到可以更新的白点 
			dfs(now,ask);
		}
		for(int now=L[i];now<=R[i];now++)
		{
			if(c[now]=='1')//用前面的白点去更新所有黑点的 dp 值
			{
				v.clear();
				for(int j=1;j<now;j++) if(c[j]=='0') v.push_back(j);
				sort(v.begin(),v.end(),cmp);
				int l=0,r=v.size(),mid,res=-1;
				while(l<r)
				{
					mid=l+r>>1;
					vector<int>tmp;
					for(int j=0;j<=mid;j++) tmp.push_back(v[j]);
					if(query("in",now,tmp)) r=res=mid;
					else l=mid+1;
				}
				if(res!=-1) update(v[res],now);
			}
			else
			{
				for(int j=L[i];j<now;j++) if(c[j]=='1'&&query("out",j,{now})) update(j,now);
				//用 [L,R] 的黑点去更新 [L,R] 的白点
			}
		}
	}
	int now=max_element(f+1,f+n+1)-f;
	cout<<"! "<<f[now]+1<<" ";
	vector<int>v;
	while(now)
	{
		v.push_back(now);
		now=g[now];
	}
	reverse(v.begin(),v.end());
	for(int now:v) cout<<now<<" ";
	cout<<endl;
	return 0;
}
```
