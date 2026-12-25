给定两棵 $BST$。一次左旋只有在右儿子的左子树为空时才合法，一次右旋只有在左儿子的右子树为空时才合法，求将第一棵树变为第二棵树的最少旋转次数。

---

由题目旋转特点可知，旋转的一对节点编号一定相邻。根节点从 $x$ 移到 $y$ 至少需要 $|x-y|$ 次旋转。若当前根要连续跨过自己的一整棵左子树，就必须先把左子树整理成全左链再旋上去，此后才能连续合法右旋。

$dp_{u,0/1}$ 为以 $u$ 为根的子树分别旋为全左链和全右链的最少旋转次数。

转移：  
$dp_{u,0}=dp_{ls,0}+dp_{rs,1}+sz_{rs}$，  
$dp_{u,1}=dp_{ls,0}+dp_{rs,1}+sz_{ls}$。

考虑递归匹配两棵树。

$BST$ 上一个节点的子树对应一段连续区间，对区间开始递归。对于两个覆盖范围相同的区间，其根节点如果有错位，一定会贡献根节点编号差的次数，我们记录这个贡献并递归左右儿子区间。

递归区间出现错位，在递归中记录 $pre/suf$ 分别表示前后部分的错位，我们保证一定有一侧对齐，即 $pre$ 表示两个区间左端点的距离，此时右端点对齐。$pre/suf$ 记录祖先层产生的区间边界错位。只要某一端仍然对齐，对齐的那一侧还能继续形成合法的递归状态；已经错位的一侧在根进入重合区域后，就必须通过变成链一次性处理掉。

递归中若一个区间的根仍位于非重合部分，计入错位一侧儿子旋到上面的贡献 $dp+sz$，另一侧儿子与另一个区间递归。

如果不能继续从非重合区间去掉整个根加一侧子树，说明两个当前根都已经进入两区间的重合部分。若区间完全重合，计入根的位置差；不重合的情况，根是通过一侧子节点变成链与父亲一起对齐的，无需记录。没有错位的儿子侧递归，有错位的因为两端的根结点都需要它成为链，计入 $dp+sz$。

最后答案为递归的总贡献和。

```cpp
#include <bits/stdc++.h>
using namespace std;
long long const mod=1e9+7;
int pa1[500005],pa2[500005],ls1[500005],ls2[500005],rs1[500005],rs2[500005],sz1[500005],sz2[500005],rt1,rt2;
long long dp1[500005][2],dp2[500005][2];
void dfs1(int u)
{
	if(u==-1)
		return;
	sz1[u]=1;
	dfs1(ls1[u]);
	dfs1(rs1[u]);
	if(ls1[u]!=-1)
	{
		dp1[u][0]=(dp1[u][0]+dp1[ls1[u]][0])%mod;
		dp1[u][1]=(dp1[u][1]+dp1[ls1[u]][0]+sz1[ls1[u]])%mod;
		sz1[u]+=sz1[ls1[u]];
	}
	if(rs1[u]!=-1)
	{
		dp1[u][0]=(dp1[u][0]+dp1[rs1[u]][1]+sz1[rs1[u]])%mod;
		dp1[u][1]=(dp1[u][1]+dp1[rs1[u]][1])%mod;
		sz1[u]+=sz1[rs1[u]];
	}
}
void dfs2(int u)
{
	if(u==-1)
		return;
	sz2[u]=1;
	dfs2(ls2[u]);
	dfs2(rs2[u]);
	if(ls2[u]!=-1)
	{
		dp2[u][0]=(dp2[u][0]+dp2[ls2[u]][0])%mod;
		dp2[u][1]=(dp2[u][1]+dp2[ls2[u]][0]+sz2[ls2[u]])%mod;
		sz2[u]+=sz2[ls2[u]];
	}
	if(rs2[u]!=-1)
	{
		dp2[u][0]=(dp2[u][0]+dp2[rs2[u]][1]+sz2[rs2[u]])%mod;
		dp2[u][1]=(dp2[u][1]+dp2[rs2[u]][1])%mod;
		sz2[u]+=sz2[rs2[u]];
	}
}
int LS(int t,int u)
{
	if(u==-1)
		return -1;
	return t==0?ls1[u]:ls2[u];
}
int RS(int t,int u)
{
	if(u==-1)
		return -1;
	return t==0?rs1[u]:rs2[u];
}
int SZ(int t,int u)
{
	if(u==-1)
		return 0;
	return t==0?sz1[u]:sz2[u];
}
long long DP(int t,int u,int d)
{
	if(u==-1)
		return 0;
	return t==0?dp1[u][d]:dp2[u][d];
}
// ta,tb：a,b 分别属于哪棵树，递归过程中用到 swap
// a,b：两棵树中的当前子树根
// pre>0：两区间右端相同，左端相差 pre
// suf>0：两区间左端相同，右端相差 suf
// 始终保证 pre==0||suf==0
long long solve(int ta,int a,int tb,int b,int pre,int suf)
{
	if(a==-1&&b==-1)
		return 0;
	if(a==-1)
	{
		swap(a,b);
		swap(ta,tb);
	}
	if(b==-1)
		return DP(ta,a,pre?1:0);//一侧为空，直接成链
	long long ans=0;
	for(int i=0;i<2;i++)
	{
		int la=LS(ta,a),ra=RS(ta,a);
		if(SZ(ta,a)>SZ(tb,b)&&pre>=1+SZ(ta,la))
		{
			ans+=SZ(ta,la);
			ans+=DP(ta,la,0);
			ans+=solve(ta,ra,tb,b,pre-(1+SZ(ta,la)),0);
			return ans%mod;
		}
		if(SZ(ta,a)>SZ(tb,b)&&suf>=1+SZ(ta,ra))
		{
			ans+=SZ(ta,ra);
			ans+=DP(ta,ra,1);
			ans+=solve(ta,la,tb,b,0,suf-(1+SZ(ta,ra)));
			return ans%mod;
		}
		swap(a,b);
		swap(ta,tb);
	}
	int la=LS(ta,a),ra=RS(ta,a);
	int lb=LS(tb,b),rb=RS(tb,b);
	int dl=abs(SZ(ta,la)-SZ(tb,lb)),dr=abs(SZ(ta,ra)-SZ(tb,rb));
  // 只有当前区间完全重合时，才在本层计入两个根的移动次数。
  // 若已有 pre/suf，这部分旋转已由祖先层计入。
	if(pre==0&&suf==0)
		ans+=dl;
	if(pre==0)
		ans+=solve(ta,la,tb,lb,0,dl);
	else
		ans+=SZ(ta,la)+SZ(tb,lb)+DP(ta,la,0)+DP(tb,lb,0);
	if(suf==0)
		ans+=solve(ta,ra,tb,rb,dr,0);
	else
		ans+=SZ(ta,ra)+SZ(tb,rb)+DP(ta,ra,1)+DP(tb,rb,1);
	return ans%mod;
}
int main()
{
	memset(ls1,-1,sizeof(ls1));
	memset(ls2,-1,sizeof(ls2));
	memset(rs1,-1,sizeof(rs1));
	memset(rs2,-1,sizeof(rs2));
	int n;
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		int x;
		scanf("%d",&x);
		pa1[i]=x;
		if(x!=-1)
		{
			if(i<x)
				ls1[x]=i;
			else
				rs1[x]=i;
		}
		else
			rt1=i;
	}
	for(int i=1;i<=n;i++)
	{
		int x;
		scanf("%d",&x);
		pa2[i]=x;
		if(x!=-1)
		{
			if(i<x)
				ls2[x]=i;
			else
				rs2[x]=i;
		}
		else
			rt2=i;
	}
	dfs1(rt1);
	dfs2(rt2);
	printf("%lld\n",solve(0,rt1,1,rt2,0,0));
	return 0;
}
```
