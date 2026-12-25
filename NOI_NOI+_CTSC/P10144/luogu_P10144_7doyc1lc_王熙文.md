提供一个我赛时想出来的神秘做法，但是好像挺自然的。

## 思路

下文用 $L$ 代替 $2L$。

首先将相邻的两个 $i,i+1$ 选择集合中的哪个分类讨论，设 $0$ 表示选择了 $a_i$，$1$ 表示 $L-a_i$。

* $00:a_i<a_{i+1}$
* $01:a_i<L-a_{i+1} \iff L>a_i+a_{i+1}$
* $10:L-a_i<a_{i+1} \iff L<a_i+a_{i+1}$
* $11:L-a_i<L-a_{i+1} \iff a_i>a_{i+1}$

考虑建立一个图，一共有 $2n$ 个点，每个位置有两个点分别表示选了 $0$ 或 $1$。对于相邻两个能够满足条件的选择方式连边。那么如果只考虑 $00,11$ 会形成上下两条断断续续的线，由若干条线段组成，且上下的边不重合。

此时如果贪心地将 $01,10$ 连边并使用二分、ST 表等方法做会导致细节太多，所以考虑使用一些手段，比如 dp 来防止细节。

考虑最终的连边形态一定是，从一条上面的线段连向下面的线段，再连向上面的线段，一直连下去。这样一定会连到所有的线段。连边过程中 $01$ 中的 $\max\{a_i+a_{i+1}\}$ 是 $L$ 的最小值，$10$ 中的 $\min\{a_i+a_{i+1}\}$ 是 $L$ 的最大值。根据上面观察的形态，可以发现最小值和最大值是独立的，即存在一条路径既使 $\max$ 最小，又使 $\min$ 最大。

其实有一种特殊情况这两者不是独立的：

![](https://cdn.luogu.com.cn/upload/image_hosting/nlm63m3c.png?x-oss-process=image/resize,m_lfit,h_1700,w_2250)

灰色的线是 $10$ 和 $01$ 取到最大、最小值时的路径。但是此时一定不合法，因为前者的 $\min$ 中至少有 $a_i+a_{i+1}$，后者的 $\max$ 中也至少有这个数，所以前者一定小于等于后者，不合法。所以剩下的情况也一定不合法。

所以可以分别对 $10$、$01$ 求出取到最大、最小值的路径。考虑 dp。设 $f_{i,0/1}$ 表示 $10$ 取到最大值的路径，$g_{i,0/1}$ 表示 $01$ 取到最小值的路径，则：

$$f_{i,0}=\left\{\begin{array}{l}\max(f_{i-1,0},\min(f_{i-1,1},a_{i-1}+a_i)) & a_{i-1}<a_i\\ \min(f_{i-1,1},a_{i-1}+a_i) & a_{i-1} \ge a_i\end{array}\right.$$

$$f_{i,1}=\left\{\begin{array}{l}\max(f_{i-1,0},f_{i-1,1}) & a_{i-1}>a_i\\ f_{i-1,0} & a_{i-1} \le a_i\end{array}\right.$$

$$g_{i,0}=\left\{\begin{array}{l}\min(g_{i-1,0},g_{i-1,1}) & a_{i-1}<a_i\\ g_{i-1,1} & a_{i-1} \ge a_i\end{array}\right.$$

$$g_{i,1}=\left\{\begin{array}{l}\min(\max(g_{i-1,0},a_{i-1}+a_i),g_{i-1,1}) & a_{i-1}>a_i\\ \max(g_{i-1,0},a_{i-1}+a_i) & a_{i-1} \le a_i\end{array}\right.$$

发现如果将状态变成矩阵，转移过程是一个 $\max-\min$ 矩阵乘法。考场上差点以为这玩意不可做，然而写一个程序发现它具有结合律。下面是这个矩阵乘法有结合律的证明：考虑三个矩阵相乘，最终一个位置 $(i,l)$ 一定来自某三个 $(i,j),(j,k),(k,l)$ 取 $\min$ 贡献过来的（对于这些贡献的值取 $\max$），因为 $\min$ 有结合律所以矩阵乘法也有。

这样就可以将转移过程看成矩阵乘法，使用线段树维护区间矩阵之积，并在线段树上二分最后一个 $\max(f_{i,0},f_{i,1})>\min(g_{i,0},g_{i,1})$ 的位置即可。

为了好写可以先填充若干个每个位置都是正无穷或负无穷的矩阵，并倒序加入转移矩阵，直接在整颗树上二分。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,a[500010];
struct Matrix
{
	int n=2;
	int a[2][2];
	Matrix operator * (Matrix x) const
	{
		Matrix ans; memset(ans.a,-0x3f,sizeof(ans.a));
		for(int k=0; k<n; ++k)
		{
			for(int i=0; i<n; ++i)
			{
				for(int j=0; j<n; ++j) ans.a[i][j]=max(ans.a[i][j],min(a[i][k],x.a[k][j]));
			}
		}
		return ans;
	}
	Matrix operator / (Matrix x) const
	{
		Matrix ans; memset(ans.a,0x3f,sizeof(ans.a));
		for(int k=0; k<n; ++k)
		{
			for(int i=0; i<n; ++i)
			{
				for(int j=0; j<n; ++j) ans.a[i][j]=min(ans.a[i][j],max(a[i][k],x.a[k][j]));
			}
		}
		return ans;
	}
} tree[2000010][2],tmp[2];
void build(int now,int l,int r)
{
	tree[now][0]=tmp[0],tree[now][1]=tmp[1];
	if(l!=r)
	{
		int mid=l+r>>1;
		build(now<<1,l,mid),build(now<<1|1,mid+1,r);
	}
}
void upd(int now,int l,int r,int qx,Matrix qz[2])
{
	if(l==r) return tree[now][0]=qz[0],tree[now][1]=qz[1],void();
	int mid=l+r>>1;
	if(qx<=mid) upd(now<<1,l,mid,qx,qz);
	else upd(now<<1|1,mid+1,r,qx,qz);
	tree[now][0]=tree[now<<1][0]*tree[now<<1|1][0],tree[now][1]=tree[now<<1][1]/tree[now<<1|1][1];
}
int query(int now,int l,int r,Matrix qz[2])
{
	if(l==r)
	{
		Matrix gt[2]={qz[0]*tree[now][0],qz[1]/tree[now][1]};
		return l-(max(gt[0].a[0][0],gt[0].a[0][1])<=min(gt[1].a[0][0],gt[1].a[0][1]));
	}
	Matrix gt[2]={qz[0]*tree[now<<1][0],qz[1]/tree[now<<1][1]};
	int mid=l+r>>1;
	if(max(gt[0].a[0][0],gt[0].a[0][1])>min(gt[1].a[0][0],gt[1].a[0][1])) return query(now<<1|1,mid+1,r,gt);
	else return query(now<<1,l,mid,qz);
}
signed main()
{
	memset(tmp[0].a,0x3f,sizeof(tmp[0].a));
	memset(tmp[1].a,-0x3f,sizeof(tmp[1].a));
	ios::sync_with_stdio(false),cin.tie(0);
	cin>>n;
	for(int i=1; i<=n; ++i) cin>>a[i];
	build(1,1,n);
	int ans=0;
	for(int i=n; i>=1; --i)
	{
		ans+=query(1,1,n,tmp)-i;
		Matrix gt[2];
		if(a[i-1]<a[i]) gt[0].a[0][0]=1e18,gt[0].a[1][0]=a[i-1]+a[i];
		else gt[0].a[0][0]=-1e18,gt[0].a[1][0]=a[i-1]+a[i];
		if(a[i-1]>a[i]) gt[0].a[0][1]=1e18,gt[0].a[1][1]=1e18;
		else gt[0].a[0][1]=1e18,gt[0].a[1][1]=-1e18;
		if(a[i-1]<a[i]) gt[1].a[0][0]=-1e18,gt[1].a[1][0]=-1e18;
		else gt[1].a[0][0]=1e18,gt[1].a[1][0]=-1e18;
		if(a[i-1]>a[i]) gt[1].a[0][1]=a[i-1]+a[i],gt[1].a[1][1]=-1e18;
		else gt[1].a[0][1]=a[i-1]+a[i],gt[1].a[1][1]=1e18;
		upd(1,1,n,i,gt);
	}
	cout<<ans;
	return 0;
}
```
