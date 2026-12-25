#### 前言

模拟赛考的，看可以交题解就写了。

#### 思路

首先一个很显然的是 $L$ 必须是 $n\times m$ 的约数，因为每次印刷会减少 $L$ 个空位，所以只有 $L$ 是 $n\times m$ 的约数时才能恰好填完。

然后考虑对于满足上述条件的 $L$ 是否合法，只需要贪心的将能横着放的横着放，能竖着放的竖着放，都能就随便选一种放，最后看是否有空位就行了，考虑如何证明。

先抛开字符全相等的情况，因为这种情况只要 $L$ 是 $n\times m$ 的约数一定行。

对于其他情况，我们对于每个字符从它开始覆盖，若它只能被横着或只能被竖着覆盖，那就尝试覆盖就行了。否则就像下面这种情况

![](https://cdn.luogu.com.cn/upload/image_hosting/velw7h19.png)

会发现，由于**抛开了字符全相等的情况**，如果我横着放，则下面的**一定不能全横着放**，因为一定会有一个字符与模板开头不一样，同时也**一定不能全竖着放**，全竖着放等同于要证明 $\left[1,len-1\right] = \left[2,len\right]$ 且字符不能全相等，显然无解，竖着放同理，在实现是我们可以不管，因为这种情况一定会有字符没被覆盖到。

所以这样贪心就可以证明是正确的了。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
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
const int N = 1010;
int n,m,sum,st[N],o,v[N][N],l;
char a[N][N],b[N];
inline bool ok(int len)
{
	for(int i = 1;i <= n;i++)
		for(int j = 1;j <= m;j++)
			v[i][j] = 0;
	for(int i = 1;i <= n;i++)
		for(int j = 1;j <= m;j++)
		{
			if(v[i][j]) continue;
			if(j+len-1 <= m)
			{
				int l = 0;
				for(int z = 1;z <= len;z++)
					if(a[i][j+z-1] != b[z] || v[i][j+z-1])
					{
						l = 1;
						break;
					}
				if(!l) for(int z = 1;z <= len;z++) v[i][j+z-1] = 1;
			}
			if(v[i][j]) continue;
			if(i+len-1 <= n)
			{
				int l = 0;
				for(int z = 1;z <= len;z++)
					if(a[i+z-1][j] != b[z] || v[i+z-1][j])
					{
						l = 1;
						break;
					}
				if(!l) for(int z = 1;z <= len;z++) v[i+z-1][j] = 1;
			}
			if(!v[i][j]) return 0;
		}
	return 1;
}
signed main()
{
//	freopen("print.in","r",stdin);
//	freopen("print.out","w",stdout);
	read(n),read(m); o = max(n,m);
	for(int i = 1;i <= n;i++)
		for(int j = 1;j <= m;j++)
			cin>>a[i][j];
	for(int i = 1;i <= o;i++)
		if(n*m%i==0)
		{
			l = 0;
			if(i <= m)
			{
				for(int j = 1;j <= i;j++) b[j] = a[1][j];
				l = ok(i);
			}
			if(i <= n && !l)
			{
				for(int j = 1;j <= i;j++) b[j] = a[j][1];
				l = ok(i);
			}
			if(l) sum++,st[sum] = i;
		}
	print(sum),pc('\n'); 
	for(int i = 1;i <= sum;i++) print(st[i]),pc(' ');
	flush();
	return 0;
}//千山万水总是情，不要挂分行不行 
```
