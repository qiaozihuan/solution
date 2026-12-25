这题首先难点是读懂题目想要干什么。有两个比较容易读假的点，一个是什么叫作可看见的树，这个其实要看到数据范围那里才能看懂，但是我一开始没读那里，所以一直无法理解。这个的意思是点 $(x,y)$ 能被 $(1,1)$ 看见，当且仅当连接 $(1,1)$ 和 $(x,y)$ 两点的线段上不存在一个整点。这个可以根据 [P1447 能量采集](https://www.luogu.com.cn/problem/P1447) 的经典结论转化为 $\gcd(x-1,y-1)$ 恰好为 $1$。

第二个比较容易读假的点是，它跳跃 $P$ 颗树，并非一下跳过去的，而是一颗一颗跳过去的。

这两点读懂后，就可以开始模拟了。由于题目保证了跳跃次数不超过 $3\times 10^8$ 次，所以我们只要写一个 $O(1) \gcd$ 即可。所以我们直接上基于值域预处理的快速 $\gcd$ 就行了，那就是这题了 [P5435](https://www.luogu.com.cn/problem/P5435)。

一个卡常：我们递归去生成这个图的时候，不要去递归最后一层，即 $P=1$ 的那一层，我们可以在处理 $P=2$ 的时候顺便把这个处理了，减小递归开销。

所以感觉这题主要难点在于读题。读完题以后就是两个 trick 拼起来。就很简单了。

:::info[代码]
```cpp
bool M1;
#include <bits/stdc++.h>
using namespace std;
#define XY cerr<<"XY"<<endl
#define MKF cerr<<"MKF"<<endl
#define CONNECT_BASE(x,y) x##y
#define CONNECT(x,y) CONNECT_BASE(x,y)
#define DEBUG_BASE(x) cerr<<#x<<"="<<x<<' '
#define DEB_1(x) DEBUG_BASE(x)
#define DEB_2(x,y) DEB_1(x),DEB_1(y)
#define DEB_3(x,y,z) DEB_1(x),DEB_2(y,z)
#define DEB_4(a,b,c,d) DEB_1(a),DEB_3(b,c,d)
#define DEB_5(a,b,c,d,e) DEB_1(a),DEB_4(b,c,d,e)
#define DEB_6(a,b,c,d,e,f) DEB_1(a),DEB_5(b,c,d,e,f)
#define COUNT_BASE(_1,_2,_3,_4,_5,_6,x,...) x
#define COUNT(...) COUNT_BASE(__VA_ARGS__,6,5,4,3,2,1,0)
#define D(...) cerr<<"[In Line "<<__LINE__<<"]: ",CONNECT(DEB_,COUNT(__VA_ARGS__))(__VA_ARGS__),cerr<<endl
#define NAME(x) #x
#define INNAME(x) NAME(x)
#define uni(x,y) uniform_int_distribution<int>(x,y)(rng)
#define unl(x,y) uniform_int_distribution<ll>(x,y)(rng)
#define unr(x,y) uniform_real_distribution<double>(x,y)(rng)
#define look_time cerr<<(double)clock()/CLOCKS_PER_SEC<<endl
#define look_memory cerr<<abs(&M1-&M2)/1024.0/1024.0<<endl
// #define int long long
#define F(i,a,b) for(int i=(a),i##end=(b);i<=(i##end);++i)
#define UF(i,a,b) for(int i=(a),i##end=(b);i>=(i##end);--i)
#define pb(x) push_back(x)
#define gc() getchar()
#define ret return
#define pc putchar
#define popcount(x) __builtin_popcount(x)
using ll=long long;
using lll=__int128;
using PII=pair<int,int>;
using uint=unsigned;
using db=double;
using DB=long double;
mt19937 rng(time(NULL));
inline void init();
inline void IO();

const int maxn=5e4+7;
const int M=3;
const int B=303;

int tot;
int prime[maxn],f[maxn][M+1],ggcd[B][B];
bool vis[maxn];

int ans=0;
int dx[]={0,0,-1,1};
int dy[]={-1,1,0,0};

bool M2;

inline int gcd(int a,int b)
{
	if(!a||!b) ret a+b;
	if(a<B&&b<B) ret ggcd[a][b];
	int ans=1;
	F(i,1,M)
	{
		int d=1;
		if(f[a][i]<B) d=ggcd[f[a][i]][b%f[a][i]];
		else if(b%f[a][i]==0) d=f[a][i];
		b/=d;
		ans*=d;
	}
	ret ans;
}

inline void dfs(int x,int y,int siz,int dir)
{
	if(siz==1)
	{
		int nx=x+dx[dir],ny=y+dy[dir];
		if(gcd(nx-1,ny-1)==1) ans++;
		ret; 
	}
	int nx=x;
	int ny=y;
	F(i,1,siz)
	{
		nx+=dx[dir];
		ny+=dy[dir];
		if(gcd(nx-1,ny-1)==1) ans++;
	}
	int siz2=siz>>1;
	
	if(dir==0)
	{
		int Nx=nx,Ny=ny;
		F(i,1,siz2)
		{
			nx--;
			ny--;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,0);
		dfs(nx,ny,siz2,2);
		nx=Nx;
		ny=Ny;
		F(i,1,siz2)
		{
			nx++;
			ny--;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,0);
		dfs(nx,ny,siz2,3);
	}
	else if(dir==1)
	{
		int Nx=nx,Ny=ny;
		F(i,1,siz2)
		{
			nx--;
			ny++;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,1);
		dfs(nx,ny,siz2,2);
		nx=Nx,ny=Ny;
		F(i,1,siz2)
		{
			nx++;
			ny++;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,1);
		dfs(nx,ny,siz2,3);
	}
	else if(dir==2)
	{
		int Nx=nx,Ny=ny;
		F(i,1,siz2)
		{
			nx--;
			ny--;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,0);
		dfs(nx,ny,siz2,2);
		nx=Nx,ny=Ny;
		F(i,1,siz2)
		{
			nx--;
			ny++;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,1);
		dfs(nx,ny,siz2,2);
	}
	else
	{
		int Nx=nx,Ny=ny;
		F(i,1,siz2)
		{
			nx++;
			ny--;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,0);
		dfs(nx,ny,siz2,3);
		nx=Nx,ny=Ny;
		F(i,1,siz2)
		{
			nx++;
			ny++;
			if(gcd(nx-1,ny-1)==1) ans++;
		}
		dfs(nx,ny,siz2,1);
		dfs(nx,ny,siz2,3);
	}
}

inline void mian()
{
//	freopen("1.out","w",stdout);
	int m,n,f,las=0;
	cin>>m>>n>>f;
	F(i,1,f)
	{
		int x,y,siz;
		cin>>x>>y>>siz;
		swap(x,y);
		if(gcd(x-1,y-1)==1) ans++;
		dfs(x,y,siz,0);
		las=ans;
	}
	cout<<ans<<endl;
}

signed main()
{
	cin.tie(0) -> sync_with_stdio(0);
	int T=1;
//	 IO();
	// #define multitest 1
#ifdef multitest
	cin>>T;
#endif
	while(T--) init(),mian();
	look_time;
	look_memory;
	return 0;
}

inline void init()
{
	int cnt=0;
	vis[0]=vis[1]=1;
	f[1][1]=f[1][2]=f[1][3]=1;
	F(i,2,maxn-1)
	{
		if(!vis[i])
		{
			prime[++tot]=i;
			f[i][1]=f[i][2]=1;
			f[i][3]=i;
		}
		for(int j=1;j<=tot&&i*prime[j]<maxn;j++)
		{
			int t1=i*prime[j],t2=f[i][1]*prime[j];
			vis[t1]=1;
			if(t2<f[i][2])
			{
				f[t1][1]=t2;
				f[t1][2]=f[i][2];
				f[t1][3]=f[i][3];
			}
			else if(t2<f[i][3])
			{
				f[t1][1]=f[i][2];
                f[t1][2]=t2;
                f[t1][3]=f[i][3];
			}
			else
			{
				f[t1][1]=f[i][2];
                f[t1][2]=f[i][3];
                f[t1][3]=t2;
			}
			if(i%prime[j]==0) break;
		}
	}
	F(i,1,B-1)
	{
		ggcd[0][i]=ggcd[i][0]=i;
		F(j,1,i) ggcd[i][j]=ggcd[j][i]=ggcd[j][i%j];
	}
}

#define FILEIO squirrel
inline void IO()
{
#ifdef FILEIO
	freopen(INNAME(FILEIO)".in","r",stdin),freopen(INNAME(FILEIO)".out","w",stdout);
#endif
}
/*
4000 4000 1
1264 2333 8
*/
```
:::
