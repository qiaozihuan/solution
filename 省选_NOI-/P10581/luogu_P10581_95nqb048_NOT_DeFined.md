一种似乎与其他题解不太一样的做法？

首先有给定串作为子串的条件，自然考虑 kmp 自动机。

考虑刻画“恰好出现两次”，我们可以考虑给自动机分层。

具体地，我们将**自动机分三层**，对于第 $0,1$ 层,我们将尾节点的指针不指向当前层，改为将其指向下一层的对应位置，最后一层不指。

然后我们设计一个 dp。

设 $dp_{i,j}$ 表示当前串长度为 $i$，匹配到自动机上第 $j$ 个节点的方案数，转移考虑刷表:
$$
    dp_{i+1,k}=dp_{i.j} \times w
$$
其中 $k$ 为 $j$ 指出去的一条边，$w$ 为 $j$ 指向 $k$ 的方案数。

然后很明显可以矩阵加速。

统计答案考虑继续刻画条件，为自动机第 $1$ 层的最后一个节点和第 $2$ 层除了最后一个节点的其他节点 $dp$ 值之和。

因为我们可以以给定串为结尾，也可以在填一些字符，但是不能匹配三次，是不是很有道理。

Code：
```cpp
#include<bits/stdc++.h>
#define int long long
#define P(x, y) make_pair(x, y)
#define PII pair<int,int>
#define c(x) cout << #x << " = " << x << endl;
#define lowbit(x) x &- x
using namespace std;
const int inf=1e9,mod=998244353;
const int N=40;
struct Matrix{
	int n,m;
	int w[N*3][N*3];
	Matrix(int x,int y)
	{
		n=x,m=y;
		memset(w,0,sizeof w);
	}
	void build(int n)
	{
		for(int i=0;i<=n;i++) w[i][i]=1;
	}
	Matrix operator *(const Matrix &z)const
	{
		Matrix res(n,z.m);
		for(int i=0;i<=n;i++)
		{
			for(int j=0;j<=m;j++)
			{
				for(int k=0;k<=z.m;k++)
				{
					res.w[i][k]=(res.w[i][k]+w[i][j]*z.w[j][k]%mod)%mod;
				}
			}
		}
		return res;
	}
};
int n,p;
string s;
int lps[N*3],trans[N*3][30];
Matrix qpow(Matrix a,int b)
{
	Matrix res(3*p,3*p);
	res.build(3*p);
	for(;b;b>>=1)
	{
		if(b&1) res=res*a;
		a=a*a;
	}
	return res;
}
signed main()
{
 	std::ios::sync_with_stdio(false);
 	cin.tie(0);
	cin>>s>>n;
	
	trans[0][s[0]-'a']=1;
	p=s.size()+1;
	Matrix ans(p*3,p*3);
	for(int i=0;i<=2;i++)
	{
		ans.w[i*p][1+i*p]=1;
		ans.w[i*p][i*p]=25;
	}
	
	for(int i=1,len=0;i<=s.size();i++)
	{
		lps[i-1]=len;
		for(char c='a';c<='z';c++)
		{	
			if(i!=s.size()&&c==s[i])
			{
				trans[i][c-'a']=i+1;
				for(int j=0;j<=2;j++)
				{
					ans.w[i+j*p][i+1+j*p]++;
				}
			}
			else if(c!=s[i])
			{
				trans[i][c-'a']=trans[len][c-'a'];
				if(i!=s.size())
				{
					for(int j=0;j<=2;j++)
					{
						ans.w[j*p+i][j*p+trans[len][c-'a']]++;
					}
				}
				else
				{
					for(int j=0;j<2;j++)
					{
						ans.w[j*p+s.size()][(j+1)*p+trans[len][c-'a']]++;
					}
				}
			}
		}
		if(i!=s.size())
		{
			len=trans[len][s[i]-'a'];
		}
	}
	ans=qpow(ans,n);
	int cnt=0;
	for(int i=2*p-1;i<3*p-1;i++)
	{
		cnt=(cnt+ans.w[0][i])%mod;
	}
	cout<<cnt<<endl;
 	return 0;
}
```
