#### 思路

首先有一个 `trick`，若 $a > b > c$ 则 $a \wedge c > \min\left(a \wedge b,b \wedge c\right)$。

将 $a,b,c$ 二进制表示，然后给高位补 $0$，找到第一位使得这三个数当前位二进制不都相同，因为 $a > b > c$，所以 $a$ 的这一位是 $1$，$c$ 的这一位只能是 $0$，若 $b$ 这一位为 $1$ 则 $a \wedge c > a \wedge b$，否则 $a \wedge c > b \wedge c$。

直接将 $a_i$ 按值从小到大排序，如[这题](https://www.luogu.com.cn/article/530il5hx)一样设状态就行了。

设 $k_{0/1}$ 为输入的 $k1,k2$。 $f_{0/1,i,j}$ 表示第 $i$ 个位置颜色为红色或蓝色与其相反的颜色最后一次出现在 $j$ 的最大贡献，很容易想到转移式： 

1. $f_{z,i,j} = f_{z,i-1,j} \times \left[(a_i \wedge a_{i-1}) \ge k_z\right]$。
1. $f_{z,i,i-1} = \max(f_{z,i,i-1},f_{!z,i,j} \times \left[(a_i \wedge a_j) \ge k_z\right]$。

执行前提是 $j < i-1$，**$j$ 要从 $0$ 开始，表示没有不同的**。

发现第二维的 $i$ 可以优化掉，不过优化掉后第二个转移要**先执行**，对于第一个转移，只要 $(a_i \wedge a_{i-1}) < k_z$，那么 $0$ 到 $i-2$ 的值将全部赋为 $0$，写两个指针就行了。

对于第二个操作，建一颗字典树即可。

**坑点：每道菜都必须有至少一种食材，所以不能加 $f_{0/1,0}$ 的贡献**。

代码是记的 $f_{i,0/1}$，无伤大雅。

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
const int N = 2e5+10,mod = 1e9+7,B = 61;
int n,o,o1,f[N][2],a[N],c[N],d[N],K[2],l[2],ans,cnt = 1,cnt1,cnt2,sum[N*B*2][2],b[N*B*2][2];
inline void insert(int x,int y,int z,int z1)
{
	sum[y][0] = (sum[y][0]+z+mod)%mod,sum[y][1] = (sum[y][1]+z1+mod)%mod;
	if(x > B) return;
	if(!b[y][c[x]]) b[y][c[x]] = ++cnt;
//	cout<<cnt<<endl;
	insert(x+1,b[y][c[x]],z,z1);
}
inline void check(int x,int y)
{
//	cout<<x<<" @"<<endl;
	if(x > B || y == 0) return;
	if(c[x] == 0 && d[x] == 0) check(x+1,b[y][0]);
	else if(c[x] == 1 && d[x] == 1) check(x+1,b[y][0]);
	else if(c[x] == 0 && d[x] == 1) check(x+1,b[y][1]);
	else if(c[x] == 1 && d[x] == 0) check(x+1,b[y][1]);
	if(x == B)
	{
		if(c[x] == 0 && d[x] == 0) f[o][o1] = (f[o][o1]+sum[b[y][0]][!o1])%mod;
		else if(c[x] == 1 && d[x] == 1) f[o][o1] = (f[o][o1]+sum[b[y][0]][!o1])%mod;
		else if(c[x] == 1 && d[x] == 0) f[o][o1] = (f[o][o1]+sum[b[y][1]][!o1])%mod;
		else if(c[x] == 0 && d[x] == 1) f[o][o1] = (f[o][o1]+sum[b[y][1]][!o1])%mod;
	}
	if(d[x] == 0)
	{
	//	cout<<o<<' '<<o1<<" "<<x<<" % "<<y<<" "<<c[x]<<" "<<sum[b[y][0]][!o1]<<" "<<sum[b[y][1]][!o1]<<endl; 
		if(c[x] == 1) f[o][o1] = (f[o][o1]+sum[b[y][0]][!o1])%mod;
		else f[o][o1] = (f[o][o1]+sum[b[y][1]][!o1])%mod;
	}
}
signed main()
{
//	freopen("sabzeruz3.in","r",stdin);
//	freopen("sabzeruz3.out","w",stdout);
	read(n),read(K[0]),read(K[1]); a[0] = (1ll<<60);
	for(int i = 1;i <= n;i++) read(a[i]);
	sort(a+1,a+1+n); f[0][0] = f[0][1] = 1;
	o = a[0],cnt1 = 0; while(o) c[++cnt1] = o%2,o /= 2;
	while(cnt1 < B) c[++cnt1] = 0; for(int s = 1;s <= B/2;s++) swap(c[s],c[B-s+1]);
	o = 0,insert(1,1,f[0][0],f[0][1]); 
	for(int i = 2;i <= n;i++)
	{
		for(int z = 0;z <= 1;z++) 
		{
			o = a[i],cnt1 = 0; while(o) c[++cnt1] = o%2,o /= 2;
			while(cnt1 < B) c[++cnt1] = 0; for(int s = 1;s <= B/2;s++) swap(c[s],c[B-s+1]);
			o = K[z],cnt1 = 0; while(o) d[++cnt1] = o%2,o /= 2;
			while(cnt1 < B) d[++cnt1] = 0; for(int s = 1;s <= B/2;s++) swap(d[s],d[B-s+1]);
			o = i-1,o1 = z,check(1,1);
		}
		o = a[i-1],cnt1 = 0; while(o) c[++cnt1] = o%2,o /= 2;
		while(cnt1 < B) c[++cnt1] = 0; for(int s = 1;s <= B/2;s++) swap(c[s],c[B-s+1]);
		insert(1,1,f[i-1][0],f[i-1][1]);
		for(int z = 0;z <= 1;z++)
		if((a[i]^a[i-1]) < K[z])
			while(l[z] <= i-2) 
			{
				o = a[l[z]],cnt1 = 0; while(o) c[++cnt1] = o%2,o /= 2;
				while(cnt1 < B) c[++cnt1] = 0; for(int s = 1;s <= B/2;s++) swap(c[s],c[B-s+1]);
				insert(1,1,-f[l[z]][0]*(z==0),-f[l[z]][1]*(z==1));
				l[z]++;
			}
	}
	for(int z = 0;z <= 1;z++)
		for(int i = max(1ll,l[z]);i < n;i++) 
			ans = (ans+f[i][z])%mod;
	print(ans); flush();  
	return 0;
}
```
