不妨设 $b_1=0$，则转化为 $b_n$ 含有 $a_n$ 个 $1$。

注意到我们只关心目前的 $b_i$ 中有几个 $1$，假设有 $j$ 个。

- 每次可以对 $x\in[0,j]$ 个 $1$，$a_i-x\in [0,k-j]$ 个 $0$ 取反。
- 对 $x$ 个 $1$ 取反，得到 $j-x+(a_i-x)$ 个 $1$。
- 对于确定的 $j$，把这些约束收集起来，计算一下，发现下界是 $j+a_i-2 \min(j,a_i)$，即 $|j-a_i|$，上界类似，是 $k-|a_i+j-k|$。
- 注意 $j$ 的奇偶性必须与边界相同。

初始可达 $j\in [0,0]$，我们断言每次可达的 $j$ 均满足 $j\in [l,r],j\equiv l\equiv r \pmod 2$。

证明：考虑归纳，每次是将一个区间内 $j$ 可达集合并起来。发现当 $j'=j+2$，区间两边界最多移动 $2$，所以这两个的并集满足上述刻画，那么更多的 $j$ 自然也可以。

那么记录两个边界，即可 $O(1)$ 转移。转移形如一个绝对值函数在区间内的最值，分类清楚即可。

构造考虑倒着做，最初钦定 $b_n=11\cdots 00$ 即可。

复杂度 $O(nk)$，其中 DP 部分复杂度为 $O(n)$。

bonus：可以改一改求方案数？

:::info[Code]
```
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e6+1,S=5e6+1;
int a[N],l[N],r[N];
int n,k;
bool out[S];
void print(int i,int c)
{
	if(i==1){for(int i=0;i<k;i++)out[i]=0;return;}
	int p=a[i];
	for(int j=l[i];j<=r[i];j+=2)
	{
		int x=(j+p-c)/2;
		if(0<=x&&x<=j&&0<=p-x&&p-x<=k-j)
		{
			int y=p-x;
			for(int q=0;q<k;q++)
			{
				int sto=(i-1)*k+q,stg=i*k+q;
				if(out[stg]==1&&y){y--;out[sto]=0;}
				else if(out[stg]==0&&x){x--;out[sto]=1;}
				else out[sto]=out[stg];
			}
			return print(i-1,j);
		}
	}
}
void solve()
{
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	l[1]=r[1]=0;
	for(int i=2;i<=n;i++)
	{
		int p=a[i-1];
		if(l[i-1]<=p&&p<=r[i-1])l[i]=(p&1)^(l[i-1]&1);
		else l[i]=min(abs(p-l[i-1]),abs(p-r[i-1]));
		if(l[i-1]<=k-p&&k-p<=r[i-1])r[i]=k-(((k-p)&1)^(l[i-1]&1));
		else r[i]=k-min(abs(p+l[i-1]-k),abs(p+r[i-1]-k));
	}
	if(l[n]<=a[n]&&a[n]<=r[n]&&((a[n]&1)==(l[n]&1)))
	{
		cout<<"YES\n";
		for(int i=0;i<k;i++)out[(n-1)*k+i]=(i<a[n]);
		print(n-1,a[n]);
		for(int i=0;i<n;i++,cout<<'\n')
		for(int j=0;j<k;j++)cout<<out[i*k+j];
	}
	else cout<<"NO\n";
}
int main()
{
	int T;
	cin>>T;
	while(T--)solve();
}
```
:::
