# 题意

将一个环形字符串分成 $K$ 份，使得最大值最小。

# 思路

看到环形想到破环成链，看到最大值最小想到二分。

又知道要最大值最小需要先长度短，所以段字符串的长度只能为 $\left\lceil \frac{n}{K} \right\rceil
$ 或 $\left\lceil \frac{n}{K} \right\rceil - 1$。

然后我们可以二分答案，那如何快速判断两个字符串的大小呢？

不难想到使用后缀数组，对 $rk_i$ 进行判断即可。

二分检查部分，我们只需贪心分段即可，如果大于则长度取后者，最后看长度是否达到 $n$。

# 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int read()
{
	int res = 0,f = 1;
	char ch = getchar();
	while (ch<'0'||ch>'9') f = (ch=='-'?-f:f),ch = getchar();
	while (ch>='0'&&ch<='9') res = (res<<3)+(res<<1)+(ch^48),ch = getchar();
	return res*f;
}
void write(int x)
{
	if (x<0) putchar('-'),x=-x;
	if (x>9) write(x/10);
	putchar(x%10+'0');
}
void writech(int x,char ch){write(x),putchar(ch);}
const int N = 4e5+5;
int n,nn,m,K;
char s[N];
int b[N],sa[N],rk[N],id[N],ork[N];
int len;
void SA()
{
	for (int i = 1; i <= n; i++) b[rk[i]=s[i]]++;
	for (int i = 1; i <= m; i++) b[i]+=b[i-1];
	for (int i = n; i >= 1; i--) sa[b[rk[i]]--]=i;
	for (int w = 1; ; w<<=1)
	{
		int num = 0;
		for (int i = n-w+1; i <= n; i++) id[++num]=i;
		for (int i = 1; i <= n; i++) if (sa[i]>w) id[++num]=sa[i]-w;
		for (int i = 1; i <= m; i++) b[i]=0;
		for (int i = 1; i <= n; i++) ork[i]=rk[i];
		num=0;
		for (int i = 1; i <= n; i++) b[rk[i]]++;
		for (int i = 1; i <= m; i++) b[i]+=b[i-1];
		for (int i = n; i >= 1; i--) sa[b[rk[id[i]]]--]=id[i];
		for (int i = 1; i <= n; i++) rk[sa[i]]=(ork[sa[i-1]]==ork[sa[i]]&&ork[sa[i-1]+w]==ork[sa[i]+w]?num:++num);
		if (num==n) break;
		m=num;
	}
}
bool cheak(int mid)
{
	for (int i = 1; i <= len; i++)
	{
		int cur = 0;
		for (int j = 1; j <= K; j++)
		{
			int p = (i+cur-1)%nn+1;
			if (rk[p]<=mid) cur+=len;
			else cur+=len-1;
		}
		if (cur>=nn) return true;
	}
	return false;
}
signed main()
{
	n=nn=read(),m='9',K=read();
	len = ceil(1.0*n/K); 
	for (int i = 1; i <= n; i++)
	{
		cin>>s[i];
		s[i+n]=s[i];
	}
	n*=2;
	SA();
	int l = 1,r = n,ans = 1;
	while (l<=r)
	{
		int mid = (l+r)/2;
		if (cheak(mid)) r=mid-1,ans = mid;
		else l=mid+1;
	}
	for (int i = 0; i < len; i++) putchar(s[sa[ans]+i]);
	return 0;
}

```
