模拟赛的第三题，赛时切出来了。

首先要去掉 $0$ 对答案的影响：找到所有数字出现次数中最大的 $2^k$ 的公因子，那么答案包含 $k$ 个 $0$。

然后我们考虑不含零、答案没有负数的情况，直接进行因式分解，每次找到当前多项式中除常数项外指数最小的项，其指数就是原始集合中下一个最小元素。

如果答案含有负数，那么我们需要找到一个 $S$ 使得：
$$\prod_{s\in S}(1+t^{s})=\sum\limits^{n}_{i=1}F_i\times t^{E_i}$$

注意到我们有：
$$1+t^{-x}=t^{-x}(1+t^x)$$

我们定义 $m=\min E$，那么（因为 $\min E=\sum\limits_{s\in S,s<0}s$）：
$$t^m\prod_{s\in S}(1+t^{\left|s\right|})=\sum\limits^{n}_{i=1}F_i\times t^{E_i}$$

即：

$$\prod_{s\in S}(1+t^{\left|s\right|})=\sum\limits^{n}_{i=1}F_i\times t^{E_i-m}$$

那么我们按照答案全为正数的方式进行因式分解，得到答案的绝对值，我们设这个多重集合为 $A$。

接下来我们需要让 $m=\sum\limits_{s\in S,s<0}s$，要求我们把 $A$ 划分成两部分，使得一部分和为 $\left| m\right|$。写一个从最小值到最大值的背包 $\texttt{DP}$，输出答案时，我们从大到小枚举，判断这个值能否被选为负数即可。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define fi(x) (x).first
#define se(x) (x).second
using namespace std;
const int N=10005,M=65,MOD=998244353;
int n,m,C[N],F[M][N];
pair<int,int>A[N],B[N];
vector<int>ans;
map<int,int>mp;
void solve(int x,int y)
{
    if(x<1) return ;
    for(int i=se(B[x]);i>=0;i--)
        if(mp.find(fi(A[y])+fi(B[x])*i)!=mp.end())
		{
            int to=mp[fi(A[y])+fi(B[x])*i];
            if(!F[x-1][to]) continue;
            for(int j=1;j<=i;j++) ans.push_back(-fi(B[x]));
            for(int j=1;j<=se(B[x])-i;j++) ans.push_back(fi(B[x]));
            return solve(x-1,to);
        }
}
int gcd(int x,int y)
{
	return y==0?x:gcd(y,x%y);
}
signed main()
{
	int T,asd=0;
	scanf("%lld",&T);
	while(T--)
	{
		n=m=0;
		scanf("%lld",&n);
		mp.clear(),ans.clear();
		for(int i=1;i<=n;i++)
			C[i]=0,A[i]={0,0},B[i]={0,0};
		for(int i=0;i<=n;i++)
			for(int j=0;j<=60;j++)
				F[j][i]=0;
		for(int i=1;i<=n;i++)
			scanf("%lld",&fi(A[i]));
		int xm=1e15;
		for(int i=1;i<=n;i++)
		{
			scanf("%lld",&se(A[i]));
			xm=min(xm,gcd(se(A[i]),1ll<<50));
		}
		int k=log2(xm);
		for(int i=1;i<=n;i++)
			se(A[i])/=xm;
		sort(A+1,A+1+n);
		int minn=fi(A[1]),sz=0;
		for(int i=1;i<=n;i++)
			mp[fi(A[i])]=i;
		C[1]=1;
		for(int i=1;i<=n;i++)
		{
			if(C[i]<se(A[i]))
			{
				int x=fi(A[i])-minn;
				++m,fi(B[m])=x;
				while(C[i]<se(A[i]))
				{
					++se(B[m]),++sz;
					for(int k=n;k>=1;k--)
						if(C[k])
							C[mp[fi(A[k])+x]]+=C[k];
				}
			}
		}
		F[0][mp[0]]=1;
		for(int i=1;i<=m;i++)
			for(int j=1;j<=n;j++)
			{
				if(!F[i-1][j]) continue;
				for(int k=0;k<=se(B[i]);k++)
				{
					int to=mp[fi(A[j])-fi(B[i])*k];
					F[i][to]|=F[i-1][j];
				}
			}
		solve(m,1);++asd;
		printf("Case #%lld: ",asd);
		for(int d=1;d<=k;d++) ans.push_back(0);
		sort(ans.begin(),ans.end());
		for(int v:ans)
			printf("%lld ",v);
		putchar('\n');
	}
	return 0;
}
```
