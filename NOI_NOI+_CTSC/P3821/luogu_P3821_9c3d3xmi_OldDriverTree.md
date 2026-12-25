怎么又一发抢到了最优解啊/jk。

# Solution
考虑二分答案 $x$，那么就只有边权 $\le x$ 的可以通过。

~~这样就转化成了 [P2579 [ZJOI2005] 沼泽鳄鱼](https://www.luogu.com.cn/problem/P2579)，做完了~~。

求恰好走 $k$ 步是否能到达，这个显然就是矩阵加速。

但是每走一条边怪兽的位置都会发生变化，考虑怎么处理这个东西。

可以发现所有怪兽的位置只和当前时间 $\bmod 12$ 的值有关。

那么考虑建出 $12$ 张图，编号为 $0$ 到 $11$，编号为 $i$ 的图表示当前时间 $\bmod 12=i$ 时能经过的边构成的图。

这个就在原图的基础上，去掉终点是怪兽的位置的边。

设 $g_i$ 表示编号为 $i$ 的图构成的矩阵。

答案就为 $\prod\limits_{i=0}^{k-1} g_{i\bmod12}$，每 $12$ 个分成一组，这个式子就等于 $(\prod\limits_{i=0}^{11} g_i)^{\lfloor\frac k{12}\rfloor}\times\prod\limits_{i=0}^{k\bmod 12} g_i$，快速幂处理即可。

时间复杂度为 $O(n^3\log k\log m)$，把矩阵第二维压成一个 `long long` 可以做到 $O(n^2\log k\log m)$。

# Code
```c++
#include<bits/stdc++.h>
using namespace std;
const int N=50;
int n,m,S,T,k,s;
vector<int> a[30];
int G[N][N];

int read() {
	int x=0; char c=0; while (!isdigit(c) ) c=getchar();
	while (isdigit(c) ) x=(x<<3)+(x<<1)+(c&15),c=getchar();
	return x;
}
struct Matrix
{
	long long a[N];
	Matrix() { memset(a,0,sizeof a); }
	void I() { for (int i=0;i<n;i++) a[i]=1ll<<i; }
	Matrix friend operator *(Matrix a,Matrix b)
	{
		Matrix c;
		for (int i=0;i<n;i++)
			for (int k=0;k<n;k++)
				if (a.a[i]>>k&1) c.a[i]|=b.a[k];
		return c;
	}
};
struct edge {
	int x,y,z;
	bool operator <(edge o)const {
		return z<o.z;
	}
}e[1250];

bool check(int x)
{
	Matrix g[12],base,ans;
	for (int i=0;i<=x;i++) {
		for (int j=0;j<12;j++)
		g[j].a[e[i].x]|=1ll<<e[i].y,
		g[j].a[e[i].y]|=1ll<<e[i].x;
	}
	for (int i=0;i<s;i++) {
		for (int j=0;j<12;j++)
			for (int k=0;k<n;k++)
				if (g[j].a[k]>>a[i][(j+1)%a[i].size()]&1)
					g[j].a[k]^=1ll<<a[i][(j+1)%a[i].size()];
	}
	ans.I(),base.I(),x=k/12; int y=k%12;
	for (int i=0;i<12;i++) base=base*g[i];
	while (x) { if (x&1) ans=ans*base; base=base*base,x>>=1; }
	for (int i=0;i<y;i++) ans=ans*g[i];
	return ans.a[S]>>T&1;
}
int main()
{
	n=read(),m=read(),S=read()-1,T=read()-1,k=read();
	while (m--) { int x=read()-1,y=read()-1; G[x][y]=G[y][x]=read(); }
	for (int i=0;i<n;i++) for (int j=0;j<n;j++) if (G[i][j]) e[m++]={i,j,G[i][j]};
	sort(e,e+m),s=read();
	for (int i=0;i<s;i++) {
		a[i].resize(read() );
		for (int j=0;j<a[i].size();j++) a[i][j]=read()-1;
	}
	if (!check(m-1) ) return printf("'IMP0SSBLE!!'"),0;
	int l=0,r=m-1,mid; while (l<=r) mid=(l+r)>>1,check(mid)?r=mid-1:l=mid+1;
	return printf("%d",e[l].z),0;
}
```
