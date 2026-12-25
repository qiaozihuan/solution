## 闲话
第一次场切紫题必须纪念（

## 简要思路
**本题解主要提供一种稍微直观点的证明方式，以及另一种数据结构的做法**。

其他题解说的很清楚了，这里简单提一下，题目要求比较字符串是否有相同，想到可以**哈希**。

再看题目每次对要查询的字符串修跟**区间推平**非常相似，可以想到用 **数据结构** 来维护 $T_j$ 的哈希值。

这样我们如果知道所有已有的字符串就可以轻松 $q\log n$ 通过，接下来就是如何得到所有已有的字符串了。

## 结论证明
**题解区其他很多证明本蒟蒻没看懂，这里提供一种简单的证明方式。**

观察字符串总共就 $3$ 个，变化规则为相同就为自己，不同就变为剩下的那个。这种变化应该是 ~~非常令人怀念~~ 非常熟悉的。可以给每个字符赋值。

这里令 $J = -1 ，O = 0 ，I = 1 $。

那么假设我们此时选择了 $A + B$ 两个字符变化后得到了 $C$，显然可以证明，$A+B+C$ 在**模** $3$ 意义下一定是 $0$。

所以，$C=-A-B$。可再次简化变化规则，即两数相加然后取反。

那么此时我们如果再拿 $C$ 去对 $A$ 进行一次变化会咋样？根据刚刚推出来的，相加取反，得到 $D= -(-A-B+A) = B$。

发现这时已经重复了，所以我们可以得出阶段性结论：**一个字符串与另一个字符串配对后最多产生一个新的字符串**。

那么带上这个结论，我们来回到题面证明状态数。

设题目给的三个串为 $A,B,C$ ，先任取两个串 $A，B$ 进行变化得到 $D=-A-B$。

由于 $D$ 是由 $A ，B$ 产生的，所以想要继续拓展状态只能选 $C$ 才有意义，那么就用 $D$ 再跟 $C$ 做一次变化，得到 $E = A+B-C$。

此时E是由 $D,C$ 变化而来的，根据刚刚的结论似乎可以重新跟 $A ，B$ 变化然后无限递归下去？但是，这种情况绝无可能。

我们继续变化，考虑分类讨论。

- **若 E 继续跟 A 变化：**
得到 $F = C-2A-B$，此时它只能 $B$ 或 $C$ 再变换，若选 $B$ 则得到新串为 $2A-C$ 。而由于这是在**模** $3$ 意义下，所以 $2A$ 跟 $-A$ 是等价的，即 $2A-C = -A-C$，而这个东西我们一会做 $A，C$ 变化时就会得到，这里出现重复。


  若选 $C$ 则得到$ 2A+B-2C = C-A+B$，后续只能再选 $A，B$。选 $A$ 则会成为 $-B-C$，会与 $B，C$时出现重复。选 B则有 $A-C-2B = A-C+B = E$，出现重复。

- **若 E 继续跟 B 变化：**
得到 $F=C-2B-A$，形式都跟刚刚是一样的，$A，B$ 都是我们任取的，所以也一定会有重复。


**所以综上，一个字符串最多只会贡献 $3$ 个新状态，显然是可接受的。**

## 实现
有了刚刚的证明，我们直接暴力处理出所有可能的状态（得手写哈希）然后存到 $map$ 里面，题干说的那个每次询问完清空资源库**完全无意义**，可以不管。

然后我们考虑维护 $T_j$ 的哈希值，把它当成一个 $n$ 位数，预处理出每个位权并用前缀和再维护起来，方便区间查询。

我们把每个字符当成数字（我取的是 $J=0,O=1,I=2$），然后每次的操作就可以理解为**区间推平**，再考虑到每次的查询肯定是要询问整个序列的和 ~~（并且我永远喜欢珂朵莉）~~ 那我们可以选择**珂朵莉树**来维护这个哈希值。

为了防止被卡，可以开一个全局变量 $ans$ 实时记录 $T_j$ 的哈希值，在每次区间推平时暴力遍历会被修改的所有颜色段，先在 $ans$ 上减去每个色段的贡献（利用前面维护的位权前缀和可以 $O(1)$），最后推平时再加上新加入的颜色段的贡献即可。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ull __int128
#define IT set<node>::iterator
ull MOD=99824435310007;
inline void read(int& a)//快读模板（读入数字用） 
{
	char ch=getchar();
	int s=0,w=1;
	while (ch < '0' or ch > '9')
	{
		if (ch == '-')
		{
			w=-1;
		}
		ch = getchar();
	}
	while (ch >= '0' and ch <= '9')
	{
		s = s*10 + ch -'0';
		ch = getchar();
	}
	a=s*w;
}
inline void write(int x)
{
	if (x < 0)
	{
		putchar('-');
		x=-x;
	}
	if (x > 9)
	{
		write(x/10);
	}
	putchar(x%10+'0');
	return;
}
ull qpow(int x,int y)
{
	ull ans=1,base=x;
	while (y > 0)
	{
		if (y&1)
		{
			ans*=base;
			ans%=MOD;
		}
		base*=base;
		base%=MOD;
		y/=2;
	}
	return ans;
}
string change(string s1,string s2)
{
	int n=s1.length();
	string s="";
	for (int i = 0;i < n;i++)
	{
		if (s1[i] == s2[i])
		{
			s+=s1[i];
		}
		else if ((s1[i] == 'J' and s2[i] == 'O') or (s2[i] == 'J' and s1[i] == 'O'))
		{
			s+='I';
		}
		else if ((s1[i] == 'J' and s2[i] == 'I') or (s2[i] == 'J' and s1[i] == 'I'))
		{
			s+='O';
		}
		else if ((s1[i] == 'I' and s2[i] == 'O') or (s2[i] == 'I' and s1[i] == 'O'))
		{
			s+='J';
		}
	}
	return s;
}
int base=233;
map<ull,bool> mp;
map<string,bool> mp2; 
string du[400005];
int fl=1,fr=0;
ull she[200];
string s,t;
ull quan[200005];
ull sum[200005];
struct node
{
	int l,r;
	mutable ull v;
	node(int L,int R=-1,int V=0):l(L),r(R),v(V){}
	bool friend operator<(node a,node b)
	{
		return a.l < b.l;
	}
};
set<node> tree;
ull ans=0;
IT cut(int pos)
{
	IT it = tree.lower_bound(node(pos));
	if (it != tree.end() and it -> l == pos)
	{
		return it;
	}
	it--;
	int l=it->l,r=it->r,v=it->v;
	tree.erase(it);
	tree.insert(node(l,pos-1,v));
	return tree.insert(node(pos,r,v)).first;
}
void gai(int l,int r,int v)
{
	IT itr=cut(r+1),itl=cut(l);
	for (IT it=itl;it != itr;it++)
	{
		ans+=MOD;
		ans-=(sum[it->r]+MOD-sum[it->l-1])%MOD*it->v;
		while (ans < 0)
		{
			ans+=MOD;
		}
		ans%=MOD;
	}
	ans+=(sum[r]+MOD-sum[l-1])%MOD*v;
	ans%=MOD;
	tree.erase(itl,itr);
	tree.insert(node(l,r,v));
	return;
}
signed main()
{
	int n,q,l,r;
	char c;
	//read(n);
	cin >> n;
	she['J']=0;
	she['O']=1;
	she['I']=2;
	for (int i = 1;i <= 3;i++)
	{
		//scanf("%s",&s);
		cin >> s;
		fr++;
		du[fr]=s;
		mp2[s]=1;
		ull qua=1,zhi=0;
		for (int j = 0;j < n;j++)
		{
			zhi+=qua*she[s[j]];
			zhi%=MOD;
			qua*=base;
			qua%=MOD;
		}
		mp[zhi]=1;
	}
	while (fl <= fr)
	{
		string fz=du[fl];
		for (int i = fl+1;i <= fr;i++)
		{
			if (fz==du[i])
			{
				continue;
			}
			string nw=change(fz,du[i]);
			if (mp2[nw] == 0)
			{
				mp2[nw]=1;
				fr++;
				du[fr]=nw;
				ull qua=1,zhi=0;
				for (int j = 0;j < n;j++)
				{
					zhi+=qua*she[nw[j]];
					zhi%=MOD;
					qua*=base;
					qua%=MOD;
				}
				mp[zhi]=1;
			}
		}
		fl++;
	}
	//read(q);
	cin >> q;
	//scanf("%s",&t);
	cin >> t;
	quan[1]=1;
	for (int i = 2;i <= n;i++)
	{
		quan[i]=quan[i-1]*base;
		quan[i]%=MOD;
	}
	for (int i = 1;i <= n;i++)
	{
		sum[i]=sum[i-1]+quan[i];
		sum[i]%=MOD;
	}
	tree.insert(node(1,n,0));
	for (int i = 0;i < n;i++)
	{
		gai(i+1,i+1,she[t[i]]);
	}
	if (mp[ans])
	{
		puts("Yes");
	}
	else
	{
		puts("No");
	}
	for (int i = 1;i <= q;i++)
	{
		cin >> l >> r;
		cin >> c;
		gai(l,r,she[c]);
		if (mp[ans])
		{
			puts("Yes");
			continue;
		}
		puts("No");
	}
	return 0;
}
```
PS：修改 $ans$ 时会有减法操作，记得不要让它为负了，还有本题数据强度较高，哈希的模数记得也弄强大一点。
