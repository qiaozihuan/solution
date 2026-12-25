#### 前言

题面差评。

#### 思路

严格对称你可以只看 $\frac{1}{4}$，然后 $n$ 除四，$l_i$ 除二。完事之后你来看状态，先不考虑 $n$，只考虑阶梯，这个阶梯首先有 $l_i$ 行，第一行是 $l_i$ 个，然后非严格递减，要求最后的一行个数也要 $\ge 1$，最大的一个其实是 $M = \binom{9}{18} = 48620$，也就是 $18$ 个空位，然后 $9$ 个位置是减一，九个位置是取值。

不过总状态其实是有 $66198$ 种转态，原因是因为第一个位置是随便的，而这些你要单独存。

考虑直接暴力两边转是 $M^2nh$ 左右的，大概就是 $f_{i,j,s}$ 表示考虑前 $i$ 层，用了 $j$ 个石块，然后这里的状态是 $s$ 的方案数，然后暴力枚举下一个转移的状态，看能不能转，转过去的代价。

考虑下一个必须是一个子集，考虑高维后缀和，当然你也可以从上往下跑这样是高维前缀和。

然后你提前对于每个状态预处理转移，有两种转移：

1. 行列不变，少一个数，这个你看减一会不会不合法即可。
2. 行变为 $i$，此时你取前 $i$ 个，设 $d_j$ 表示第 $j$ 行有多长，每一个 $d_j$ 与 $i$ 取最小值放，然后可以转移到这里。

实现的时候呢，先从 $l_{i-1}$ 转移到 $l_i$，然后在高维后缀和即可。

注意枚举顺序必须从后往前！因为你让 $d_i-1$ 然后 $d_{i+1}-1$ 不一定可以，但反过来却**有可能可以**，所以不能随心所欲，望周知。

然后没了，复杂度 $O(nMlh)$，但是超小常数轻松通过。

对了，关于实现将阶梯状态压缩成点你可以用一个十一进制数存下来，然后就会跑的很快。

**code**
```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
using namespace __gnu_pbds;
using namespace std;
#define ll unsigned long long
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;//,mod = 147744151;
const int N = 255,O = 66198+10,M = 13,mod = 1e9+7;
int n,h,l[M],x,y,a[M],cnt,S[O],ans;
int nxt[M][O],Nxt[M][O],f[N][O],g[N][O],lt[M],rt[M];
gp_hash_table<ll,int>mp;
ll ly,pw[M];
int len[O];
inline void Mod(int &x,int y){ x += y; if(x >= mod) x -= mod; }
void dfs(int x,ll y,int z,int k)
{
	if(z > n) return;
	if(x > k)
	{
		cnt++; mp[y] = cnt; len[cnt] = z;// cout<<y<<" *** "<<cnt<<'\n';
		if(!lt[k]) lt[k] = cnt; rt[k] = cnt;
	//	for(int j = 1;j <= x;j++) v[cnt].push_back(a[j]);
		for(int i = 1;i <= k;i++)//变成l=i的 
		{
			ly = 0;
			for(int j = 1;j <= i;j++) ly += pw[j]*min(i,a[j]);
			Nxt[i][cnt] = mp[ly];//直接删掉那些
			//cout<<cnt<<" "<<mp[ly]<<" &* "<<i<<" "<<k<<" "<<ly<<'\n';
		} a[k+1] = -100;
		for(int j = 2;j <= k;j++)
			if(a[j] > 1 && a[j]-1 >= a[j+1]) nxt[j][cnt] = mp[y-pw[j]];//这是在保持长度不变的更改
		return;
	}
	for(int i = 1;i <= a[x-1];i++)
		a[x] = i,dfs(x+1,y+i*pw[x],z+i,k);
}
signed main()
{
//	freopen("score4.in","r",stdin);
//	freopen("score.out","w",stdout);
	read(n),read(h); 
	if(n%4!=0){ print(0); flush(); return 0;}
	n /= 4; pw[0] = 1;
	for(int i = 1;i <= 10;i++) pw[i] = pw[i-1]*11;
	for(int i = 1;i <= h;i++)
	{
		read(l[i]); l[i] /= 2;
		if(i == 1)
		{
			for(int j = 1;j <= l[i];j++) a[1] = j,dfs(2,j*pw[1],j,j);
			for(int j = lt[l[i]];j <= rt[l[i]];j++)
				f[len[j]][j] = 1;//初值 
		}
		else
		{
			for(int j = 0;j <= n;j++)
			{
				for(int z = lt[l[i]];z <= rt[l[i]];z++) S[z] = 0;
				for(int z = lt[l[i-1]];z <= rt[l[i-1]];z++)
					Mod(S[Nxt[l[i]][z]],f[j][z]),f[j][z] = 0;
			//	for(int k = 2;k <= l[i];k++) 不能这样是因为后面的数会影响前面的数，比如你可能不能i -1 然后 i+1 -1，但是反过来可以 
				for(int k = l[i];k >= 2;k--)
					for(int z = rt[l[i]];z >= lt[l[i]];z--)
						if(nxt[k][z]) Mod(S[nxt[k][z]],S[z]);
				for(int z = lt[l[i]];z <= rt[l[i]];z++)
					if(j+len[z] <= n) Mod(g[j+len[z]][z],S[z]);
			}
			for(int j = 0;j <= n;j++)
				for(int z = lt[l[i]];z <= rt[l[i]];z++)
					f[j][z] = g[j][z],g[j][z] = 0;
		}
	} ans = 0;
	for(int z = lt[l[h]];z <= rt[l[h]];z++) Mod(ans,f[n][z]);
	print(ans); flush();
	return 0;
}
```
