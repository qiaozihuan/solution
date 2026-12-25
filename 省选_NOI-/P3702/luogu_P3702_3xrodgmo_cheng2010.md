# 序列计数

考虑一个朴素的暴力 dp：

设 $f_{i,j}$ 为前 $i$ 个点，和对 $p$ 取模为 $j$ 时的方案数，**不考虑质数**。

设 $g_{i,j}$ 为前 $i$ 个点，和对 $p$ 取模为 $j$ 时的方案数，**只考虑合数**。

设 $cnt1_{i}$ 为 $1\sim m$ 中的数 $\mod p$ 后为 $i$ 的数的数量。

设 $cnt2_{i}$ 为 $1\sim m$ 中的数 $\mod p$ 后为 $i$ 的**合数**的数量。



转移：

$\displaystyle\ \sum_{i=1}^{n} \sum_{j=0}^{p-1} f_{i,j}=\sum_{k=0}^{p-1} f_{i-1,k} \times cnt1_{j-k}$

$\displaystyle\ \sum_{i=1}^{n} \sum_{j=0}^{p-1} g_{i,j}=\sum_{k=0}^{p-1} g_{i-1,k} \times cnt2_{j-k}$

时间复杂度：$O(np^2)$，显然爆炸。


考虑优化，~~我会矩阵快速幂！~~，其实有一个更优秀的做法。

发现，序列的与顺序无关，所以，显然的，前 $\lfloor \frac{n}{2} \rfloor$ 的答案与后 $\lfloor \frac{n}{2} \rfloor$ 的答案一模一样，所以，可以分治
地处理 $\lfloor \frac{n}{2} \rfloor$ 的答案再合并即可，注意特判 $n$ 为奇数的情况，时间：$O(p^2\log n +m)$，爆踩矩阵快速幂。

## code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e7+7;
const int Mod=20170408;
int f[2][107],g[2][107];
int n,m,p;
bool not_su[N];
int su[N],cnt;
int cnt1[N];
int cnt2[N];
inline void solve(int id,bool opt)
{
	if(id==1)
	{
		for(int i=0;i<p;i++) f[opt][i]=cnt1[i],g[opt][i]=cnt2[i];
		return;
	}
	solve(id>>1,opt^1);
	for(int i=0;i<p;i++) f[opt][i]=g[opt][i]=0;
	for(int i=0;i<p;i++)
	{
		for(int j=0;j<p;j++)
		{
			f[opt][i]+=f[opt^1][j]*1ll*f[opt^1][(p+i-j)%p]%Mod;
			f[opt][i]%=Mod;
			
			g[opt][i]+=g[opt^1][j]*1ll*g[opt^1][(p+i-j)%p]%Mod;
			g[opt][i]%=Mod;
		}
	}
	if(id&1)
	{
		for(int i=0;i<p;i++)
		{
			f[opt^1][i]=f[opt][i];
			g[opt^1][i]=g[opt][i];
			f[opt][i]=0;
			g[opt][i]=0;
		}
		for(int i=0;i<p;i++)
		{
			for(int j=0;j<p;j++)
			{
				f[opt][i]+=f[opt^1][j]*1ll*cnt1[(p+i-j)%p]%Mod;
				f[opt][i]%=Mod;
				
				g[opt][i]+=g[opt^1][j]*1ll*cnt2[(p+i-j)%p]%Mod;
				g[opt][i]%=Mod;
			}
		}
		
	}
}
int main()
{
	not_su[1]=1;
	cin>>n>>m>>p;
	for(int i=2;i<=m;i++)
	{
		if(!not_su[i])
		{
			su[++cnt]=i;
		}
		for(int j=1;j<=cnt;j++)
		{
			int v=su[j];
			if(i*1ll*v>m) break;
			not_su[i*v]=1;
			if(i%v==0) break;
		}
	}
	for(int i=1;i<=m;i++) cnt1[i%p]++,cnt2[i%p]+=not_su[i];
	solve(n,0);
	cout<<(f[0][0]-g[0][0]+Mod)%Mod;
}
```
