首先一次操作至少删去一半元素，所以 $k\leq\log n$。也就是 $k≤10$ 时答案才可能不为 $0$。

进一步发现一次操作相当于删去当前笛卡尔树上所有儿子数 $<2$ 的点（特别的，对于下标最小 / 最大的点，其不存在儿子才会被删去)。

理解的话就是考虑笛卡尔树的性质：中序遍历是原数列，且区间最大值等于 $\text{LCA}$。

于是我们考虑对笛卡尔树计数。容易发现下标最小 / 最大的点一定在根的两个不同子树里（或为根本身），于是考虑设 $f_{i,j,0/1}$，表示树大小为 $i$，操作了 $j$ 次后只剩下一个点，且有 $0/1$ 个边界点的方案数。

边界：$f_{0,0,0}=f_{0,0,1}=1$

转移比较麻烦，先设 $F_{i,j,op}=\sum\limits_{k=0}^j f_{i,k,op}$

考虑 $f_{i,j,0}$ 怎么转移，考虑 $j$ 是通过哪里得到的：

- 根节点最后被删（钦定其他所有点都在 $j$ 之前被删）:$f_{i,j,0}= \sum\limits_{k=0}^{i-1} f_{k,j-1,0}\times f_{i-k-1,j-1,0}\times \binom{i-1}{k}$

- 有儿子节点最后被删：$f_{i,j,0}= \sum\limits_{k=0}^{i-1} 2\times f_{k,j,0}\times F_{i-k-1,j-1,0}\times \binom{i-1}{k}$

转移中的组合数是分配权值的过程。

再考虑 $f_{i,j,1}$ 的转移：

容易发现由于存在边界点的缘故，当前根的其中一个子树被删空后，会使得根成为新的边界点，因此此时的根节点的被删时间就是没有边界点的子树的被删时间再加 $1$。

- 根节点最后被删（钦定其他所有点都在 $j$ 之前被删）:$f_{i,j,1}= \sum\limits_{k=0}^{i-1} F_{k,j-1,1}\times f_{i-k-1,j-1,0}\times \binom{i-1}{k}$

- 有儿子节点最后被删：$f_{i,j,1}= \sum\limits_{k=0}^{i-1} f_{k,j,1}\times F_{i-k-1,j-1,0}\times \binom{i-1}{k}$

最后再枚举两个子树的大小，统计答案：

$ans=\sum\limits_{i=0}^{n-1} F_{i,m,1}\times F_{n-i-1,m,1}\times \binom{n-1}{i}-F_{i,m-1,1}\times F_{n-i-1,m-1,i}\times \binom{n-1}{i}$

## Code

```cpp
#include<bits/stdc++.h>
#define N 1005
//#define gc() (iS==iT?(iT=(iS=ibuf)+fread(ibuf,1,SIZE,stdin),(iS==iT?EOF:*iS++)):*iS++)
#define gc() getchar()
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
const int inf=2e9;
const ll INF=4e18;
bool Memory_Begin;
namespace IO{const int SIZE=(1<<21)+1;char ibuf[SIZE],*iS,*iT,obuf[SIZE],*oS=obuf,*oT=oS+SIZE-1,c,qu[55];int f,qr;inline void flush(){fwrite(obuf,1,oS-obuf,stdout),oS=obuf;}inline void putc(char x){*oS++=x;if(oS==oT)flush();}template <class I>inline void read(I &x){for(f=1,c=gc();c<'0'||c>'9';c=gc())if(c=='-')f=-1;for(x=0;c<='9'&&c>='0';c=gc())x=x*10+(c&15);x*=f;}template <class I>inline void print(I x){if(!x)putc('0');if(x<0)putc('-'),x=-x;while(x)qu[++qr]=x%10+'0',x/=10;while(qr)putc(qu[qr --]);}inline void reads(string &s){s.clear();for(c=gc();(c<'a'||c>'z')&&(c<'A'||c>'Z')&&(c<'0'||c>'9');)c=gc();for(;(c>='a'&&c<='z')||(c>='A'&&c<='Z')||(c>='0'&&c<='9');c=gc())s.push_back(c);}struct Flusher_ {~Flusher_(){flush();}}io_flusher_;}
using IO::read;using IO::putc;using IO::print;using IO::reads;
ll updiv(ll x,ll y){return (x%y==0?x/y:x/y+1);}

int tid,T,n,m,mod;
int f[N][N][2],F[N][N][2],C[N][N];
void A(int &x,ll y){x=(x+y%mod);if(x>mod) x-=mod;if(x<0) x+=mod;}
void Sub(int i)
{
	F[i][0][0]=f[i][0][0];
	F[i][0][1]=f[i][0][1];
	for(int j=1;j<=m;j++)
	{
		F[i][j][0]=(F[i][j-1][0]+f[i][j][0])%mod;
		F[i][j][1]=(F[i][j-1][1]+f[i][j][1])%mod;
	}
}
bool Memory_End;
signed main()
{
//	freopen("lifetime.in","r",stdin);
//	freopen("lifetime.out","w",stdout);
	cerr<<"Memory: "<<(&Memory_Begin-&Memory_End)/1048576.0<<" MiB\n";
	read(n),read(m),read(mod);
	if(m>10) {print(0),putc('\n');return 0;}
	m++;
	C[0][0]=1;
	for(int i=1;i<=n;i++)
		for(int j=0;j<=i;j++)
			C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
	memset(f,0,sizeof(f));
	memset(F,0,sizeof(F));
	f[0][0][0]=f[0][0][1]=f[1][1][0]=f[1][1][1]=1;
	Sub(0),Sub(1);
	for(int i=2;i<=n;i++)
	{
		for(int j=1;j<=m;j++)
		{
			for(int k=0;k<i;k++)
			{
				A(f[i][j][0],(ll)f[k][j-1][0]*f[i-k-1][j-1][0]%mod*C[i-1][k]);
				A(f[i][j][0],(ll)2*f[k][j][0]*F[i-k-1][j-1][0]%mod*C[i-1][k]);
				A(f[i][j][1],(ll)F[k][j-1][1]*f[i-k-1][j-1][0]%mod*C[i-1][k]);
				A(f[i][j][1],(ll)f[k][j][1]*F[i-k-1][j-1][0]%mod*C[i-1][k]);
			}
		}
		Sub(i);
	}
	int ans=0;
	for(int i=0;i<n;i++)
	{
		A(ans,(ll)F[i][m-1][1]*F[n-i-1][m-1][1]%mod*C[n-1][i]);
		A(ans,-(ll)F[i][m-2][1]*F[n-i-1][m-2][1]%mod*C[n-1][i]);
	}
	print(ans),putc('\n');
	return 0;
}
```
