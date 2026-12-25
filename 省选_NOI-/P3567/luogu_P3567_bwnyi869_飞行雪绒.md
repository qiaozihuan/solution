数据范围简直就像为分块量身定做的，而且分块好想又好写，为什么不写呢。

由于摩尔投票法具有结合律，可将区间合并，若区间存在绝对众数，其必为摩尔投票后的候选人。

考虑记录每个数的所有出现下标，对每个块预处理出摩尔投票的候选人与其票数。询问时整块直接合并预处理的状态，每个散块元素作为单票合并，对合并出的最终候选人进行二分校验其出现次数是否严格过半。

时间复杂度 $O(N + M \sqrt N + M \log N)$，空间复杂度 $O(N)$。

需要略微卡常。

### 代码实现
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,m,a[N];
int num,siz;
int blk[N],L[N],R[N];
void init()
{
	siz=sqrt(n);
	siz=min(siz,250);
	num=(n-1)/siz+1;
	for(int i=1;i<=num;i++)
	{
		L[i]=(i-1)*siz+1;
		R[i]=min(i*siz,n);
		for(int j=L[i];j<=R[i];j++)
			blk[j]=i;
	}
}
struct node
{int v,s;}res[N];
node merge(node a,node b)
{return (a.v==b.v)?(node{a.v,a.s+b.s}):(node{(a.s>b.s?a.v:b.v),abs(a.s-b.s)});}
vector<int>p[N];
int count(int l,int r,int x)
{return upper_bound(p[x].begin(),p[x].end(),r)-lower_bound(p[x].begin(),p[x].end(),l);}
int query(int l,int r)
{
	node ans={0,0};
	if(blk[l]==blk[r])
		for(int i=l;i<=r;i++)
			ans=merge(ans,{a[i],1});
	else
	{
		for(int i=l;i<=R[blk[l]];i++)
			ans=merge(ans,{a[i],1});
		for(int i=blk[l]+1;i<=blk[r]-1;i++)
			ans=merge(ans,res[i]);
		for(int i=L[blk[r]];i<=r;i++)
			ans=merge(ans,{a[i],1});
	}
	if(count(l,r,ans.v)>(r-l+1)/2)
		return ans.v;
	return 0;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i],
		p[a[i]].push_back(i);
	init();
	for(int i=1;i<=num;i++)
		for(int j=L[i];j<=R[i];j++)
			res[i]=merge(res[i],{a[j],1});
	for(int l,r;m;m--)
		cin>>l>>r,
		cout<<query(l,r)<<'\n';
	return 0;
}
```
