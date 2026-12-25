首先把输入进来的每一个数都对 $C$ 取模，然后分类讨论：

1. $C\le x+y<C$ ，那么只需要求出来最大值和次大值一加就好了。

2. $x+y<C$ ，此时我们发现现在一共有 $O(n^2)$ 种数对，我们要想办法把它优化到 $O(n)$ 对，我们发现如果有两个数对 $(x,y)$ 和 $(y,z)$ 满足 $x\ge y$ ，则只需要留下 $(x,y)$ 一对即可。然后我们就只留下了 $O(n)$ 个数对，具体实现时我们需要维护两个 $set$ ，一个维护原数，叫做 $num$ ，一个维护数对和，叫做 $sum$ 。如果是加入一个数 $x$ ，那么先将其插入 $num$ ，然后再调用 $match(x)$ ，如果是删除的话，若 $x$ 有最优匹配，设 $x$ 的最优匹配为 $y$ ，那就先删除 $x$ 如果 $x$ 有最优匹配再调用 $match(y)$ 。

   $match(x)$ 的具体实现是先在 $num$ 中删除 $x$ 然后再找到 $x$ 在 $num$ 中的最优匹配 $y$ ，如果 $y$ 未被匹配，那就直接匹配 $x$ 和 $y$ ，否则找到 $y$ 的最优匹配 $z$ ，如果 $x\ge z$ 那么就去掉 $y,z$ 的匹配，然后添加 $x,y$ 的匹配。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define il inline
struct IO
{
	static const int Size=(1<<21);
	char buf[Size],*p1,*p2;
	int st[105],Top;
	~IO(){clear();}
	il void clear(){fwrite(buf,1,Top,stdout);Top=0;}
	il char gc(){return p1==p2&&(p2=(p1=buf)+fread(buf,1,Size,stdin),p1==p2)?EOF:*p1++;}
	il void pc(const char c){Top==Size&&(clear(),0);buf[Top++]=c;}
	il IO& operator >>(char& c){while(c=gc(),c==' ' || c=='\n' || c=='\r');return *this;}
	template<typename T>il IO& operator >>(T& x)
	{
		x=0;bool f=0;char c=gc();
		while(!isdigit(c)){if(c=='-') f=1;c=gc();}
		while(isdigit(c)){x=(x<<1)+(x<<3)+(c^48);c=gc();}
		f?x=-x:0;
		return *this;
	}
	il IO& operator >>(string& s)
	{
		s="";char c=gc();
		while(c==' ' || c=='\n' || c=='\r') c=gc();
		while(c!=' ' && c!='\n' && c!='\r' && c!=EOF) s+=c,c=gc();
		return *this;
	}
	il IO& operator <<(const char c){pc(c);return *this;}
	template<typename T> il IO& operator <<(T x)
	{
		if(x<0) pc('-'),x=-x;
		do st[++st[0]]=x%10,x/=10;while(x);
		while(st[0]) pc(st[st[0]--]+'0');
		return *this;
	}
	il IO& operator <<(const string s){for(auto c:s) pc(c);return *this;}
	il IO& operator <<(const char* c){for(int i=0;c[i];i++) pc(c[i]);return *this;}
} fin,fout;
set<pair<int,int> > num;
multiset<int> sum;
unordered_map<int,int> p;
int n,C;
void match(int x)
{
	num.erase({x%C,x});
	auto tmp=num.lower_bound({C-x%C,0});
	if(tmp!=num.begin())
	{
		tmp--;
		int y=(*tmp).second;
		if(p.find(y)==p.end())
		{
			p[y]=x;p[x]=y;
			sum.insert((x+y)%C);
		}
		else
		{
			int z=p[y];
			if(z%C<x%C)
			{
				p.erase(z);
				sum.erase(sum.find((y+z)%C));
				p[y]=x;p[x]=y;
				sum.insert((x+y)%C);
			}
		}
	}
	num.insert({x%C,x});
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	int lstans=0;fin>>n>>C;
	while(n--)
	{
		int op,x;fin>>op>>x;x^=lstans;
		if(op==1)
		{
			num.insert({x%C,x});
			match(x);
		}
		else
		{
			num.erase({x%C,x});
			if(p.find(x)!=p.end())
			{
				int y=p[x];
				sum.erase(sum.find((x+y)%C));
				p.erase(x);
				p.erase(y);
				match(y);
			}
		}
		if(num.size()<=1)
		{
			lstans=0;
			fout<<"EE\n";
		}
		else
		{
			lstans=0;
			if(sum.size()) lstans=*(--sum.end());
			lstans=max(lstans,((*(--num.end())).first+(*(--(--num.end()))).first)%C);
			fout<<lstans<<"\n";
		}
	}
	return 0;
}
```
