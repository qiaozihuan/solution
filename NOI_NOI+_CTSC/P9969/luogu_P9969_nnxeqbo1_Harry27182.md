赛时队友把这题丢给我说他们去写 B，然后我成功成为了战犯。

首先考虑一个朴素的暴力，建出一个类似线段树的结构。然后每次合并两个儿子节点，操作次数为 $n\log n$，大约需要 1e7 次操作，不能通过。

这时候有一个思路，如果一个区间里的东西比较满，就会让它很慢。但是如果区间比较满，那么重复位置的元素比较多，就可以先处理一半然后平移出来，然后合并三个块，但是要合并的块数变成了三个，比较不好实现（并且预计是常数比较大的 $\frac{1}{2}\log n$），我赛时并没有成功实现这个做法，如果它能过或者不能过可以在评论区留言。

另一种想法是考虑平衡复杂度。具体的，我们选取一个比较小的 $B$ ，那么长度为 $B$ 的区间种类为 $2^B$ 也不会很大。我们考虑对于每一种长度为 $B$ 的区间处理出他们是 1 的位中某一位的集合，那么通过平移就可以得到其他位的集合，这部分的操作次数是 $\frac{n}{B}\log n+n$。然后我们现在有 $B2^B$ 个区间，将他们用类似于合并果子的思路合并，操作次数不超过 $n\log {B2^B}$。取 $B=\sqrt {\log n}$，操作次数为 $n\sqrt{\log n}$，可以通过此题。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{int op,x,y;};vector<node>ans;
int siz[1000005],a[500005],n;char s[500005];vector<int>g;vector<int>v[105];
int solve(int l,int r)
{
	if(l==r){ans.emplace_back(node{1,g[l],0});siz[ans.size()]=1;return ans.size();}
	int mid=(l+r)>>1;
	int x=solve(l,mid),y=solve(mid+1,r);
	ans.emplace_back(node{2,x,y});siz[ans.size()]=siz[x]+siz[y];
	return ans.size();
}
int main()
{
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>(s+1);
    for(int i=1;i<=n;i++)a[i]=s[i]-'0';
	int B=5;
	for(int i=1;i<=n;i+=B)
	{
		int now=0;
		for(int j=i;j<i+B;j++)now=(now<<1)+a[j];
		v[now].emplace_back(i);
	}
	priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > >q;
	for(int j=1;j<(1<<B);j++)
	{
		g.clear();int pos=0;
		for(int i=0;i<v[j].size();i++)
		{
			for(int k=B-1;k>=0;k--)if(j&(1<<k)){g.emplace_back(v[j][i]+B-1-k);pos=k;break;}
		}
		if(!g.size())continue;
		int now=solve(0,g.size()-1);q.push(make_pair(siz[now],now));
		for(int k=pos-1;k>=0;k--)if(j&(1<<k))
		{
			ans.emplace_back(node{3,now,pos-k});
			siz[ans.size()]=siz[now];q.push(make_pair(siz[now],ans.size()));
		}
	}
	while(q.size()>1)
	{
		int x=q.top().second;q.pop();int y=q.top().second;q.pop();
		ans.emplace_back(node{2,x,y});
		siz[ans.size()]=siz[x]+siz[y];
		q.push(make_pair(siz[ans.size()],ans.size()));
	}
	cout<<ans.size()<<'\n';
	for(int i=0;i<ans.size();i++)
	{
		if(ans[i].op==1)cout<<ans[i].op<<' '<<ans[i].x<<'\n';
		else cout<<ans[i].op<<' '<<ans[i].x<<' '<<ans[i].y<<'\n';
	}
	return 0;
}
```
