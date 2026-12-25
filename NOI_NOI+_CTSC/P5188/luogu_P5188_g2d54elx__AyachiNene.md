# 思路：
容易想到一个状压 dp，设 $f_{t,i,s}$ 表示时间为 $t$ 在 $i$ 点，食材的状态为 $s$ 的方案数，转移是容易的，枚举出边即可。看到这个数据提示我们用矩阵优化这个 dp，但发现一个问题，如果把状压的部分也计入矩阵，这个矩阵的大小就炸了。容易想到用容斥优化。每次枚举一个状态，用这个状态的 $1$ 的个数作为容斥系数，买东西的边必须是这个状态的子集，直接走不影响，发现刚好就容掉了。还有一个坑点就是时间不用刚好到 $t$，在矩阵里再记一个总和就行了。时间复杂度 $2^m n^3\log t$，$m$ 为物品的种数。
# Code:

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){x="";char ch=getch();while(!(ch>='a'&&ch<='z')&&!(ch>='A'&&ch<='Z'))ch=getch();while((ch>='a'&&ch<='z')||(ch>='A'&&ch<='Z')){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);putch(' ');write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
const int mod=5557;
struct matrix
{
	int a[51][51];
	matrix(){memset(a,0,sizeof a);}
	inline matrix operator*(const matrix &x)
	{
		matrix res;
		for(int i=0;i<51;i++)
			for(int j=0;j<51;j++)
				for(int k=0;k<51;k++) res.a[i][j]=(res.a[i][j]+a[i][k]*x.a[k][j])%mod;
		return res;
	}
}f,base;
int n,m,t;
int e[30][30];
int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<=m;i++)
	{
		int u,v;string s;
		read(v,u);read_s(s);
		for(int j=0;j<s.size();j++)
			if(s[j]=='B') e[u][v]|=1;
			else if(s[j]=='J') e[u][v]|=2;
			else if(s[j]=='M') e[u][v]|=4;
			else e[u][v]|=8;
	}
	read(t);
	int ans=0;
	for(int s=0;s<16;s++)
	{
		memset(base.a,0,sizeof base.a);memset(f.a,0,sizeof f.a);
		for(int i=1;i<=n;i++)
			for(int j=1;j<=n;j++)
			{
				if((s&e[i][j])==e[i][j]&&e[i][j]) base.a[j-1][n+i-1]=1;
				if(e[i][j]) base.a[n+j-1][n+i-1]=1;
			}
		f.a[0][n]=1;
		for(int i=1;i<=n;i++) base.a[n+i-1][i-1]=1;
		base.a[50][50]=base.a[n][50]=1;
		for(int p=t;p;p>>=1,base=base*base) if(p&1) f=f*base;
		ans=(ans+(__builtin_popcount(s)&1?-1:1)*(f.a[0][n]+f.a[0][50])+mod)%mod;
	}
	write(ans);
	flush();
	return 0;
}
```
