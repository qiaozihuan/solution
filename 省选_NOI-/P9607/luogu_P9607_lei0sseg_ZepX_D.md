来个跑得飞快的 $O(n\log^2 n\log v)$ 写法。

对于区间最大值，我们考虑极值分治，每次选定区间 $[l,r]$ 内的最大值的位置（多个相同值选任意一个）为分治中心，统计跨过当前分治中心的所有区间的贡献。

设分治中心为 $mid$。
* 若 $mid-l<r-mid$，那么我们扫左区间，枚举左区间每个点为左端点，处理右端点在 $[mid,r]$ 中的区间贡献。具体的，用 ST 表预处理区间 $\gcd$，然后二分出 $\gcd$ 相同的段，统计贡献的话就是对满足 $\forall r\in [x,y],\gcd(l,r)=k$ 的一段，它的贡献是 $(y-x+1)k\times a_{mid}$。
* 若 $r-mid<mid-l$ 同理。

分析一下时间复杂度，一个数被扫一遍区间长度至少乘二，所以每个数至多被扫 $\log n$ 次，枚举一个数作为端点时统计贡献时，ST 表+二分的时间复杂度为 $O(\log n\log v)$，总时间复杂度为 $O(n\log^2 n\log v)$。


```cpp
#include <bits/stdc++.h>
#define fr first
#define se second
#define Un unsigned
#define LL long long
#define pb push_back
#define pii pair<int,int>
#define pLi pair<LL,int>
#define pLL pair<LL,LL>
#define __ __int128
#define LD long double
#define VE vector<LL>
#define DB double
#define Ve vector<int>

using namespace std;

inline int read()
{
	int x = 0,f = 1;char ch = getchar();
	while(!isdigit(ch)) (ch == '-') && (f = -1),ch = getchar();
	while(isdigit(ch)) x = x*10+ch-48,ch = getchar();
	return x*f;
}

const int N = 2e5+5,P = 1e9+7;
int a[N],f[18][N];
pii mx[18][N];

inline int Q1(int l,int r)
{
	int k = __lg(r-l+1);
	return __gcd(f[k][l],f[k][r-(1<<k)+1]);
}
inline int Q2(int l,int r)
{
	int k = __lg(r-l+1);
	return max(mx[k][l],mx[k][r-(1<<k)+1]).se;
}
inline int G1(int k,int i,int l,int r)
{
	while (l < r)
	{
		int mid = (l+r+1)>>1;
		if (Q1(i,mid) == k) l = mid;
		else r = mid-1;
	}
	return l;
}
inline int G2(int k,int i,int l,int r)
{
	while (l < r)
	{
		int mid = (l+r)>>1;
		if (Q1(mid,i) == k) r = mid;
		else l = mid+1;
	}
	return l;
}
LL ans;
void solve(int l,int r)
{
	if (l > r) return ;
	LL res = 0;
	int mid = Q2(l,r);
	if (mid-l < r-mid)
	{
		for (int i = l;i <= mid;i++)
		{
			for (int j = mid;j <= r;)
			{
				int k = Q1(i,j),nxt = G1(k,i,j,r);
				res += 1LL*(nxt-j+1)*k,j = nxt+1;
			}
		}
	}
	else
	{
		for (int i = mid;i <= r;i++)
		{
			for (int j = mid;j >= l;)
			{
				int k = Q1(j,i),pre = G2(k,i,l,j);
				res += 1LL*(j-pre+1)*k,j = pre-1;
			}
		}
	}
	ans = (ans+res%P*a[mid])%P;
	solve(l,mid-1),solve(mid+1,r);
}

int main()
{
	int n = read();
	for (int i = 1;i <= n;i++)
		f[0][i] = a[i] = read(),mx[0][i] = {a[i],i};
	for (int i = 1;i <= __lg(n);i++)
		for (int j = 1;j+(1<<i)-1 <= n;j++)
			f[i][j] = __gcd(f[i-1][j],f[i-1][j+(1<<(i-1))]),
			mx[i][j] = max(mx[i-1][j],mx[i-1][j+(1<<(i-1))]);
	solve(1,n),printf("%lld\n",ans);
	return 0;
}
```
