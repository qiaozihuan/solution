这个思路来自我老师@sheryang，他是第 $3$ 个写对这道题的，我是第 $10$ 个，且现在是最优解。

## 题目分析

首先对于每个询问我们可以模拟这个过程，从第 $l+1$ 个数开始，一直乘二到大于等于前一个数，以此类推。代码部分如下：
```cpp
int la=a[l];
for(int i=l+1;i<=r;i++)
{
	int x;
	cin>>x;
	while(x<la)
	{
		x*=2;
		ans++;
	}
	la=x;
}
```
然而，这样不仅超时，还爆 long long。

我们发现只要一个数乘二，后面每个数乘二的次数基本会加一，我们便可以预处理数组 $c_i$ 表示 $a_{i+1}$ 乘到大于等于 $a_i$ 的次数。

那么最后的答案就是 $c$ 的前缀和数组 $s$ 的和。

比如：
```
a=  4 3 3
c=  1 0
s=  1 1
ans=2
```

但是，对于样例：
```
2 1 3 2
```
$c$ 数组就是：

```
1 -1 1
```

我们发现它有负数，那是因为有些数很大，可以抵消一些前面数的乘二。

注意，对于样例：
```
2 1 10 10
```

$c$ 是：

```
1 -3 0
```

$s$ 是：

```
1 -3 -3
```

答案却是 $1$，因为你的答案不能为负，所以如果 $s_i$ 是负数，应该当作 $0$。

现在，你可以预处理出 $c$ 数组，暴力求每个询问了。

以上是此题的弱化版[[KOI 2024 Round 1] 加倍](https://www.luogu.com.cn/problem/P12642)的题解。代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q;
long long a[250010],c[250010],s[250010];
int main()
{
    scanf("%d%d",&n,&q);
    for(int i=1;i<=n;i++)	scanf("%lld",&a[i]);
    for(int i=1;i<=n-1;i++)
    {
		long long x=a[i+1];
    	if(x<a[i])
    	{
	    	while(x<a[i])
	    	{
	    		x*=2;
	    		c[i]++;
			}
		}
    	else
    	{
    		if(i==1)	continue; 
    		x=a[i];
    		while(x*2<=a[i+1])//注意x*2
    		{
    			x*=2;
    			c[i]--;
			}
		}
	}
	while(q--)
	{
		int l,r;
		long long ans=0;
		scanf("%d%d",&l,&r);
		s[l-1]=0;
		for(int i=l;i<=r-1;i++)//注意r-1
		{
			s[i]=max(0LL,s[i-1]+c[i]);
			ans+=s[i];
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```

暴力可得 $12$ 分，而这道题才刚刚开始。

我们很容易想到构建 $s$ 的前缀和数组 $ss$，再写出求 $l$ 到 $r$ 的代价和的函数：

```cpp
long long getsum(int l,int r)
{
    //注意，求l到r的答案要调用getsum(l,r-1)，因为c[r]表示a[r+1]变到a[r]的次数。
	return ss[r]-ss[l-1]-(r-l+1)*s[l-1];
}
```

但是，由于中间的 $s$ 可能是负数，所以我们不能直接输出 $\operatorname{getsum}(l,r-1)$。

我们可以根据负数的位置分段处理，比如本题样例1（这个例子其实不太好）：
```
i   0  1  2  3  4  5  6  7  8  9  10
a	0  5  2  7  3  2  9  6  3  3  5
c   0  2  -1 2  1  -2 1  1  0  0  0
s   0  2  1  3  4  2  3  4  4  4  4
ss  0  2  3  6  10 12 15 19 23 27 31
```

询问 ``2 4``，要进行分段，分成 ``2 2`` 和 ``3 4``，依次调用 $\operatorname{getsum}(2,1)$ 和 $\operatorname{getsum}(3,3)$，第一个视为 $0$，第二个求得为 $2$，所以答案是 $0+2=2$。

我们设数组 $nxt$ 表示 $i+1$ 到 $n$ 中第一个 $s_i<0$ 的位置，我们只需找 $i+1$ 到 $n$ 中第一个小于 $s_i$ 的位置，很熟悉吧，使用单调栈求解。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace FastIO {//这里使用了P11244 吻秋 提供的快读，拿下了最优解。
	char buf[1 << 21], *p1 = buf, *p2 = buf;
#define getchar() (p1 == p2 && (p1 = buf, p2 = (p1 + fread(buf, 1, 1 << 21, stdin))) == p1 ? EOF : *p1++)
	template <typename T> inline T read() { T x = 0, w = 0; char ch = getchar(); while (ch < '0' || ch > '9') w |= (ch == '-'), ch = getchar(); while ('0' <= ch && ch <= '9') x = x * 10 + (ch ^ '0'), ch = getchar(); return w ? -x : x; }
	template <typename T> inline void write(T x) { if (!x) return; write<T>(x / 10), putchar((x % 10) ^ '0'); }
	template <typename T> inline void print(T x) { if (x > 0) write<T>(x); else if (x < 0) putchar('-'), write<T>(-x); else putchar('0'); }
	template <typename T> inline void print(T x, char en) { print<T>(x), putchar(en); }
}; using namespace FastIO;
#undef getchar()
int top,n,q;
long long a[250010],c[250010],s[250010],nxt[250010],st[250010],ss[250010];
long long getsum(int l,int r)//这里的有些东西似乎有些多余，但保险起见就写上了。
{
	if(l>r)	return 0;
	//cout<<l<<" "<<r<<" "<<max(0LL,ss[r]-ss[l-1]-(r-l+1)*s[l-1])<<"\n";
	return max(0LL,ss[r]-ss[l-1]-(r-l+1)*s[l-1]);
}
int main()
{
    n=read<int>();
	q=read<int>(); 
    for(int i=1;i<=n;i++)	a[i]=read<long long>();
    for(int i=1;i<=n-1;i++)//计算c数组
    {
		long long x=a[i+1];
    	if(x<a[i])
    	{
	    	while(x<a[i])
	    	{
	    		x*=2;
	    		c[i]++;
			}
		}
    	else
    	{
    		if(i==1)	continue; 
    		x=a[i];
    		while(x*2<=a[i+1])
    		{
    			x*=2;
    			c[i]--;
			}
		}
	}
	for(int i=0;i<=n;i++)//计算s数组和ss数组，并用单调栈求nxt数组。
	{
		s[i]=c[i]+s[max(0,i-1)];
		ss[i]=s[i]+ss[max(0,i-1)];
		while(top&&s[i]<s[st[top]])
		{
			nxt[st[top]]=i;
			top--;
		}
		st[++top]=i;
	}
	for(int i=1;i<=top;i++)	nxt[st[i]]=n+1;//后面没有负数的直接标为n。
	
//  一些调试用的代码。
//	cout<<"c   ";
//	for(int i=0;i<=n;i++)	cout<<c[i]<<" ";
//	cout<<"\ns   ";
//	for(int i=0;i<=n;i++)	cout<<s[i]<<" ";
//	cout<<"\nnxt ";
//	for(int i=0;i<=n;i++)	cout<<nxt[i]<<" ";
//	cout<<"\nss  ";
//	for(int i=0;i<=n;i++)	cout<<ss[i]<<" ";
//	cout<<"\n";
	
	while(q--)
	{
		int l=read<int>(),r=read<int>();
		long long ans=0;
		int x=l-1;//因为前缀和是ss[r]-ss[l-1]，所以要求l-1的nxt。
		r--;//注意r--。
		while(nxt[x]<=r)//如果大于r就出来处理。
		{
			ans+=getsum(x+1,nxt[x]-1);//处理x+1到nxt[x]-1的区间，将s[nxt[x]]视为0不处理。
			x=nxt[x];
		}
		if(nxt[x]>r)	ans+=getsum(x+1,r);//将剩余区间加上。
		print<long long>(ans,'\n');
	}
	return 0;
}
/*

i   0  1  2  3  4  5  6  7  8  9  10
a	0  5  2  7  3  2  9  6  3  3  5
c   0  2  -1 2  1  -2 1  1  0  0  0
s   0  2  1  3  4  2  3  4  4  4  4
ss  0  2  3  6  10 12 15 19 23 27 31
nxt 10 2  10 5  5  10 10 10 10 10 10

4 1
2 1 5 2
1 4

4 1
5 4 5 1 
4 4

4 1
4 3 5 4 
1 4

5 1
4 3 2 5 2 
2 3

5 1
3 2 3 1 4 
2 5

3 1
2 1 5 
1 3


*/
```
