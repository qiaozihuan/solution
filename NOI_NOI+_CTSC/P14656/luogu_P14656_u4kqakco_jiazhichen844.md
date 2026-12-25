首先注意到 $22309287=3\times 7\times 11\times 13\times 17\times 19\times 23$，所以只需求出模每个小质数意义下的答然后 crt 合并即可。

考虑在模 $p$ 意义下怎么做，先假定 $n$ 中操作分别进行了 $a_1,a_2,\cdots,a_n$ 次，则排列操作的方案数为 $\binom{\sum a_i}{a_1,a_2,\cdots,a_n}$，注意到根据 lucas 定理，可以将他们全拆成 $p$ 进制并将每一位的组合数乘起来。

考察 $a$ 需要满足的限制，首先将矩形拆成四个前缀，对于每个前缀即要求 $0\le a_i\le c_i,\sum a_ix_i\le x,\sum a_iy_i\le y$，求 $\binom{\sum a_i}{a_1,a_2,\cdots,a_n}$ 之和。

根据上面的分析，不妨在 $p$ 进制下作数位 dp，从低位往高位考虑（因为要考虑进位），设 $f_{i,S,j,k}$ 为考虑低 $i$ 位，$a_1,\cdots,a_n,\sum a_ix_i,\sum a_iy_i$ 中集合 $S$ 中的数在低 $i$ 位的取值大于对应限制（$c_1,\cdots,c_n,x,y$）在低 $i$ 位的取值，$\sum a_ix_i$ 向上进位了 $j$，$\sum a_iy_i$ 向上进位了 $k$，此时低 $i$ 的组合数之积的和，转移就枚举 $a_1,\cdots,a_n$ 在这一位的取值即可，复杂度 $O(2^n\log_pVp^4)$，常数有 $j,k$ 的 $16$ 倍，$S$ 中后两个数的 $4$ 倍，枚举这一位时的 $\frac 1{24}$ 倍，然后还要对每个 $p$ 加起来，经过一定的卡常可以通过模拟赛时的版本（6s）。

洛谷上的版本保证 $(x_i,y_i,c_i)$ 随机生成，此时基本可以肯定存在 $1\sim 2$ 个 $i$ 满足 $c_ix_i>10^{18}$ 或 $c_iy_i>10^{18}$，此时在状态中就不用记录 $i$ 是否大于限制，可以有 $\frac 12$ 的常数，应该可以跑进 3s，但由于代码不是很好写，所以这部分咕了。

以下给出可以跑进 6s 的代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int p[7]={3,7,11,13,17,19,23},maxd[7]={38,22,18,17,15,15,14};
int C[7][25][25],g[25][25][25][25],h[1<<4][25][25][25][25],b[105][105][1<<2];
int f[7][40][1<<6][4][4],ans[7];
int ax[40],ay[40],ac[4][40];
int gx[4],gy[4];
long long c[4];
const int mod=22309287;
inline void Add(int &x,int y,const int mod){((x+=y)>=mod)?(x-=mod):0;}
int pw(int a,int b,const int mod)
{
	int ans=1;
	while(b)
	{
		if(b&1)
			ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
void solve(long long x,long long y,int k)
{
	if(x<0||y<0)
		return;
	memset(f,0,sizeof(f));
	for(int i=0;i<7;i++)	
	{
		for(int j=1;j<=maxd[i];j++)
			ax[j]=ay[j]=ac[0][j]=ac[1][j]=ac[2][j]=ac[3][j]=0;
		int md=maxd[i];
		long long cc=0,xx=x,yy=y;
		while(xx)
		{
			ax[++cc]=xx%p[i];
			xx/=p[i];
		}
		cc=0;
		while(yy)
		{
			ay[++cc]=yy%p[i];
			yy/=p[i];
		}
		for(int j=0;j<4;j++)
		{
			long long kk=c[j];
			cc=0;
			while(kk)
			{
				ac[j][++cc]=kk%p[i];
				kk/=p[i];
			}
		}
		for(int t0=0;t0<p[i];t0++)
			for(int t1=0;t0+t1<p[i];t1++)
				for(int t2=0;t0+t1+t2<p[i]&&t2<=c[2];t2++)
					for(int t3=0;t0+t1+t2+t3<p[i]&&t3<=c[3];t3++)
						g[t0][t1][t2][t3]=C[i][t0+t1][t0]*C[i][t0+t1+t2][t2]%p[i]*C[i][t0+t1+t2+t3][t3]%p[i];
		f[i][0][63][0][0]=1;
		for(int j=1;j<=md;j++)
		{
			for(int k=0;k<(1<<4);k++)
			{
				bool flag=0;
				for(int kk=k;kk<(1<<6);kk+=(1<<4))
					for(int dx=0;dx<4;dx++)
						for(int dy=0;dy<4;dy++)
							if(f[i][j-1][kk][dx][dy])
								flag=1;
				if(!flag)
					continue;
				for(int t0=0;t0<p[i];t0++)
					for(int t1=0;t0+t1<p[i];t1++)
						for(int t2=0;t0+t1+t2<p[i]&&t2<=c[2];t2++)
							for(int t3=0;t0+t1+t2+t3<p[i]&&t3<=c[3];t3++)
							{
								int s=k;
								if(t0<ac[0][j])s=s^(~s&1);if(t0>ac[0][j])s=s^(s&1);
								if(t1<ac[1][j])s=s^(~s&2);if(t1>ac[1][j])s=s^(s&2);
								if(t2<ac[2][j])s=s^(~s&4);if(t2>ac[2][j])s=s^(s&4);
								if(t3<ac[3][j])s=s^(~s&8);if(t3>ac[3][j])s=s^(s&8);
								h[k][t0][t1][t2][t3]=s;
							}
			}
			for(int px=0;px<(p[i]<<2);px++)
				for(int py=0;py<(p[i]<<2);py++)
					for(int k=0;k<4;k++)
					{
						int s=(k<<4);
						if(px%p[i]<ax[j])s=s^(~s&16);if(px%p[i]>ax[j])s=s^(s&16);
						if(py%p[i]<ay[j])s=s^(~s&32);if(py%p[i]>ay[j])s=s^(s&32);
						b[px][py][k]=s;
					}
			for(int k=0;k<(1<<6);k++)
				for(int dx=0;dx<4;dx++)
					for(int dy=0;dy<4;dy++)
						if(f[i][j-1][k][dx][dy])
						{
							for(int t0=0;t0<p[i];t0++)
								for(int t1=0;t0+t1<p[i];t1++)
									for(int t2=0;t0+t1+t2<p[i]&&t2<=c[2];t2++)
										for(int t3=0;t0+t1+t2+t3<p[i]&&t3<=c[3];t3++)
										{
											int px=t0*gx[0]+t1*gx[1]+t2*gx[2]+t3*gx[3]+dx,py=t0*gy[0]+t1*gy[1]+t2*gy[2]+t3*gy[3]+dy;
											int s=h[k&15][t0][t1][t2][t3]^b[px][py][k>>4];
											Add(f[i][j][s][px/p[i]][py/p[i]],f[i][j-1][k][dx][dy]*g[t0][t1][t2][t3]%p[i],p[i]);
										}
						}
		}
		if(k==1)
			Add(ans[i],f[i][md][63][0][0],p[i]);
		else
			Add(ans[i],p[i]-f[i][md][63][0][0],p[i]);
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int n;
	cin>>n;
	for(int i=0;i<n;i++)
		cin>>gx[i]>>gy[i]>>c[i];
	for(int i=0;i<7;i++)
		for(int j=0;j<p[i];j++)
		{
			C[i][j][0]=C[i][j][j]=1;
			for(int k=1;k<j;k++)
				C[i][j][k]=(C[i][j-1][k]+C[i][j-1][k-1])%p[i];
		}
	int q;
	cin>>q;
	for(int i=1;i<=q;i++)
	{
		for(int j=0;j<7;j++)
			ans[j]=0;
		long long lx,ly,rx,ry;
		cin>>lx>>rx>>ly>>ry;
		solve(rx,ry,1),solve(lx-1,ry,-1),solve(rx,ly-1,-1),solve(lx-1,ly-1,1);
		int tot=0;
		for(int j=0;j<7;j++)
			Add(tot,ans[j]*(mod/p[j])%mod*pw(mod/p[j]%p[j],p[j]-2,p[j])%mod,mod);
		cout<<tot<<"\n";
	}
}
```
