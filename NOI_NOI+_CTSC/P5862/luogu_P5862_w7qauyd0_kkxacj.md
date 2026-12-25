#### 前言

小林檎 Netheris 告诉我，只要我现在写题解就会被否掉，让我来试一试吧。

#### 思路

答案显然具有单调性，我们先考虑二分判断可行性，总所周知，我们的交换操作本来是交换 $i,j$ 两个位置上的值，我们可以认为是**交换值为 $a_i$ 的和值为 $a_j$ 的这两个位置**，所以我们可以通过交换这个操作序列，使得先执行 Ermek 给出的操作，然后执行我自己构造的操作。

先考虑如何看合法，我们考虑从小到大看，如果 $a_i = i$ 就不管，否则就去找 $i$ 真正在的位置然后交换这两个，这样显然操作次数是最小的，如果都搞完了，我们塞一些 $1$ 交换 $1$ 凑数即可。

然后考虑还原，目前我构造的操作都是**交换两个值所在位置**，那么我们放回去也是同理，所以我们依次枚举 Ermek 给出的第 $i$ 次操作，然后拿个桶维护每个值所在的位置，然后就能求出第 $i$ 次 Ermek 给出的操作之后的操作，然后在执行这次操作。一直下去就可以构造出解了。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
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
const int M = 2e6+10;
int n,m,a[M],A[M],id[M],l,r,mid,cnt,o;
struct w
{
	int l,r;
}b[M],B[M],T[M],T1[M];
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n); m = n;
	for(int i = 1;i <= n;i++) read(a[i]),o += (a[i]==i),A[i] = a[i];
	if(o == n)
	{
		print(0); flush();
		return 0;
	}
	for(int i = 1;i <= m;i++) read(b[i].l),read(b[i].r);
	l = 1,r = m;
	while(l <= r)
	{
		mid = ((l+r)>>1); cnt = 0;
		for(int i = 1;i <= n;i++) A[i] = a[i];
		for(int i = 1;i <= mid;i++) swap(A[b[i].l],A[b[i].r]);
		for(int i = 1;i <= n;i++) id[A[i]] = i;
		for(int i = 1;i <= n;i++)
			if(id[i] != i) 
			{
				T[++cnt].l = A[i],T[cnt].r = A[id[i]];
				swap(A[i],A[id[i]]);
				swap(id[T[cnt].l],id[i]);
			}
		if(cnt <= mid) o = mid,r = mid-1;
		else l = mid+1;
	} cnt = 0;
	for(int i = 1;i <= n;i++) A[i] = a[i];
	for(int i = 1;i <= o;i++) swap(A[b[i].l],A[b[i].r]);
	for(int i = 1;i <= n;i++) id[A[i]] = i;
	for(int i = 1;i <= n;i++)
		if(id[i] != i)
		{
			T[++cnt].l = A[i],T[cnt].r = A[id[i]];
			swap(A[i],A[id[i]]);
			swap(id[T[cnt].l],id[i]);
		}
//	for(int i = 1;i <= n;i++) cout<<id[i]<<' '; cout<<'\n';
	while(cnt < o) cnt++,T[cnt].l = T[cnt].r = 1;
	for(int i = 1;i <= n;i++) A[i] = a[i],id[a[i]] = i;
	for(int i = 1;i <= o;i++)
	{
		swap(id[A[b[i].l]],id[A[b[i].r]]);
		swap(A[b[i].l],A[b[i].r]);
		T1[i].l = id[T[i].l],T1[i].r = id[T[i].r];
		swap(A[id[T[i].l]],A[id[T[i].r]]);
		swap(id[T[i].l],id[T[i].r]);
	} 
	print(o),pc('\n');
	for(int i = 1;i <= o;i++) print(T1[i].l),pc(' '),print(T1[i].r),pc('\n');
	flush();
	return 0;
} 
/*
5
5 4 3 2 1
5
1 1
1 2
1 3
1 4
1 5
*/
```
