提供一个 $O(n\log n)$ 的做法。考虑暴力，对于每个 $h_i$ 寻找其左边第一个 $j$ 满足 $h_j\le h_i$ 同时寻找其右边第一个 $k$ 满足 $h_k<h_i$。这样令 $h_i$ 在 $j$ 和 $k$ 之间是最小值。考虑每个 $i$ 作为最小值时的贡献，那么在 $i$ 左边到 $j$ 之间枚举一个左端点 $l$，在右边到 $k$ 之间枚举一个 $r$，此时考虑底边为 $l$ 到 $r$ 的矩形有多少种。记矩形高为 $h$。根据题面 $(r-l+1)\times h\ge p$，那么 $h\ge \lceil\frac{p}{r-l+1}\rceil$。由于 $h_i$ 为这个区间中的最小值，那么 $\lceil\frac{p}{r-l+1}\rceil\le h\le h_i$ ，因此贡献的矩阵数量就是 $h$ 的可能数因为底边是定的，也就是 $h_i-\lceil\frac{p}{r-l+1}\rceil$。因此这样通过单调栈预处理可以做到 $O(n^3)$。优化时发现这个问题很契合笛卡尔树的结构，于是按照 $h_i$ 建出笛卡尔树，那么左子树的大小就是上面暴力中说的 $h_j$ 到 $h_i-1$ 之间的这部分数，右子树就是 $h_k$ 到 $h_j+1$ 之间的这部分数。之前枚举的 $l$ 和 $r$ 等价于枚举左右两个子树中个取多少个数。观察到可以仅枚举 $l$，右边的 $r$ 做的贡献就是 $h_i-\lceil\frac{p}{r-l+1}\rceil$ 后面减去的那一项的分母不断递增，这个过程可以用前缀和预处理求出。注意由于要时刻保证不超过 $h_i$ 因此分母下界为 $\lceil\frac{p}{h_i}\rceil$。这是只用枚举每个节点和 $l$，是 $O(n^2)$。考虑类似树上启发式合并的优化，每次如果左子树比右子树大就互换，只枚举较小的一颗子树，此时复杂度 $O(n\log n)$。关于复杂度，发现每个点被枚举到的次数是这个点到根的路径上的轻边个数，这个数目不超过 $O(\log n)$，复杂度得证。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+4;
int n,h[N],stk[N],sz,ls[N],rs[N],p,sum[N],mn,id,siz[N],ans;
void cal(int l,int r,int nw)
{
	int c=h[nw]+1;
	l=max(l,(p+c-1)/c);
	if(l>r) return;
	ans+=c*(r-l+1)-(sum[l]-sum[r+1]);
}
void dfs(int nw,int l,int r)
{
	siz[nw]=1;
	if(ls[nw])
	{
		dfs(ls[nw],l,nw-1);
		siz[nw]+=siz[ls[nw]];
	}
	if(rs[nw])
	{
		dfs(rs[nw],nw+1,r);
		siz[nw]+=siz[rs[nw]];
	}
	int L=siz[ls[nw]],R=siz[rs[nw]];
	if(L>R) swap(L,R);
	for(int i=0;i<=L;i++) cal(i+1,i+R+1,nw);
}
signed main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>p;
	mn=1e17;
	for(int i=1;i<=n;i++)
	{
		cin>>h[i];
		if(h[i]<mn) mn=h[i],id=i;
	}
	for(int i=1;i<=n;i++)
	{
		while(sz&&h[stk[sz]]>h[i]) sz--;
		if(sz)
		{
			ls[i]=rs[stk[sz]];
			rs[stk[sz]]=i;
		}
		else ls[i]=stk[sz+1];
		stk[++sz]=i;
	}
	for(int i=n;i;i--) sum[i]=sum[i+1]+(p+i-1)/i;
	dfs(id,1,n);
	cout<<ans;
	return 0;
}
```
