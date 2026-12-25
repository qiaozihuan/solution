我们考虑优先把上层的节点查询，查询时尽量覆盖越多下层节点越好，~至于为什么这样是对的我不会证，反正交上去过了~。

那么考虑手模一下小样例可以得到下图，$k=4$，其中相同且相邻的节点属于同一次查询。

![](https://cdn.luogu.com.cn/upload/image_hosting/u261rwz4.webp)

考虑构造查询，从上到下枚举每个节点，如果已经标记了就跳过，否则假如是边界上的就一定只有一边往外延伸，否则一定要和另一个相同长度的节点合并。延伸一定可以延伸到叶节点。然后将区间提出来，并把所有节点标记。

假设某次查询查到了标记区间，那么将所有节点提出来后二分即可确定。

然后发现所有查询包含的节点个数必须单调不减，因为节点个数越多二分次数越多，这样才能保证最优。~但是直接按上面构造每次查询直接查也可以~。

然后注意区间 $[1,2^k]$，由于他的节点个数最少，所以假如所有区间都不是的话就返回它，这样一定最优。

:::success[$\texttt{code}$]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=20;
int query(int,int);
int l[1<<N],r[1<<N];
bool vis[1<<N];
int kk;
void build(int v,int tl,int tr,int d)
{
	l[v]=tl,r[v]=tr,vis[v]=0;
	if(tl==tr) return;
	int tm=(tl+tr)>>1;
	build(v<<1,tl,tm,d-1);
	build(v<<1|1,tm+1,tr,d-1);
}
void tag(int v,int tl,int tr,int l,int r)
{
	if(l>r) return;
	if(tl==l&&tr==r) return (void)(vis[v]=1);
	int tm=(tl+tr)>>1;
	tag(v<<1,tl,tm,l,min(tm,r));
	tag(v<<1|1,tm+1,tr,max(tm+1,l),r);
}
int V[1<<N],ed=0;
void find(int v,int tl,int tr,int l,int r)
{
	if(l>r) return;
	if(tl==l&&tr==r) return (void)(V[++ed]=v);
	int tm=(tl+tr)>>1;
	find(v<<1,tl,tm,l,min(tm,r));
	find(v<<1|1,tm+1,tr,max(tm+1,l),r);
}
pair<int,int> ask(int tl,int tr)
{
	ed=0,find(1,1,1<<kk,tl,tr);
	int il=1,ir=ed;
	while(il<ir)
	{
		int im=(il+ir)>>1;
		if(query(l[V[il]],r[V[im]])) ir=im;
		else il=im+1;
	}
	return {l[V[il]],r[V[il]]};
}
bool cmp(pair<int,int> l,pair<int,int> r)
{
	return l.second-l.first>r.second-r.first; 
}
pair<int,int> solve(int k)
{
	kk=k,build(1,1,1<<k,k); vector<pair<int,int>> V;
	for(int i=k-1;i>=0;i--)
		for(int j=0;j<(1<<(k-i));j++)
			if(vis[(1<<(k-i))+j]) continue;
			else if(j==0) 
			{
				V.push_back({1,(1<<(i+1))-1});
				tag(1,1,1<<k,1,(1<<(i+1))-1);
			}
			else if(j+1==(1<<(k-i)))
			{
				V.push_back({(1<<k)-(1<<(i+1))+2,1<<k});
				tag(1,1,1<<k,(1<<k)-(1<<(i+1))+2,1<<k);
			}
			else
			{
				V.push_back({(j-1)*(1<<i)+2,(j+3)*(1<<i)-1});
				tag(1,1,1<<k,(j-1)*(1<<i)+2,(j+3)*(1<<i)-1);
			}
	sort(V.begin(),V.end());
	for(auto [l,r]:V) if(query(l,r)) return ask(l,r);
	return {1,1<<k};
}
/*
g++ grader.cpp answer.cpp -o answer -O2
answer.exe 
4
4 3 4
4 1 16
4 1 1
4 2 2
*/
```
:::
