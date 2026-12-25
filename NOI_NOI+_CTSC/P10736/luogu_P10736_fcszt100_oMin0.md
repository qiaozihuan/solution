## 分析

提供一个暴力做法。

考虑直接进行 DP，设 $f_{i,j}$ 表示考虑前缀 $i$，$i$ 号格子挖 $j$ 层的最大价值，那么有简单转移式 $f_{i,j}=\max\{f_{i-1,j-1},f_{i-1,j},f_{i-1,j+1}\}+p_i\times j$。

这样做显然是 $O(n^2)$ 的，但我们可以打表猜到 DP 数据关于 $j$ 是单峰的，那么前面的 $\max$ 就在 $j\in [0,pos-1],[pos,pos],[pos,i]$ 时分别取到 $j+1,j,j-1$。——事实上也很好归纳证明它是凸的，因为凸函数在峰顶拆成两段并加入平台后还是凸的，并且凸函数叠加一条直线也还是凸的，而这两点是转移的实质。

于是用平衡树维护其差分数组。每次从 $i\rightarrow i+1$ 转移时先找出最大值位置 $pos$，然后分裂成 $[0,pos],[pos+1,i]$ 两部分（你需要把 $[0,0]$ 删去），在中间插入两个 $0$，再把 $p_i$ 的贡献加上去即可。这些维护是简单的。

于是结束了，时间复杂度 $O(n\log n)$。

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
#define int long long
#define ll long long
#define ull unsigned long long
mt19937 rnd(time(0));
mt19937_64 rndl(time(0));

int n,p[250005];

struct fhq
{
	int sz,rd,ls,rs,num,tagadd,sum;
}tree[500005];
int rt,cntd;

#define sz(x) tree[x].sz
#define rd(x) tree[x].rd
#define ls(x) tree[x].ls
#define rs(x) tree[x].rs
#define n(x) tree[x].num
#define tg(x) tree[x].tagadd
#define s(x) tree[x].sum

int getn(int k) {cntd++; sz(cntd)=1,rd(cntd)=rnd(),n(cntd)=s(cntd)=k; return cntd;}
void push_up(int p) {sz(p)=sz(ls(p))+sz(rs(p))+1; s(p)=s(ls(p))+n(p)+s(rs(p));}
void cza(int k,int p) {n(p)+=k; tg(p)+=k; s(p)+=sz(p)*k;}
void push_down(int p) {if(tg(p)) cza(tg(p),ls(p)),cza(tg(p),rs(p)),tg(p)=0;}

void split(int k,int p,int &x,int &y)
{
	if(!p) return x=y=0,void(); push_down(p);
	if(sz(ls(p))>=k) split(k,ls(p),x,ls(y=p));
	else split(k-sz(ls(p))-1,rs(p),rs(x=p),y); push_up(p);
}
int merge(int p,int q)
{
	if(!p||!q) return p+q; push_down(p); push_down(q);
	if(rd(p)<rd(q)) return rs(p)=merge(rs(p),q),push_up(p),p;
	else return ls(q)=merge(p,ls(q)),push_up(q),q;
}
int askwz()
{
	int p=rt,na=0;
	while(p)
	{
		push_down(p);
		if(n(p)<0) p=ls(p);
		else na+=sz(ls(p))+1,p=rs(p);
	}
	return na;
}

signed main()
{
	cin>>n;
	for(int i=1;i<=n;i++) cin>>p[i]; rt=merge(rt,getn(0));
	for(int i=1;i<=n;i++)
	{
		int wz=max(0ll,askwz()-1),rtl=0,rtr=0,rtll=0,rtlm=0,rtlr=0;
	//	cout<<i<<" "<<wz<<" "<<sz(rt)<<" "<<n(rt)<<endl;
		split(wz+1,rt,rtl,rtr); 
		int lmx=s(rtl);
	//	cout<<i<<" "<<wz<<" "<<s(rtl)<<endl;
		if(wz==0)
		{
			rt=merge(getn(0),rtr); cza(p[i],rt); rt=merge(rtl,rt);
		}
		else
		{
			split(1,rtl,rtll,rtlr); split(1,rtlr,rtlm,rtlr); cza(n(rtll),rtlm);
			rtlr=merge(rtlr,getn(0)); rtlr=merge(rtlr,getn(0));
			rt=merge(rtlr,rtr); cza(p[i],rt); rt=merge(rtlm,rt);
		}
	}
	int rtl=0,rtm=0,rtr=0;
	split(1,rt,rtl,rtr); split(1,rtr,rtm,rtr);
	cout<<max(n(rtl),n(rtl)+n(rtm))<<endl;
}//
```
