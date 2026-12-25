超级好题，感觉思维链很自然，想了挺长时间才会。

矩形加容易使用扫描线维护，问题是怎么求有多少个点覆盖了 $i \times m$ 次。

直接拿线段树维护矩形加的话除了枚举之外好像没有什么好的方式维护这个东西，注意到 $\frac{n}{m} \le \sqrt n$ 考虑用分块平衡复杂度。

对一维扫描线，相当于对另一维区间加，统计权值为 $m$ 的倍数的位置的个数。

我们维护 $sum_{i,j}$ 表示 $j$ 在 $i$ 块的出现次数，$cnt_{i}$ 表示当前维度 $m$ 的倍数权值的出现次数，$w$ 作为实际值，$add$ 维护懒标记。

查询就是对整块加上 $sum_{i,k \times m-add_{i}}$ 的贡献，散块暴力即可，修改的话把散块和整块的 $cnt$ 分别重构（因为其中一维扫到了下一个位置序列改变了），散块暴力修改，整块下传懒标记即可。

然而此时对每一个位置你都要枚举 $m$ 的倍数来处理这个过程，复杂度是 $O(n^2)$ 的，显然不可接受。

观察到值只会 $+1$ 或 $-1$，于是直接维护块内的最大值最小值作为左右边界即可，均摊复杂度是 $O(n \sqrt n)$ 的。

需要一定的卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int l,r,val;
};
int w[300005],bl[300005],br[300005],id[300005],len,n,m,tag[300005],mi[300005],ma[300005];
short sum[600][300005];
long long ans[300005],cnt[300005];
vector<node>vec[300005];
void reflact(int p)
{
	mi[p]=2e9,ma[p]=-2e9;
	for(int i=bl[p];i<=br[p];i++) ma[p]=max(ma[p],w[i]),mi[p]=min(mi[p],w[i]);
	for(int i=bl[p];i<=br[p];i++) sum[p][w[i]-mi[p]]++;
}
void add(int p)
{
	for(int i=(ma[p]+tag[p])/m*m;i>=mi[p]+tag[p];i-=m) cnt[i/m]+=sum[p][i-tag[p]-mi[p]];
}
void del(int p)
{
	for(int i=(ma[p]+tag[p])/m*m;i>=mi[p]+tag[p];i-=m) cnt[i/m]-=sum[p][i-tag[p]-mi[p]];	
}
void change(int l,int r,int val)
{
	if(id[l]==id[r])
	{
		del(id[l]);
		for(int i=bl[id[l]];i<=br[id[l]];i++) sum[id[l]][w[i]-mi[id[l]]]--;
		for(int i=l;i<=r;i++) w[i]+=val;
		reflact(id[l]),add(id[l]);
		return ;
	}
	for(int i=id[l]+1;i<id[r];i++) del(i),tag[i]+=val,add(i);
	del(id[l]);
	for(int i=bl[id[l]];i<=br[id[l]];i++) sum[id[l]][w[i]-mi[id[l]]]--;
	for(int i=l;i<=br[id[l]];i++) w[i]+=val;
	reflact(id[l]),add(id[l]);
	del(id[r]);
	for(int i=bl[id[r]];i<=br[id[r]];i++) sum[id[r]][w[i]-mi[id[r]]]--;
	for(int i=bl[id[r]];i<=r;i++) w[i]+=val;

reflact(id[r]),add(id[r]);
}
signed main()
{
	ios::sync_with_stdio(false);cin.tie(0);
 	cin>>n>>m;len=550;
 	for(int i=1;i<=n;i++)
 	{
	 	int x1,x2,y1,y2;cin>>x1>>x2>>y1>>y2;
		vec[x1].push_back({y1,y2-1,1});
		vec[x2].push_back({y1,y2-1,-1});		
 	} 
 	for(int i=1;i<=n;i++) id[i]=(i-1)/len+1;
 	for(int i=1;i<=n;i++)
 	{
	 	if(!bl[id[i]]) bl[id[i]]=i;
	 	br[id[i]]=i;
	}
	for(int i=1;i<=id[n];i++) sum[i][0]=min(len,n-(i-1)*len);
	for(int i=1;i<=n;i++)
	{
		for(auto it:vec[i]) change(it.l,it.r,it.val);
		for(int j=1;j<=n/m;j++) ans[j]+=cnt[j];
	}
	for(int i=1;i<=n/m;i++) cout<<ans[i]<<"\n";
	return 0;
}
