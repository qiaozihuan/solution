请注意 $R$ 可以是空串。

这意味着我们可以计数转最优化，求出区间 $[l,r]$ 最少用多少个前缀拼接而成，多余的可以放空串。

设 $f_i$ 表示最大的 $x$，使得存在一个 $j$，满足：$T[i:i+x-1]=S_k[1:x]$，这个可以看成和每一个给定字符串求一下 LCP，可以使用各种字符串算法维护。

考虑贪心的匹配，找到当前能覆盖的位置中，$j+f_j$ 最大的，然后把下一段的开头定在 $j$，正确性比较显然。

先考虑第一问，从左到右扫，每次我们计算 $l=i$ 的三元组数量 $sum_i$。

设 $p_i$ 为第 $i$ 段的起始位置，形如：$(l,[p_i,p_i+f_{p_i}-1],[i,k])$ 的三元组是合法的。

容易发现 $sum_i = \sum\limits_{j=1}^{k}p_j+f_{p_j}-i$。

这样第一问就做完了。

对于第二问，考虑先把答案记在右端点上，然后做类似后缀和一样的东西传递给其他点，观察注意到刚才那个柿子本质上来说在做区间加，比较好维护。

换句话说，我们记录 $s_i$ 表示三元组中 $r=i$ 的数量，那么对于 $i \in [p_i,p_i+f_{p_i}-1]$ ，有 $s_i\leftarrow s_i+k+1-i$。

这是一个形如区间加的形式，我们考虑差分。

最终部分抵消后形如：在 $i$ 处的差分 $+k$，在每一个 $p_i+f_{p_i}$ 的位置 $-1$，如果不足 $k$ 次则在最后一个 $p_i+f_{p_i}$ 处减掉多余的即可。

假设我们的 $l=i=1$，那么直接做一遍后缀和就能得到最终的答案。

如果 $l \not =1$，就在 $l-1$ 处将 $l$ 的贡献消去，即减掉 $sum_l$，然后再做后缀和就是对的了。

这样算下来复杂度是 $O(n\times(|S|+|T|)+|T| \times k)$，可以获得 85pts 的高分。

瓶颈在于贪心，发现每次选定一个左端点后，下一次选定的左端点都是固定的，可以用倍增做这个。

倍增如何支持给其中的每个 $i+f_i$ 都 $-1$ 嘞？

类似萌萌哒一题的思路，设计一个 $tag_{i,j}$ 表示从 $i$ 开始跳 $2_j$ 次经过的不算最后跳到的点，都要加上的权值。

然后从大到小枚举 $j$ 依次下放即可。

不懂得看看代码更清楚：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10,M=20;
int z[N],f[N],p[N];
char str[10][N],t[N];
int mx[N][M];
int Id,_n,n,m,k;
int ans[N];
int s[N],To[N][M],g[N][M],tag[N][M];

void get_Z(char *s,int n)
{
	memset(z,0,sizeof z);
	z[1]=n;
	for(int i=2,l=0,r=0;i<=n;i++)
	{
		if(i<=r) z[i]=min(z[i-l+1],r-i+1);
		while(i+z[i]<=n && s[1+z[i]]==s[i+z[i]]) z[i]++;
		if(i+z[i]-1>r) l=i,r=i+z[i]-1;
	}
}

void exkmp(char *s,int m,char *t,int n)
{
	get_Z(s,m);
	memset(p,0,sizeof p);
	for(int i=1,l=0,r=0;i<=n;i++)
	{
		if(i<=r) p[i]=min(z[i-l+1],r-i+1);
		while(1+p[i]<=m && i+p[i]<=n && s[1+p[i]]==t[i+p[i]]) p[i]++;
		if(i+p[i]-1>r) l=i,r=i+p[i]-1;
	}
}

inline int Max(int i,int j){return i+f[i]>j+f[j]?i:j;}

inline int RMax(int l,int r)
{
	if(l>r) return 0;
	int j=log2(r-l+1);
	return Max(mx[l][j],mx[r-(1<<j)+1][j]);
}

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);

	cin>>Id>>_n>>k;
	for(int i=0;i<_n;i++) cin>>(str[i]+1);

	cin>>(t+1);
	n=strlen(t+1);

	for(int i=0;i<_n;i++)
	{
		m=strlen(str[i]+1);
		exkmp(str[i],m,t,n);
		for(int j=1;j<=n;j++) f[j]=max(f[j],p[j]);
	}
	
	for(int i=1;i<=n;i++) mx[i][0]=i;

	for(int j=1;j<M;j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			mx[i][j]=Max(mx[i][j-1],mx[i+(1<<(j-1))][j-1]);

	for(int i=1;i<=n;i++)
	{
		To[i][0]=0;
		int j=RMax(i,i+f[i]);
		if(j+f[j]>i+f[i]) To[i][0]=j;
		g[i][0]=i+f[i];
	}
	
	for(int j=1;j<M;j++)
	{
		for(int i=1;i<=n;i++) 
			To[i][j]=To[To[i][j-1]][j-1],g[i][j]=g[i][j-1]+g[To[i][j-1]][j-1]; 
	}

	int res=0;
	for(int i=1;i<=n;i++)
	{
		if(!f[i]) continue;
		s[i]+=k;
		int w=k,x=i;
		for(int j=M-1;j>=0;j--)
		{
			if(To[x][j]==0) continue;
			if(w>=(1<<j)) ans[i]+=g[x][j],tag[x][j]--,w-=(1<<j),x=To[x][j];
		}
		ans[i]+=(x+f[x])*w;
		s[x+f[x]]-=w;
		ans[i]-=k*i;
		res+=ans[i];
	}
	
	cout<<res<<"\n";
	
	for(int j=M-1;j>=1;j--)
	{
		for(int i=1;i<=n;i++)
		{
			if(To[i][j]==0) continue;
			tag[i][j-1]+=tag[i][j];
			tag[To[i][j-1]][j-1]+=tag[i][j];
		} 
	}
	
	for(int i=1;i<=n;i++) s[i+f[i]]+=tag[i][0];
	
	for(int i=1;i<=n+1;i++) s[i]+=s[i-1];

	for(int i=1;i<=n;i++) s[i-1]-=ans[i];

	for(int i=n;i>=1;i--) s[i]+=s[i+1];

	for(int i=1;i<=n;i++) cout<<s[i]<<" ";
	cout<<"\n";
}
```
