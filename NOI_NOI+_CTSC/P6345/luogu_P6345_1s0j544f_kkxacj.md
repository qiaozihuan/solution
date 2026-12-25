#### 前言

本来想放加强版到模拟赛的，因不可抗因数被毙了。

都这样了那就写篇题解吧。

#### 思路

容易发现一个位置的存水量等于前缀最大值与后缀最大值的最小值减当前位置的高度，当然如果比它小这里就不能存水。

注意到如果我们知道了最大值在哪，那么我们就可以知道最小值在哪一边了，我们在两边从大到小枚举后缀最大值即可。

不过容易发现把最大值放在第一个是没影响的，所以我们就可以朴素 DP 了，大概就是枚举下一个最大的柱子高度，然后两个之间的间距，还有就是接的雨滴数量，为了方便计算雨滴数量，我们可以统计每个位置的后缀最大值是多少，最后输出答案时用后缀最大值的总和减去原来的柱子总和即可，转移的时候注意一些边界条件。

$\frac{n^3\times h}{\omega }$ 与 $\frac{n^2\times h^2}{\omega }$ 做法可以参考原题题解，这里不再叙述。

注意到上述做法的瓶颈在于枚举的状态数太多，我们考虑能不能换一个枚举方式把其中一维放进转移里面去。

考虑类似染色的方法，给每个位置染一个颜色（也就是高度），我们不在枚举间距，而是看最后一位的高度是多少，转移就是继承或者选一个更小的数，$f_{i,j}$ 表示考虑了前 $i$ 位，然后前面柱子的总和为 $j$ 时是否可行，可行的话最小能放置的柱子高度为$f_{i,j}$，根据题目我们需要在第一个位置放上最大值然后在赋初值，假设 $a_i$ 升序排序初值就是 $f_{2,a_n+a_{n-1}} = a_{n-1}$。

然后考虑转移，转移小的柱子必须有一个先决条件，假设从 $f_{i,j}$ 转移到 $f_{i+1,z}$，那么高度 $> z$ 的柱子必须 $\le i$ 个，同时至少有一个柱子高度为 $z$，原因显然，不然我放置不了，而转移大小一样的就可以直接转，前面满足后面也满足。

还有个问题就是为什么只记最小值是对的，注意到记小的唯一可能就是有一些高度取不到了，举个例子，比如 $7,3,3,5$，但我们调换一下位置不就好了，$7,5,3,3$ 是一个合法序列，如果又没有 $7,5,3$，假设是 $7,7,1$，那么 $7,7,3,1$ 也可行，反正我们只关心总和，一直走下去会发现一定有一次会成功，所以对于每个 $f_{i,j}$ 记录最小的高度是没问题的。

然后复杂度分析，外层枚举是 $n^2h$ 的，内层优化枚举顺序每次向下转移必定有一个 $f_{i,j}$ 值变小，最多变 $h$ 次，复杂度 $nh^2$，而不向下转移每一次是 $nh$ 的，然后有 $n$ 次也是 $n^2h$。所以总复杂度 $\operatorname{O}\left(nh\times \left(n+h\right) \right)$，空间 $nh$，十分优秀。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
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
using namespace IO;
const int N = 710,M = 710,Z = 710*710;
int n,a[N],o,v[M],o2,mx[M],f[2][Z],o1,v2[Z],v3[Z],sum,z1,x,y,st[M],cnt,ny;
//放了前i个位置，总和为j时是合法，合法时最右边的颜色就为f_{i,j} 
signed main()
{
//	freopen("cup50.in","r",stdin);
//	freopen("cup50.out","w",stdout);
	read(n);
	for(int i = 1;i <= n;i++) read(a[i]),sum += a[i],v[a[i]]++; 
	sort(a+1,a+1+n),o1 = a[n];
	for(int i = o1;i >= 1;i--) mx[i] = mx[i+1]+v[i+1];
	f[1][a[n-1]+a[n]] = a[n-1],x = 1; o = a[n]+(n-1)*a[n-1];
	for(int i = 2;i < n;i++)
	{
		x = (i&1),y = !x; cnt = 0; o2 = 0;
		for(int z = 1;z <= o1;z++) if(v[z] && i >= mx[z]) st[++cnt] = z;
		for(int z = 0;z <= o;z++)
			if(f[y][z])
			{
				ny = f[y][z];
				f[x][z+ny] = ny;
				for(int k = 1;z+st[k] <= o && k <= cnt && st[k] < ny;k++)
					f[x][z+st[k]] = st[k];
				f[y][z] = 0;
			}
	}//复杂度预估：n^2h+h^2*n,即o*(n+h)
	//每次冲突f_{i,j}至少变小1，最多变h次 
	for(int j = sum;j <= o;j++)
		if(f[x][j]) printf("%d ",j-sum);//print(j-sum),pc(' ');
	flush();
	return 0;
}
```
