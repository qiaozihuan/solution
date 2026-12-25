## 前置

图论建模

## 思路

1. 因为 $|a_x-a_y|=k$ 才能操作，所以只有 $a_x \equiv a_y \pmod k$ 的点才有可能相互转化，所以将点按对 $k$ 去模分类。对于同一类的点，我们发现只有相对大小有用，就从小到大重新编号和排列，问题等价为原问题 $k=1$ 的情况。

2. 我们思考什么时候 $l\le s\le r,[l,r]$ 区间内的点都可以变成 $s$ 。我们可以发现在 $\forall x\in(l,s)$ 都至少要向 $[l,x-1]$ 有一条连边。你可能会疑惑为什么不是 $x$ 必须向 $x-1$ 连边，明明只有差 $1$ 的时候才能转移。事实上，在添加 $x$ 之前，   $[l,x-1]$ 都可以被全部改成  $[l,x-1]$ 中的任意值，只需要全部改成 $x-1$ 就能转移了（可以理解为变成一个大的点了）。同理，有 $\forall x\in(s,r)$ 都至少向 $(x,r]$ 有一条连边。完了吗？ 没有，我们发现左边所有数都可以变成 $s-1$ ,右边的所有数都可以变成 $s+1$ ,但是 $s$ 不一定可以连到左边或右边，所以我们还有看 $s$ 与左右两边的连通关系。

3. 我们可以先对每个点预处理出，左边有连边的最大的点 $l_i$ ，右边有连边的最小的点 $r_i$ 。对于第一个条件可以预处理，从左向右扫新加入一个点就判断，看它是否与前面有连边，否则就只能拓展到自己， $O(n)$ 算出 $lp_i$ ，同理处理出 $rp_i$ 。最后一条限制就可以快速判断了比较 $l$ 与 $lp_i$ 以及 $r$ 与 $rp_i$ 的大小关系即可。

4. 但是还有一种情况考虑漏了，如果 $s$ 只有左边有连边，但是左边与右边有连边，岂不是可以将整个左边染成 $s$ 后再染右边，所以我们还得处理这种情况。对每个 $s$ 去判断是非常不优的，所以可以对每条边判断对那些 $s$ 有贡献，有贡献当且仅当  $lp_i\le u<s<v\le rp_i $ ,我们还可以预处理，考虑左边，对每个点 $i$ 存最大的 $s$ 使 $lp_i\le i$ ，右边同理，就可以快速求出 $s$ 的区间，用差分 $O(1)$ 修改即可。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=6e5+10;
int n,m,k,l[N],r[N],lp[N],rp[N],pr[N],nx[N],ans[N],pos[N],bj[N];
vector<int> ve[N];
void solve(int ys)
{
	int zs=(n/k)+(n%k>=ys);
	lp[1]=1,rp[zs]=zs,pr[0]=0,nx[zs+1]=zs+1;//初始化,对边界要特殊处理
	for(int i=1;i<=zs;i++)pos[ys+(i-1)*k]=i,bj[i]=0;
	for(int i=1;i<=zs;i++)
	{
		int u=ys+(i-1)*k;
		l[i]=0,r[i]=n+2;
		for(int v:ve[u])
		{
			int j=pos[v];
			//cout<<u<<" "<<v<<" "<<i<<" "<<j<<'\n'; 
			l[i]=max(l[i],j);
			r[j]=min(r[j],i);
		}
	} 
	//for(int i=1;i<=zs;i++)cout<<i<<" "<<l[i]<<" "<<r[i]<<'\n';
	for(int i=2;i<=zs;i++)
	{
		lp[i]=lp[i-1];
		if(l[i-1]<lp[i])lp[i]=i-1;
	} 
	for(int i=zs-1;i>=1;i--)
	{
		rp[i]=rp[i+1];
		if(r[i+1]>rp[i])rp[i]=i+1;
	} 
	//for(int i=1;i<=zs;i++)cout<<lp[i]<<" "<<rp[i]<<'\n';
	for(int i=1;i<=zs;i++)
	{
		pr[i]=pr[i-1];
		while(lp[pr[i]+1]<=i&&pr[i]+1<=zs)pr[i]++;
	} 
	for(int i=zs;i>=1;i--)
	{
		nx[i]=nx[i+1];
		while(rp[nx[i]-1]>=i&&nx[i]-1>=1)nx[i]--;
	}
	//for(int i=1;i<=zs;i++)cout<<pr[i]<<" "<<nx[i]<<'\n';
	for(int i=1;i<=zs;i++)
	{
		int u=ys+(i-1)*k;
		for(int v:ve[u])
		{
			int j=pos[v];
			int kt=max(j+1,nx[i]),jw=min(i-1,pr[j]);
			//cout<<kt<<" "<<jw<<'\n';
			if(kt<=jw)bj[kt]++,bj[jw+1]--;
		}
	} 
	for(int i=1;i<=zs;i++)bj[i]+=bj[i-1];
	for(int i=1;i<=zs;i++)
	{
		int s=ys+(i-1)*k;
		if(lp[i]>l[i]&&rp[i]<r[i])lp[i]=rp[i]=i;
		else if(!bj[i])
			{
				if(lp[i]>l[i])lp[i]=i;
				else if(rp[i]<r[i])rp[i]=i;
		 	} 
		ans[s]=rp[i]-lp[i]+1;
	}
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++)
	{
		int u,v;cin>>u>>v;
		if(u<v)swap(u,v);//保证u大于v
		if(u%k==v%k)ve[u].push_back(v); 
	}
	for(int i=1;i<=k;i++)solve(i);
	for(int i=1;i<=n;i++)cout<<ans[i]<<" "; 
	return 0; 
} 
```
