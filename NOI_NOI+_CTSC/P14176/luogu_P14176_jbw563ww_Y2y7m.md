不好评价。

考虑到春测场上 T1 我写了树套树所以这种题看到就觉得有些恶心。

先像春测 T1 一样，我们对每一行和每一列分别记录最新的然色记录是什么颜色的以及是第几次操作进行的染色

考虑如何判定一个 $k\times k$ 的矩阵全部是红色的。

不妨设这个矩阵左上角的格子的位置为 $(i,j)$。所以这个矩阵是全红的可能性只有三种：

> 1. 第 $i$ 行到第 $i+k-1$ 行和第 $j$ 列到第 $j+k-1$ 列的最新染色全部为红色。

> 2. 第 $i$ 行到第 $i+k-1$ 行的最新染色全为红色，且这 $k$ 行中最早染成红色的那一行的染色时间比第 $j$ 列到 第 $j+k-1$ 列中最晚染成白色的那一列的染色时间要晚。

> 3. 第 $j$ 列到第 $j+k-1$ 列的最新染色全为红色，且这 $k$ 列中最早染成红色的那一列的染色时间比第 $i$ 行到 第 $i+k-1$ 行中最晚染成白色的那一行的染色时间要晚。

对于第一种情况，直接暴力维护即可（因为 $k$ 很小）。

对于第二和第三种情况，我们发现这是一个可以用值域线段树动态维护的类似于偏序东西，我们可以：

> 1. 对所有连续 $k$ 个最新染色全部为红色的行中最早染色的行的染色时间建一颗值域线段树。
> 2. 对每连续 $k$ 行中最晚染成白色的行的染色时间建一颗值域线段树。
> 3. 对所有连续 $k$ 个最新染色全部为红色的列中最早染色的列的染色时间建一颗值域线段树。
> 4. 对每连续 $k$ 列中最晚染成白色的列的染色时间建一颗值域线段树。

我们发现满足上述条件的合法的连续 $k$ 行和连续 $k$ 列的对的数量是可以用这四颗值域线段树动态维护的。

而且每次修改至多会对 $k$ 个连续 $k$ 行或对 $k$ 个连续 $k$ 列造成影响，所以暴力计算答案更改量即可。细节可以看代码。

```cpp
#include <bits/stdc++.h>

using namespace std;
#define int long long
#define lson (i<<1)
#define rson (i<<1|1)
#define pii pair<int,int>
#define fi first
#define se second
#define mp make_pair
const int maxn=5e5+10;
int n,k;
pii a[2][maxn];
bool stat[2][maxn];
int f[2][maxn];
int ans,cnt[2];
struct ST
{
	struct node
	{
		int l,r;
		int cnt;
	}t[maxn*4];
	void build(int i,int l,int r)
	{
		t[i].l=l,t[i].r=r;
		if(l==r) return ;
		int mid=(l+r)>>1;
		build(lson,l,mid);
		build(rson,mid+1,r);
	}
	int query(int i,int l,int r)
	{
		if(l<=t[i].l&&t[i].r<=r) return t[i].cnt;
		int res=0;
		if(l<=t[lson].r) res+=query(lson,l,r);
		if(r>=t[rson].l) res+=query(rson,l,r);
		return res;
	}
	void change(int i,int p,int d)
	{
		if(t[i].l==t[i].r)
		{
			t[i].cnt+=d;
			return ;
		}
		if(p<=t[lson].r) change(lson,p,d);
		else change(rson,p,d);
		t[i].cnt=t[lson].cnt+t[rson].cnt;
	}
}T[2][2];
void sol(int id,int op,int x)
{
	for(int i=x-k+1;i<=x;i++)
	{
		if(i<=0) continue;
		if(i>n-k+1) break;
		int newval=0;
		if(stat[id][i])
		{
			ans-=T[!id][1].query(1,0,f[id][i]);
			T[id][0].change(1,f[id][i],-1);
			cnt[id]--;
		}
		else
		{
			ans-=T[!id][0].query(1,f[id][i],n);
			T[id][1].change(1,f[id][i],-1);
		}
		bool flag=1;
		for(int j=i;j<=i+k-1;j++)
			if(a[id][j].se==0)
			{
				flag=0;
				break;
			}
		stat[id][i]=flag;
		if(flag==0)
		{
			newval=-1;
			for(int j=i;j<=i+k-1;j++) if(a[id][j].se==0) newval=max(newval,a[id][j].fi);
			ans+=T[!id][0].query(1,newval,n);
			f[id][i]=newval;
			T[id][1].change(1,newval,1);
		}
		else
		{
			cnt[id]++;
			newval=1e9;
			for(int j=i;j<=i+k-1;j++) newval=min(newval,a[id][j].fi);
			ans+=T[!id][1].query(1,0,newval);
			f[id][i]=newval;
			T[id][0].change(1,newval,1);
		}
	}
	cout<<ans+cnt[0]*cnt[1]<<endl;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin>>n>>k;
	for(int i=1;i<=n;i++) a[0][i]=a[1][i]=mp(0,1);
	cnt[0]=cnt[1]=n-k+1;
	for(int i=0;i<2;i++) T[i][0].build(1,0,n),T[i][1].build(1,0,n);
	T[0][0].change(1,0,n-k+1),T[1][0].change(1,0,n-k+1);
	for(int i=1;i<=n;i++) stat[0][i]=stat[1][i]=1;
	int op,x,y;
	for(int i=1;i<=n;i++)
	{
		cin>>op>>x>>y;
		a[x][y]=mp(i,op);
		sol(x,op,y);
	}
	return 0;
}

```
