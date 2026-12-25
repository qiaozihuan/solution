一个智商不够，数据结构来凑的做法。

发现值域很大，并且 $L$ 的取值是实数域，枚举 $L$ 显然是不现实的。我们套路地考虑求出 $L$ 的取值范围，只要不为空集就是合法。根据这种题的经典套路，可以大胆猜测 $L$ 的合法取值点是一个区间。通过打表等方式知道，这个结论在 $h_i$ 互不相同的时候是正确的。如果 $h_i$ 有相邻两个相同，那么 $L$ 是不能取这个值的。不过由于 $L$ 的取值范围是实数域，所以扣去一个单点对结果没有影响，可以简单地忽略这种情况。

考虑朴素 dp。设 $dp_{i,0/1}$ 表示考虑到第 $i$ 位，这一位是否变为 $2L-h_i$ 时 $L$ 的范围，一个状态表示的是一个区间。转移比较简单，分类讨论一下即可，在此不再赘述。朴素做法的时间复杂度是 $O(n^2)$，期望得分 $44$ 分。

转移的形式比较简单，考虑矩阵乘法优化。我们需要做的是一个 $\min/\max$ 卷积和一个 $\max/\min$ 卷积。由于 $\max(\min(a,b),\min(a,c))=\min(a,\max(b,c))$，所以上述卷积形式满足结合律，可以使用广义矩阵乘法优化 dp。线段树每一个节点维护这一段区间的转移矩阵的乘积，每次查询一个区间的 dp 值直接在线段树上查询即可。又因为合法区间显然满足单调性，所以可以双指针，时间复杂度 $O(n\log n)$，虽然常数比较大，但是可以轻松通过本题。

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,w[500005],ans;
struct matrix{pair<int,int> a[2][2];}a[500005],tr[2000005];
matrix operator *(matrix x,matrix y)
{
	matrix res;
	res.a[0][0]=res.a[0][1]=res.a[1][0]=res.a[1][1]={1e18,-1e18};
	for(int i=0;i<2;i++)
	{
		for(int j=0;j<2;j++)
		{
			for(int k=0;k<2;k++)
			{
				res.a[i][j].first=min(res.a[i][j].first,max(x.a[i][k].first,y.a[k][j].first));
				res.a[i][j].second=max(res.a[i][j].second,min(x.a[i][k].second,y.a[k][j].second));
			}
		}
	}
	return res;
}
void build(int k,int l,int r)
{
	if(l==r){tr[k]=a[l];return;}
	int mid=(l+r)>>1;
	build(k<<1,l,mid);build(k<<1|1,mid+1,r);
	tr[k]=tr[k<<1]*tr[k<<1|1];
}
matrix query(int k,int l,int r,int x,int y)
{
	if(x<=l&&r<=y)return tr[k];
	int mid=(l+r)>>1;
	if(y<=mid)return query(k<<1,l,mid,x,y);
	if(x>mid)return query(k<<1|1,mid+1,r,x,y);
	return query(k<<1,l,mid,x,y)*query(k<<1|1,mid+1,r,x,y);
}
bool check(int l,int r)
{
	matrix now=query(1,1,n-1,l,r-1);
	if(min(now.a[0][0].first,now.a[1][0].first)<max(now.a[0][0].second,now.a[1][0].second))return 1;
	if(min(now.a[0][1].first,now.a[1][1].first)<max(now.a[0][1].second,now.a[1][1].second))return 1;
	return 0;
}
signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>w[i];
	for(int i=1;i<n;i++)
	{
		a[i].a[0][0]=a[i].a[0][1]=a[i].a[1][0]=a[i].a[1][1]={1e18,-1e18};
		if(w[i]<w[i+1])a[i].a[0][0]={-1e18,1e18};
		if(w[i]>w[i+1])a[i].a[1][1]={-1e18,1e18};
		a[i].a[1][0]={-1e18,w[i]+w[i+1]};
		a[i].a[0][1]={w[i]+w[i+1],1e18};
	}
	build(1,1,n-1);
	for(int i=1,r=2;i<n;i++)
	{
		r=max(r,i+1);
		while(r<n&&check(i,r+1))r++;
		ans+=r-i;
	}
	cout<<ans;
	return 0;
}
```
