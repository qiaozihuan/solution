[**题目传送门**](https://www.luogu.com.cn/problem/P7456)

没有 SA 的题解不是很认可，于是写一发。

## 题目分析

首先把所有串扔一起跑一遍 SA。

考虑对于文本串的一个位置，其**向后**可以匹配到哪。

不难发现，答案就是所有后缀排序后这个位置向前或向后的第一个与这个后缀 $\operatorname{lcp}$ 等于长度的模式串。可以通过单调栈维护。

举个例子：

```markdown
1 :#
2 :#ab#ba#
3 :#ba#
4 :a#           
5 :ab#ab#ba#    +
6 :ab#ba#       <
7 :abab#ab#ba#  +
8 :b#ab#ba#     +
9 :b#ba#
10:ba#          <
11:bab#ab#ba#   +
```

其中 `<` 以模式串开头，`+` 以文本串后缀开头。

从上往下扫：

……

当 `i=5` 时，栈中为空；

当 `i=6` 时，这个后缀入栈；

当 `i=7` 时，当前 $height$ 大于栈顶，无元素出栈。原串位置为 $1$ 的地方可以匹配至 $sa[i]+length[stack[top]]-1=1+2-1=2$；

当 `i=8` 时，当前 $height$ 小于栈顶，意味着当前后缀与前一个模式串的 $\operatorname{lcp}$ 小于其长度，不可能再产生贡献，故出栈。

……

以此类推，反过来再做一遍。

然后就是线段树优化 DP 了 ~~，较为简单，就不写了~~。

（可能说的有些过于抽象了，可以看看代码 qwq）

## Code

```cpp
#include<bits/stdc++.h>
//#include<bits/extc++.h>
using namespace std;
using ll=long long;
using ld=long double;
//#define int ll
using pii=pair<int,int>;
bool Mst;
const int N=1e6+5,inf=1e9;
char s[N];
bool txt[N];
int len[N],sa[N<<1],rk[N<<1],old[N],cnt[N],id[N],he[N];
int st[N],top,pre[N],dp[N],t[N<<2];
inline int ls(int id){return id<<1;}
inline int rs(int id){return id<<1|1;}
inline void push_up(int id){t[id]=min(t[ls(id)],t[rs(id)]);}
void build(int l,int r,int id)
{
	t[id]=inf;
	if(l==r) return;
	int m=(l+r)>>1;
	build(l,m,ls(id)),build(m+1,r,rs(id));
}
void update(int s,int x,int id,int nl,int nr)
{
	if(nl==nr) return t[id]=x,void();
	int m=(nl+nr)>>1;
	if(s<=m) update(s,x,ls(id),nl,m);
	else update(s,x,rs(id),m+1,nr);
	push_up(id);
}
int query(int l,int r,int id,int nl,int nr)
{
	if(l<=nl&&r>=nr) return t[id];
	int m=(nl+nr)>>1,res=inf;
	if(l<=m) res=min(res,query(l,r,ls(id),nl,m));
	if(r>m) res=min(res,query(l,r,rs(id),m+1,nr));
	return res;
}
bool Med;
signed main()
{
//	cerr<<"Memory Size: "<<abs((&Med)-(&Mst))/1024.0/1024<<" MB\n";
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int c,n=0,m=128,p=0,cur=0;
	cin>>c;
	string str;
	cin>>str;
	int l=str.length();
	for(char c:str) s[++n]=c,txt[n]=1; // txt：是否是文本串
	s[++n]='#';
	for(int i=1;i<=c;i++)
	{
		cin>>str;
		len[n+1]=str.length(); // len：是否是模式串开头 并记录长度
		for(char ch:str) s[++n]=ch;
		s[++n]='#';
	}
	for(int i=1;i<=n;i++) cnt[rk[i]=s[i]]++;
	for(int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
	for(int i=n;i>=1;i--) sa[cnt[rk[i]]--]=i;
	for(int w=1;;w<<=1,m=p)
	{
		p=cur=0;
		memset(cnt,0,sizeof(cnt));
		memcpy(old,rk,sizeof(old));
		for(int i=n-w+1;i<=n;i++) id[++cur]=i;
		for(int i=1;i<=n;i++) if(sa[i]>w) id[++cur]=sa[i]-w;
		for(int i=1;i<=n;i++) cnt[rk[i]]++;
		for(int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
		for(int i=n;i>=1;i--) sa[cnt[rk[id[i]]]--]=id[i];
		for(int i=1;i<=n;i++)
			if(old[sa[i]]==old[sa[i-1]]&&old[sa[i]+w]==old[sa[i-1]+w]) rk[sa[i]]=p;
			else rk[sa[i]]=++p;
		if(p==n) break;
	}
	for(int i=1,k=0;i<=n;i++,k-=!!k) if(rk[i]!=1)
	{
		int j=sa[rk[i]-1];
		while(i+k<=n&&j+k<=n&&s[i+k]==s[j+k]) k++;
		he[rk[i]]=k;
	} // 以上均为 SA 板子
	for(int i=1;i<=n;i++) pre[i]=i; // dp[i] 可以从 dp[i+1]~dp[pre[i]] 转移过来
	for(int i=1;i<=n;i++)
	{
		while(top&&he[i]<len[sa[st[top]]]) top--; // 若 height<len 则不可能产生贡献
		if(len[sa[i]]) st[++top]=i; // 是模式串就进栈
		else if(txt[sa[i]]) pre[sa[i]]=max(pre[sa[i]],sa[i]+len[sa[st[top]]]); // 注：这里可能和上文讲的有些不同，因为转移时需要再往后一位，所以这里就没减一了
	}
	top=0;
	for(int i=n;i>=1;i--)
	{
		while(top&&he[i+1]<len[sa[st[top]]]) top--; // 注意这里是 i+1，不要写错了
		if(len[sa[i]]) st[++top]=i;
		else if(txt[sa[i]]) pre[sa[i]]=max(pre[sa[i]],sa[i]+len[sa[st[top]]]);
	}
#define root 1,1,l+1	
	build(1,l+1,1),update(l+1,0,root);
	for(int i=l;i>=1;i--) update(i,dp[i]=query(i,pre[i],root)+1,root);
	cout<<(dp[1]>=inf?-1:dp[1])<<"\n";
	return 0;
}
```
