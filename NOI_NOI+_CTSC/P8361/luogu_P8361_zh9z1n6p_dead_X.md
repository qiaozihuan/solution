## 思路
垃圾题慎入。

考虑我们显然可以将一组解在一个进位的位置不断放 $B-1$，显然仍然合法。

于是我们对于一个特定的位数和一个对应关系，可以写出 $n$ 元一次方程组来表示每一位之间的关系，而方程组一定能解出来形如 $x=\frac{2^nB+t}{2^n-1}$ 的解，方程组的个数是 $n!$ 级别的，所以可以感性理解当 $n$ 比较大时对于任意 $B\bmod 2^n$ 都存在一组方程合法。

这告诉我们对于一个 $B$，最小段长不会很大，可以直接枚举排列求出，枚举后在最小答案中不断增加 $B-1$ 即可构造。

注意在列出每一位的对应关系方程时需要枚举哪些位置进位了。

似乎并不需要特判数据，也有可能是官方数据杂鱼。

## 代码

```cpp
//泥の分際で私だけの大切を奪おうだなん
#include<bits/stdc++.h>
using namespace std;
inline int read(){
   int s=0,w=1;
   char ch=getchar();
   while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
   while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=getchar();
   return s*w;
}
vector<int> v[200003];
bool vis[103];
int p[103],a[103],stk[103];
#define ll long long
bool t1[103],t2[103];
void solve(int m)
{
	for(int L=2; L<=10; ++L)
	{
		for(int i=0; i<L; ++i) p[i]=i;
		do
		{
			for(int z1=1; z1<L; ++z1)
				for(int z2=z1; z2<L; z2+=2)
			{
				for(int i=0; i<L; ++i) t1[i]=t2[i]=vis[i]=0;
				for(int i=0; i<z1; ++i) t1[i]=1;
				for(int i=1; i<=z1; ++i) t2[i]=1;
				for(int i=z1+1; i<=z2; i+=2) t1[i]=1,t2[i+1]=1;
				bool ok=1;
				for(int i=0; ok&&i<L; ++i) if(!vis[i])
				{
					ll X=1,Y=0;
					int top=0;
					for(int j=i; !vis[j]; j=p[j])
					{
						if(t1[j]) Y+=X;
						if(t2[j]) Y-=X*m;
						X<<=1,stk[++top]=j,vis[j]=1;
					}
					--X,Y=-Y;
					if(X==0||Y%X||Y/X<0||Y/X>=m){ok=0;break;}
					a[stk[top]]=Y/X;
					for(int j=top; j>1; --j)
					{
						a[stk[j-1]]=a[stk[j]]*2;
						if(t1[stk[j]]) ++a[stk[j-1]];
						if(t2[stk[j]]) a[stk[j-1]]-=m;
						if(a[stk[j-1]]<0||a[stk[j-1]]>=m){ok=0;break;}
					}
				}
				if(ok)
				{
					for(int i=0; i<L; ++i) v[m].push_back(a[i]);
					return ;
				}
			}
		}
		while(next_permutation(p,p+L));
	}
	return ;
}
signed main()
{
	for(int T=read();T--;)
	{
		int n=read(),m=read();
		if(v[m].empty()) solve(m);
		if(n<(int)v[m].size()) puts("-1");
		else
		{
			int sz=v[m].size();
			printf("%d ",v[m][0]);
			for(int i=0; i<n-sz; ++i) printf("%d ",m-1);
			for(int i=1; i<sz; ++i) printf("%d ",v[m][i]);
			puts("");
		}
	}
	return 0;
}
```
