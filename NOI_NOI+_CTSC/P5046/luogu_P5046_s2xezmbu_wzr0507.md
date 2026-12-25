类似时代的眼泪一题的思路，考虑划分成矩形来做。但是为了严谨和方便理解，使用数学符号表示。

首先我们要求的是 $\{(a_i,a_j)|(i<{j}\land{a_i>{a_j}})\}$ 的对数。预处理 $ans_j=\{(a_i,a_j)|(i<{j}\land{a_i>{a_j}})\}$，然后把区间 $(l,r)$ 的答案拆分为 $$ans=\sum_{i=l}^rans_i-\{(a_i,a_j)|(i<l\land{l\le{j}}\land{j\le{r}}\land{a_i>{a_j}})\}$$。

然后交换坐标轴（同理 $a_i$ 重新定义为交换后的原数组），我们发现那个式子变成了求 $\{(a_i,a_j)|(a_j<l\land{l\le{a_i}}\land{a_i\le{r}}\land{i<j})\}$！此时重要的性质有两个，一是我们直接把散块给干没了，二是我们此时只要满足上面那个条件就自动保证 $a_i>a_j$。所以只要考虑整块对整块和整块内部两种情况。

考虑整块对整块。对每个块开一个离散化数组，按照整块一个一个块扫描。离散化后 $x$ 对应的下标就是块内小于 $x$ 的个数，利用这一原理处理出前 $i$ 个块介于 $l,r$ 之间的数量乘上当前块小于 $l$ 的数量即可。

考虑整块内部。注意到二元组 $(a_i,a_j)$ 会对所有满足 
$\{(l-1,r)|l-1\le{a_j}\land{a_j<r}\land{r\le{a_i}}\}$ 二元组 $(l-1,r)$ 造成贡献。然后把这个贡献做一遍二维前缀和预处理出来即可，查询时查表就行。

这是我卡了一堆常数的代码 [AC记录](https://www.luogu.com.cn/record/267114467)
```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=512,nb=192;
#define ll long long
int n,m,a[100010],p[100010];
uint16_t mp[100010][nb+5];
uint16_t pre[nb+5][B+5][B+5];
int ds[B+5];
void update(int x)
{
    while(x<=B)
	ds[x]++,x+=x&(-x);
}
int query(int x)
{
    int ans=0;
    while(x)
	ans+=ds[x],x-=x&(-x);
    return ans;
}
void init()
{
	for(int id=0;id<=n/B;id++)
	{
		const int l=max(1,id*B),r=min(n,(id+1)*B-1);
		static int b[B+5];
		b[0]=0;
		for(int i=l;i<=r;i++)
		b[i-l+1]=p[i];
		b[r-l+2]=n+1;
		sort(b+1,b+(r-l+1)+1);
		for(int i=1;i<=r-l+1;i++)
		mp[b[i]][id]=1;
	}
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=n/B;j++)
		mp[i][j]+=mp[i-1][j];
	}
	for(int id=0;id<=n/B;id++)
	{
		const int l=max(1,id*B),r=min(n,(id+1)*B-1);
		for(int i=l;i<=r;i++)
		a[i]=mp[p[i]][id];
	}
	for(int id=0;id<=n/B;id++)
	{
		const int l=max(1,id*B),r=min(n,(id+1)*B-1);
		memset(ds,0,sizeof ds);
        for(int i=r;i>=l;i--)
        update(a[i]),pre[id][a[i]][a[i]]-=query(a[i]-1);
		static int b[B+5];
		for(int i=l;i<=r;i++)
		b[a[i]]=i-l;
		const int lim=r-l+1;
		for(int i=1;i<=lim;i++)
		{
			for(int j=i+1;j<=lim;j++)
			pre[id][i][j]=(b[j]<b[i]);
		}
		for(int i=1;i<=B;i++)
		{
            pre[id][i][i]+=pre[id][i-1][i];
			for(int j=i+1;j<=B;j++)
			pre[id][i][j]+=pre[id][i-1][j]+pre[id][i][j-1]-pre[id][i-1][j-1];
		}
	}
	return;
}
ll solve(const int l,const int r)
{
	const int lim=n/B;
	ll ans=0;
	int cnt=0;
	for(int i=0;i<=lim;i++)
	{
		const int y=mp[r][i],x=mp[l][i];
		ans+=cnt*x+pre[i][x][y];
		cnt+=y-x;
	}
	return ans;
}
struct node
{
	int tr[100010];
	void update(int x)
	{
		while(x<=n)
		tr[x]++,x+=x&(-x);
		return;
	}
	int query(int x)
	{
		int ans=0;
		while(x)
		ans+=tr[x],x-=x&(-x);
		return ans;
	}
}tr;
ll pr[100010];
uint8_t buf[1<<20], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin)),*p1++)
ll rd()
{
    ll k=0;
	int c=gc();
	for (;!isdigit(c);c=gc());
	for(;isdigit(c);c=gc())k=k*10+(c^48);
	return k;
}
int rd2()
{
    int k=0,c=gc();
	for (;!isdigit(c);c=gc());
	for(;isdigit(c);c=gc())k=k*10+(c^48);
	return k;
}
int main()
{
    ios::sync_with_stdio(false);
    cout.tie(0);
	n=rd2();
    m=rd2();
	for(int i=1;i<=n;i++)
	p[i]=rd2(),tr.update(p[i]),pr[i]=i-tr.query(p[i]);
	for(int i=1;i<=n;i++)
	pr[i]+=pr[i-1];
	for(int i=1;i<=n;i++)
	a[p[i]]=i;
	for(int i=1;i<=n;i++)
	p[i]=a[i];
	init();
	ll ans=0,l,r;
	for(int i=1;i<=m;i++)
	{
		l=rd(),r=rd();
		l^=ans;
		r^=ans;
		l--;
		ans=pr[r]-pr[l]-solve(l,r);
		cout<<ans<<'\n';
	}
	return 0;
}
```
如果你想要可读性，来看看这个
```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=315;
#define ll long long
int n,m,a[100010],p[100010],mp[320][100010],pre[320][320][320];
int b[320];
void init()
{
	for(int id=0;id<=n/B;id++)
	{
		const int l=max(1,id*B),r=min(n,(id+1)*B-1);
		for(int i=l;i<=r;i++)
		b[i-l+1]=p[i];
		b[r-l+2]=n+1;
		sort(b+1,b+(r-l+1)+1);
		for(int i=0;i<=r-l+1;i++)
		{
			for(int j=b[i];j<b[i+1];j++)
			mp[id][j]=i;
		}
		for(int i=l;i<=r;i++)
		a[i]=mp[id][p[i]];
	}
	memset(pre,0,sizeof pre);
	for(int id=0;id<=n/B;id++)
	{
		const int l=max(1,id*B),r=min(n,(id+1)*B-1);
		for(int i=l;i<=r;i++)
		{
			for(int j=l;j<i;j++)
			{
				if(a[j]>a[i])
				pre[id][a[i]][a[j]]++,pre[id][a[j]][a[j]]--;
			}
		}
		for(int i=1;i<=B;i++)
		{
			for(int j=1;j<=B;j++)
			pre[id][i][j]+=pre[id][i-1][j]+pre[id][i][j-1]-pre[id][i-1][j-1];
		}
	}
	return;
}
ll solve(int l,int r)
{
	const int lim=n/B;
	ll ans=0;
	int cnt=0;
	for(int i=0;i<=lim;i++)
	{
		const int y=mp[i][r],x=mp[i][l-1];
		ans+=cnt*x+pre[i][x][y];
		cnt+=y-x;
	}
	return ans;
}
struct node
{
	int tr[100010];
	void update(int x)
	{
		while(x<=n)
		tr[x]++,x+=x&(-x);
		return;
	}
	int query(int x)
	{
		int ans=0;
		while(x)
		ans+=tr[x],x-=x&(-x);
		return ans;
	}
}tr;
ll pr[100010];
int main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	cin>>p[i],tr.update(p[i]),pr[i]=i-tr.query(p[i]);
	for(int i=1;i<=n;i++)
	pr[i]+=pr[i-1];
	for(int i=1;i<=n;i++)
	a[p[i]]=i;
	for(int i=1;i<=n;i++)
	p[i]=a[i];
	memset(a,0,sizeof a);
	init();
	ll ans=0,l,r;
	for(int i=1;i<=m;i++)
	{
		cin>>l>>r;
		l^=ans;
		r^=ans;
		ans=pr[r]-pr[l-1];
		ans-=solve(l,r);
		cout<<ans<<'\n';
	}
	return 0;
}
```
