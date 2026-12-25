## 题意
给你一个字符串的以每个字符以及相邻字符的中间为中点的最长回文长度，求符合题意的字符串字典序最小的。
## 思路
~~逆马拉车？~~

考虑用并查集维护一定相同的地方，建边维护一定不同的地方。

先考虑暴力维护：对于每个字符 $i$ 最长回文边界 $l$，$r$，关于 $i$ 对称的一定相同，$l-1$，$r+1$ 一定不同。复杂度 $O(n^2)$。

考虑优化。你想想当时学马拉车时怎么做的。现在对于考虑到的最右边的 $Maxright$，如果你的点 $i$ 在她左边的点你已经加入到同一个并查集了的不用考虑，所以只考虑在右边的。

维护好了，怎么求字典序最小呢？你发现让左边一个一个考虑最优。对于一个点，如果他这个并查集有字符了，就直接用。否则说明她是第一个，那么遍历她的边，找到最小的她连的点中最小没出现的即可。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+14;
int read()
{
	int t=1,x=0;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-') t=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=x*10+ch-'0';
		ch=getchar();
	}
	return t*x;
}
int n;
int f[N];
int find(int x)
{
	return x==f[x]?x:f[x]=find(f[x]);
}
void merge(int x,int y)
{
	f[find(y)]=find(x);
}
int a[N];
vector<int>g[N];
void add(int u,int v)
{
	g[u].push_back(v);
	g[v].push_back(u);
}
int p[N];
signed main()
{
	n=read();
	for(int i=1;i<=n;i++)a[i*2]=read();
	for(int i=1;i<n;i++) a[i*2+1]=read();
	n=n*2+1;
	for(int i=1;i<=n;i++) f[i]=i;
	int pos=0,R=0;
	for(int i=1;i<n;i++)
	{
		int x=min(R-i,a[2*pos-i])+1;
		for(int j=x;j<=a[i];j++)
		{
			if((i-j)%2==0)merge(i+j>>1,i-j>>1);
		}
		if(i+a[i]>R)
		{
			R=a[i]+i;
			pos=i;
		}
		add(i+a[i]+1>>1,i-a[i]-1>>1);
	}
	string ans="";
	n>>=1;
	for(int i=1;i<=n;i++)
	{
		int f=find(i);
		if(p[f])
		{
			ans+=(p[f]+'a'-1);
		}
		else
		{
			int ch[30];
			for(int j=1;j<=26;j++) ch[j]=1;
			for(auto j:g[i])
			{
				ch[p[find(j)]]=0;
			}
			for(int j=1;j<=26;j++)
			{
				if(ch[j])
				{
					p[f]=j;
					ans+=('a'+j-1);
					break;
				}
			}
//			cout<<ans<<"\n";
		}
	}
	cout<<ans<<"\n";
	return 0;
}
```
