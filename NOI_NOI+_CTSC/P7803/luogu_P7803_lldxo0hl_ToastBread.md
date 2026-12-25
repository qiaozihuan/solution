第一次在考场上写紫题正解。

## 题解

先考虑 Subtask 1&2 怎么做。

Subtask 1&2 相当于：
- 区间修改，查询两个字符串是否相同。

然后做法就呼之欲出了，直接考虑哈希两个字符串，区间修改相当于区间改哈希值。显然能线段树维护。

---

接下来考虑正解。我们发现，杂交操作相当于是：
- 如果两个字符串第 $i$ 位相同，那么杂交后的这一位不变。
- 如果两个字符串第 $i$ 位不同，那么杂交后的这一位为 J,O,I 三个字符种没出现的那个字符。

由 [ARC117C](https://www.luogu.com.cn/problem/AT_arc117_c) 的经典结论，假设 J,O,I 分别对应 $0,1,2$，那么我们可以得到 $c_1+c_2+c_3 \equiv 0\pmod3$。因此我们有一个数学的方法来表示字符串的杂交。

我们断言，本质不同的杂交串个数至多为 $9$ 个。

:::info[所有的情况]

下面是所有 $9$ 种情况：
- $S_A$
- $S_B$
- $S_C$
- $3-S_A-S_B$
- $3-S_B-S_C$
- $3-S_A-S_C$
- $S_A+S_B-S_C$
- $S_B+S_C-S_A$
- $S_A+S_C-S_B$

如果你足够有耐心，可以尝试证明 $\binom{9}{2}=45$ 种情况都不能产生出新的串。写一个程序来验证也可以。

:::

相当于有 $9$ 个目标串的 Subtask 1&2，可以很轻易地扩展。

听说这个题好像卡单哈希，直接上双哈希就可以了。

## 代码

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

//双哈希 
#define hash1 131
#define mod1 998244353
#define hash2 20111227
#define mod2 1000000007

string s[11],ts;
string cross(string s1,string s2)//杂交操作 
{
	string s3=" ";
	for(int i = 1; i < s1.size(); i++)
	{
		if(s1[i]==s2[i]) s3+=s1[i];
		else if(s1[i]=='J')
		{
			if(s2[i]=='O') s3+='I';
			else s3+='O';
		}
		else if(s1[i]=='O')
		{
			if(s2[i]=='J') s3+='I';
			else s3+='J';
		}
		else
		{
			if(s2[i]=='J') s3+='O';
			else s3+='J';
		}
	}
	return s3;
}
map<string,int> mp;
int n,q,x,y,mul1[200005],mul2[200005],sumu1[200005],sumu2[200005],hs1[15],hs2[15];
char ch;

//维护字符串 T 哈希值的线段树 
struct node
{
	int l,r;
	char add;
	int val1,val2;
};
node t[800005];
void pushdown(int p)// 
{
	if(t[p].add)
	{
		t[p*2].val1=(((sumu1[t[p*2].r]-sumu1[t[p*2].l-1])*t[p].add)%mod1+mod1)%mod1;
		t[p*2].val2=(((sumu2[t[p*2].r]-sumu2[t[p*2].l-1])*t[p].add)%mod2+mod2)%mod2;
		t[p*2+1].val1=(((sumu1[t[p*2+1].r]-sumu1[t[p*2+1].l-1])*t[p].add)%mod1+mod1)%mod1;
		t[p*2+1].val2=(((sumu2[t[p*2+1].r]-sumu2[t[p*2+1].l-1])*t[p].add)%mod2+mod2)%mod2;//前缀和优化区间修改
		t[p*2].add=t[p].add;
		t[p*2+1].add=t[p].add;
		t[p].add=0;
	}
	return;
}
void pushup(int p)
{
	t[p].val1=(t[p*2].val1+t[p*2+1].val1)%mod1;
	t[p].val2=(t[p*2].val2+t[p*2+1].val2)%mod2; 
	return;
}
void build(int p,int l,int r)
{
	t[p].l=l;
	t[p].r=r;
	t[p].add=0;
	if(l==r)
	{
		t[p].val1=(mul1[l]*ts[l])%mod1;
		t[p].val2=(mul2[l]*ts[l])%mod2;
		return;
	}
	int mid=(l+r)>>1;
	build(p*2,l,mid);
	build(p*2+1,mid+1,r);
	pushup(p);
	return;
}
void update(int p,int l,int r,char ch)
{
	if(t[p].l>=l&&t[p].r<=r)
	{
		t[p].add=ch;
		t[p].val1=(((sumu1[t[p].r]-sumu1[t[p].l-1])*ch)%mod1+mod1)%mod1;
		t[p].val2=(((sumu2[t[p].r]-sumu2[t[p].l-1])*ch)%mod2+mod2)%mod2;//前缀和优化区间修改 
		return;
	}
	pushdown(p);
	int mid=(t[p].l+t[p].r)>>1;
	if(l<=mid) update(p*2,l,r,ch);
	if(r>mid) update(p*2+1,l,r,ch);
	pushup(p);
	return;
}

int gethsh(int op,string str)//哈希一个字符串 
{
	int ret=0;
	if(op==1)
	{
		for(int i = 1; i <= n; i++)
		{
			ret=(ret+mul1[i]*str[i])%mod1;
		}
	}
	else
	{
		for(int i = 1; i <= n; i++)
		{
			ret=(ret+mul2[i]*str[i])%mod2;
		}
	}
	return ret;
}
bool isok()//依次检查9个字符串，判断是否一样 
{
	for(int i = 1; i <= 9; i++)
	{
		if(t[1].val1==hs1[i]&&t[1].val2==hs2[i]) return 1;
	}
	return 0;
}
signed main()
{
	cin>>n;
	mul1[0]=1;
	mul2[0]=1;
	for(int i = 1; i <= n; i++)
	{
		mul1[i]=(mul1[i-1]*hash1)%mod1;
		mul2[i]=(mul2[i-1]*hash2)%mod2;
		sumu1[i]=(sumu1[i-1]+mul1[i])%mod1;
		sumu2[i]=(sumu2[i-1]+mul2[i])%mod2;
	}
	cin>>s[1]>>s[2]>>s[3];
	s[1]=' '+s[1];
	s[2]=' '+s[2];
	s[3]=' '+s[3];
	s[4]=cross(s[1],s[2]);
	s[5]=cross(s[2],s[3]);
	s[6]=cross(s[3],s[1]);
	s[7]=cross(s[4],s[5]);
	s[8]=cross(s[5],s[6]);
	s[9]=cross(s[6],s[4]);//求所有的杂交字符串 
	for(int i = 1; i <= 9; i++)
	{
		hs1[i]=gethsh(1,s[i]);
		hs2[i]=gethsh(2,s[i]);
	}
	cin>>q>>ts;
	ts=' '+ts;
	build(1,1,n);
	if(isok()) cout<<"Yes\n";
	else cout<<"No\n";
	for(int i = 1; i <= q; i++)
	{
		cin>>x>>y>>ch;
		update(1,x,y,ch);
		if(isok()) cout<<"Yes\n";
		else cout<<"No\n";
	}
}
```
:::
