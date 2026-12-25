这题很明显是数位 DP。可以设 $dp_{i,j,A,B,k}$ 表示处理到第 $i$ 位，前面有 $j$ 个 $6$ 或 $9$，前前位是 $A$，前位是 $B$，$k$ 是是否已经符合了连续三个的要求的方案数。然后按照题意转移即可。

但是 $N \le 50$，所以结果最大 $10^{50}$，`__int128` 都存不下，所以要打高精度，如果压位的话 3 个 `long long` 就存得下，只需要实现加法和输出也是非常简单。

然后代码里压位高精度进位直接写的 `1e18` 导致产生神秘浮点数运算，调了半天，改成变量就对了。
:::success[code]
```cpp
//#pragma comment(linker, "/STACK:1024000000,1024000000")
//#pragma GCC optimize("Ofast","inline")
#include<bits/stdc++.h>
#define int long long
#define re register 
using namespace std;
const int maxn=1e6+5,inf=1e18;
struct BIG
{
	int a[4];
};
BIG make_BIG(int x)
{
	BIG A;
	A.a[0]=A.a[1]=A.a[2]=A.a[3]=0;
	A.a[3]=x;
	return A;
}
BIG operator + (BIG A,int B)
{
	A.a[3]+=B;
	while(A.a[3]>=inf)A.a[3]-=inf,A.a[2]+=1;
	while(A.a[2]>=inf)A.a[2]-=inf,A.a[1]+=1;
	return A;
}
BIG operator + (int A,BIG B)
{
	return B+A;
}
BIG operator + (BIG A,BIG B)
{
	A.a[1]+=B.a[1],A.a[2]+=B.a[2],A.a[3]+=B.a[3];
	while(A.a[3]>=inf)A.a[3]-=inf,A.a[2]+=1;
	while(A.a[2]>=inf)A.a[2]-=inf,A.a[1]+=1;
	return A;
}
BIG c[51][51][11][11][2];
bool vis[51][51][11][11][2];
int n,m;
BIG dp(int x,int t,int A,int B,bool yep)
{
	if(x>n)
	{
		if(yep && t>=m)return make_BIG(1);
		return make_BIG(0);
	}
	if(vis[x][t][A][B][yep])return c[x][t][A][B][yep];
	vis[x][t][A][B][yep]=1;
	int st=0;
	if(x==1)st=1;
	for(int i=st;i<=9;i++)
	{
		int C=i;
		bool yep2=yep;
		if(C)yep2|=(((A*A+B*B)%C)==6 || ((A*A+B*B)%C)==9);
		yep2|=((A+B+C)==6 || (A+B+C)==9);
		if(x<3)yep2=0;
		c[x][t][A][B][yep]=c[x][t][A][B][yep]+dp(x+1,t+(i==9 || i==6),B,C,yep2);
	}
	return c[x][t][A][B][yep];
}
int a[maxn];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	BIG ans=dp(1,0,0,0,0);
	int t=0;
	while(ans.a[3])
	{
		a[++t]=ans.a[3]%10;
		ans.a[3]/=10;
	}
	t=18;
	while(ans.a[2])
	{
		a[++t]=ans.a[2]%10;
		ans.a[2]/=10;
	}
	t=36;
	while(ans.a[1])
	{
		a[++t]=ans.a[1]%10;
		ans.a[1]/=10;
	}
	int u=0;
	for(int i=t;i>=1;i--)
	{
		if(a[i])u=1;
		if(u)cout<<a[i];
	}
	if(!u)cout<<0;
    return 0;
}
/*
*/
```

:::
