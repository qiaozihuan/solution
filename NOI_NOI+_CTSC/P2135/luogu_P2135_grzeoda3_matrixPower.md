[传送门](https://www.luogu.com.cn/problem/P2135)

考虑三维区间 DP。

请区别开区间与方块。

$dp_{i,j,k}$ 表示消除 $i\sim j$ 区间且后面有 $k$ 个方块与 $j$ 区间（也可以说成 $j$ 区间最后一个块，因为 $j$ 区间颜色相同）颜色相同。

有两种情况：

1. $l\sim r-1$ 区间自己消，将第 $r$ 区间跟后面 $k$ 个一起消。

   $$dp_{l,r,k}=\max(dp_{l,r,k},dp_{l,r-1,0}+(b[r]+k)^2)$$
  
2. 枚举 $l\sim r-1$ 中与第 $r$ 区间颜色相同的块 $i$，就可以先消去 $i+1\sim r-1$ 块，这样 $i$ 和 $r$ 就成了一个块，再消去 $l\sim i$ 就可以了。

   $$dp_{l,r,k}=\max(dp_{l,r,k},dp_{l,i,k+b[r]}+dp_{i+1,r-1,0})$$

处理出来后答案就是 $dp_{1,n,0}$。

```cpp
#include<bits/stdc++.h>
#define endl char(10)
#define lowbit(x) x&(-x)
using namespace std;

typedef double db;
typedef long long ll;
typedef __int128 III;
const db eqs=1e-6;
const int inf=1e9;
void ll_cmax(ll &a,ll b){a=a>b?a:b;}
void ll_cmin(ll &a,ll b){a=a<b?a:b;}
void int_cmax(int &a,int b){a=a>b?a:b;}
void int_cmin(int &a,int b){a=a<b?a:b;}
bool db_eq(db a,db b){return fabs(a-b)<eqs;}
bool number(char ch){return ch>='0' && ch<='9';}
bool lowerchar(char ch){return ch>='a' && ch<='z';}
int sqlong(int n){int sq=sqrt(n)+1;return min(sq,n);}

const int MAXN=50+5,MAXM=1000+5;
int dp[MAXN][MAXN][MAXM],a[MAXN],a1[MAXN],b[MAXN],b1[MAXN],n; 

int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	int sum=0;
	for(int i=1;i<=n;i++) cin>>a1[i];
	for(int i=1;i<=n;i++) cin>>b1[i],sum+=b1[i];
	int cnt=0;
	for(int i=1;i<=n;i++)
	{
		if(a1[i]!=a1[i-1]) a[++cnt]=a1[i],b[cnt]=b1[i];
		else b[cnt]+=b1[i];
	}
	n=cnt;
	for(int i=1;i<=n;i++)
	{
		for(int l=1;l<=n-i+1;l++)
		{
			int r=l+i-1;
			for(int j=0;j<=sum;j++) int_cmax(dp[l][r][j],dp[l][r-1][0]+(b[r]+j)*(b[r]+j));
			for(int j=l;j<r;j++)
			{
				if(a[j]==a[r])
				{
					for(int k=0;k<=sum;k++) int_cmax(dp[l][r][k],dp[l][j][k+b[r]]+dp[j+1][r-1][0]);
				}
			}
		}
	}
	cout<<dp[1][n][0]<<endl;
	return 0;
}
//by Matrix_Power
```
