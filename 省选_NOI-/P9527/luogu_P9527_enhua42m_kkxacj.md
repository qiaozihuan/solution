#### 思路

乍一看很不可做，然后发现 $d \le 40$，考虑从此入手。

首先对于操作 $1$，考虑向上跳 $d$ 次，记 $sum_{i,j}$ 表示第 $i$ 个数对下面 $j$ 层可以乘上多少贡献，初值全为 $1$，每次向上跳，将 $d-1$，然后 $sum_{i,d-1} \times w$，若无法往上跳就结束。

但上面这个有个问题，就是我查询时如果直接暴力算贡献，就会算重。

分别看一下对于其中一个操作 $2$ 和其中一个操作 $1$ 的关系，如图:

![](https://cdn.luogu.com.cn/upload/image_hosting/5onzesex.png)

这里黄色是操作 $2$，红色时是操作 $1$，如果每次算贡献我都乘上 $sum_{i,j},sum_{i,j+1}$，那么刚好能乘上操作 $2$ 的贡献，因为这样一定会相交，且只会相交一次，当然这是有前提的，就是能够向上跳足够的次数。

如果不够怎么办？我们默认 $1$ 为根，直接计算 $sum_{1,j}$ 到 $sum_{1,40}$ 就行了。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],top,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++top]=48+x%10;while(top) pc(stk[top--]);}
}
using namespace IO;
const int N = 2e5+10;
int n,l,op,x,y,d,q,a[N],head[N],cnt,fa[N],sum[N][50],ans,r; 
struct w
{
	int to,nxt;
}b[N<<1];
inline void add(int x,int y)
{
	b[++cnt].nxt = head[x];
	b[cnt].to = y;
	head[x] = cnt;
}
void dfs(int x,int y)
{
	fa[x] = y;
	for(int i = head[x];i;i = b[i].nxt)
		if(fa[x] != b[i].to) dfs(b[i].to,x);
}
signed main()
{
	read(n),read(l);
	for(int i = 1;i < n;i++) read(x),read(y),add(x,y),add(y,x);
	for(int i = 1;i <= n;i++) read(a[i]);
	for(int i = 1;i <= n;i++)
		for(int j = 0;j <= 40;j++) 
			sum[i][j] = 1;
	read(q);
	dfs(1,0);
	while(q--)
	{
		read(op),read(x);
		if(op == 1) 
		{
			read(d),read(y);
			for(int i = d,j = x;i >= 0 && j;i--,j = fa[j])
				sum[j][i] = sum[j][i]*y%l;
		}
		else 
		{
			ans = a[x];
			for(int i = 0;i <= 40;i++) 
			{
				if(!fa[x]) r = 40;
				else r = min(40ll,i+1);
				for(int j = i;j <= r;j++) ans = ans*sum[x][j]%l;
				x = fa[x];
				if(!x) break;
			} 
			print(ans),pc('\n');
		}
	}
	flush();
	return 0; 
}
```
