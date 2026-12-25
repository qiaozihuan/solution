## 分析

首先不需要考虑 $g$，因为当所有 `r` 色块都翻出来时会自动结束操作。我们只需找到任意串的一个前缀，使得这个前缀覆盖了所有 `r` 色块，并没有覆盖任何一个 `n`、`b` 或 `x` 色块即可。

不妨对所有格子进行状压，把每个字符串对应的前缀记作 $T_1,T_2,\dots,T_{\sum|w_i|}$。可以看出每张图表把 $5\times 5$ 个格子分成了三类，分别是必选的（记作 $S_1$），可选的（记作 $S_2$），和不能选的（记作 $S_0$），则我们要找到一个 $S_1\subset T\subset S_1\bigcup S_2$。

先考虑快速判定一组 $(S_0,S_1,S_2)$ 是否有解。我们讨论 $|S_0|,|S_1|,|S_2|$ 的大小关系：

- 如果 $|S_2|\leq \min(|S_0|,|S_1|)$，则直接枚举 $S_2$ 的子集即可做到 $O(2^{|S_2|})$。

- 如果 $|S_1|\leq \min(|S_0|,|S_2|)$，则枚举 $S_1$ 的子集做容斥，显然 $\sum [S_1\subset T\subset S_2]=\sum\limits_{P\subset S_1} (-1)^{|P|}[T\subset (S_2\setminus P)]$，那么预处理高维前缀和后可做到 $O(2^{|S_1|})$。

- 如果 $|S_0|\leq \min(|S_1|,|S_2|)$，则类似地预处理高维后缀和，复杂度 $O(2^{|S_0|})$。

记格子总数为 $k$，则综合以上三个做法，预处理复杂度 $O(k2^k)$，单次判定复杂度降低至 $O(2^{\frac{k}{3}})$。

再考虑原题中如何找出一个解，这个直接逐位确定 $S_2$ 即可，复杂度是判定复杂度乘上 $|S_2|$，也就是 $O(k2^{\frac{k}{3}})$。

于是做完了，最终总复杂度 $O(k2^k+qk2^{\frac{k}{3}})$，预处理部分常数极小，因此很容易通过。

## 代码

```cpp
/*
  author: honglan0301
  Sexy_goodier _ xiaoqing
 */
#include <iostream>
#include <cstring>
#include <algorithm>
#include <cstdio>
#include <cctype>
#include <queue>
#include <map>
#include <unordered_map>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <cmath>
#include <random>
#include <set>
#include <bitset>
#include <assert.h>
using namespace std;
#define mp make_pair
#define pb push_back
#define fi first
#define se second
#define mod 998244353
#define G 3
#define Gi 332748118
mt19937 rnd(time(0));
mt19937_64 rndl(time(0));
#define endl "\n"
#define lowbit(x) (x&(-x))

int n,bh[34000005],sum[34000005],sum2[34000005],q;
string s[100005];
char t[6][6];

int ck0(int nr0,int nr1,int nr2)
{
	int na=sum2[nr1];
	for(int i=nr0;i>0;i=(i-1)&nr0)
	{
		na+=((__builtin_popcount(i)&1)?-1:1)*sum2[nr1|i];
	}
	return na;
}
int ck1(int nr0,int nr1,int nr2)
{
	int na=sum[nr2|nr1];
	for(int i=nr1;i>0;i=(i-1)&nr1)
	{
		na+=((__builtin_popcount(i)&1)?-1:1)*sum[nr2|(nr1^i)];
	}
	return na;
}
int ck2(int nr0,int nr1,int nr2)
{
	if(bh[nr1]) return 1;
	for(int i=nr2;i>0;i=(i-1)&nr2) if(bh[nr1|i]) return 1;
	return 0;
}
int ck(int nr0,int nr1,int nr2)
{
	int mn=min(__builtin_popcount(nr0),min(__builtin_popcount(nr1),__builtin_popcount(nr2)));
	if(__builtin_popcount(nr2)==mn) return ck2(nr0,nr1,nr2); 
	else if(__builtin_popcount(nr1)==mn) return ck1(nr0,nr1,nr2); 
	else if(__builtin_popcount(nr0)==mn) return ck0(nr0,nr1,nr2);
}

signed main()
{
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>s[i]; int nr=0; 
		for(int j=0;j<s[i].length();j++) 
		{
			if(s[i][j]!='z') nr|=(1<<(s[i][j]-'a')); 
			bh[nr]=i,sum[nr]=sum2[nr]=1;
		}
	}
	for(int len=1;len<(1<<25);len<<=1) for(int j=0;j<(1<<25);j+=(len<<1)) for(int p=0;p<len;p++) sum[j+p+len]+=sum[j+p],sum2[j+p]+=sum2[j+p+len];
	cin>>q;
	while(q--)
	{
		int nr0=0,nr1=0,nr2=0;
		for(int i=1;i<=5;i++) for(int j=1;j<=5;j++) 
		{
			cin>>t[i][j];
			if(t[i][j]>='A'&&t[i][j]<='Z') nr2|=(1<<((i-1)*5+j-1));
			else if(t[i][j]=='r') nr1|=(1<<((i-1)*5+j-1)); else nr0|=(1<<((i-1)*5+j-1));
		}
		if(!ck(nr0,nr1,nr2)) {cout<<"IMPOSSIBLE"<<endl; continue;}
		while(nr2)
		{
			int mn=lowbit(nr2); nr2-=mn;
			if(ck(nr0+mn,nr1,nr2)) nr0+=mn; else nr1+=mn;
		}
		cout<<s[bh[nr1]]<<" "<<"9"<<endl;
	}
}
```
