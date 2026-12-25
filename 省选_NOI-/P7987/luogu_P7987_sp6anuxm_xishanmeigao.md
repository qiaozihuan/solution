[题目传送门](https://www.luogu.com.cn/problem/P7987)

我们钦定所有分组 $(i,j)$ 形成的区间都是不相交或者互相包含的。即不存在类似 $(1,4),(2,3)$ 这样的分组。

不难发现，$j-i\in\{1,2\}$。因为若 $(i,i+3)$ 配对，则 $i+1,i+2$ 必定也可以配对，不符合极大的条件。

下面只考虑 $T=1$。

设 $f_{i,0/1}$ 表示 $i$ 和前面的点配对/不配对的最大体重，$W(i,j)$ 表示区间 $[i,j]$ 的体重和。

- 若 $i$ 不配对，设 $p$ 表示最大的位置满足 $a_i-a_p>K$，则 $[p+1,i-1]$ 的全部都要配对。如果该区间长度是偶数，相邻的配对即可， $f_{p,0/1}+W(p+1,i-1)\to f_{i,0}$。若是奇数，则单独考虑 $p+2$，$f_{p+1,1}+W(p+2,i-1)\to f_{i,0}$。
- 若 $i$ 配对。
  - 若配对 $i-1$，则 $f_{i-2,0/1}+y_{i-1}+y_i\to f_{i,1}$。
  - 若配对 $i-2$，设 $p$ 表示最大的位置满足 $a_{i-1}-a_p> K$。然后用类似 $i$ 不配对的转移去做。

$T=2$ 只需把 `max`变成 `min` 即可。

时间复杂度 $\mathcal{O}(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;

const int N=1e5+10;

int n,K,x[N],y[N];
int s[N],pre[N];
int f[N][2];

int W(int i,int j)
{
	if(i>j) return 0;
	return s[j]-s[i-1];
}

int main()
{
	// freopen("1.in","r",stdin);
	// freopen("1.out","w",stdout);

	int type;
	scanf("%d%d%d",&type,&n,&K);
	for(int i=1; i<=n; i++)
		scanf("%d%d",&x[i],&y[i]), s[i]=s[i-1]+y[i];

	for(int i=1; i<=n; i++)
	{
		int l=1,r=i-1,res=0;
		while(l<=r)
		{
			int mid=(l+r)>>1;
			if(x[i]-x[mid]>K) res=mid, l=mid+1;
			else r=mid-1;
		}
		pre[i]=res;
	}

	if(type==1)
	{
		for(int i=1; i<=n; i++)
		{
			if(i>1)
			{
				if(x[i]-x[i-1]<=K) f[i][1]=max(f[i-2][0],f[i-2][1])+y[i]+y[i-1];
				if(i>2 && x[i]-x[i-2]<=K)
				{
					int p=pre[i-1];
					if(p==i-3) f[i][1]=max(f[i][1],max(f[p][0],f[p][1])+y[i-2]+y[i]);
					else
					{
						int t=i-3-(p+1)+1;
						if(t&1) f[i][1]=max(f[i][1],f[p+1][1]+W(p+2,i-3)+y[i-2]+y[i]);
						else f[i][1]=max(f[i][1],max(f[p][0],f[p][1])+W(p+1,i-3)+y[i-2]+y[i]);
					}
				}
			}
			int p=pre[i];
			if(p+1>i-1) f[i][0]=max(f[p][0],f[p][1]);
			else
			{
				int t=i-1-(p+1)+1;
				if(t&1) f[i][0]=f[p+1][1]+W(p+2,i-1);
				else f[i][0]=max(f[p][0],f[p][1])+W(p+1,i-1);
			}
		}

		int ans=max(f[n][0],f[n][1]);
		printf("%d\n",s[n]-ans);
	}	
	else
	{
		memset(f,0x3f,sizeof(f));

		f[0][0]=f[0][1]=0;
		for(int i=1; i<=n; i++)
		{
			if(i>1)
			{
				if(x[i]-x[i-1]<=K) f[i][1]=min(f[i-2][0],f[i-2][1])+y[i]+y[i-1];
				if(i>2 && x[i]-x[i-2]<=K)
				{
					int p=pre[i-1];
					if(p==i-3) f[i][1]=min(f[i][1],min(f[p][0],f[p][1])+y[i-2]+y[i]);
					else
					{
						int t=i-3-(p+1)+1;
						if(t&1) f[i][1]=min(f[i][1],f[p+1][1]+W(p+2,i-3)+y[i-2]+y[i]);
						else f[i][1]=min(f[i][1],min(f[p][0],f[p][1])+W(p+1,i-3)+y[i-2]+y[i]);
					}
				}
			}
			int p=pre[i];
			if(p+1>i-1) f[i][0]=min(f[p][0],f[p][1]);
			else
			{
				int t=i-1-(p+1)+1;
				if(t&1) f[i][0]=f[p+1][1]+W(p+2,i-1);
				else f[i][0]=min(f[p][0],f[p][1])+W(p+1,i-1);
			}
		}

		int ans=min(f[n][0],f[n][1]);
		printf("%d\n",s[n]-ans);
	}	
	
	return 0;
}
```
