## 分析

对于子串的出现次数的问题，用后缀自动机（SAM）解决。

本题要统计每个子串的出现次数，然后按出现次数分类计数。

SAM 中，一个状态的出现次数等于它所有后继（包括它自己）的 $cnt$ 值之和，按 $\operatorname{len}$ 从大到小对状态进行基数排序，这样就可以从长到短遍历，将当前状态的 $cnt$ 累加到它的 $\operatorname{link}$ 上。

最后计数，对于每个状态 $u$，它贡献了 `st[u].len-st[st[u].link].len` 个不同长度的子串，这些子串的出现次数都是 $cnt_u$。

## AC Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2e6+7; // 两倍
int sz,last;
int cnt[maxn],a[maxn],id[maxn],ans[maxn];
struct MoonHalo
{
	int next[26],link,len;
	MoonHalo()
	{
		memset(next,-1,sizeof(next));
		link=-1,len=0;
	}
}st[maxn];
int newnode()
{
	st[sz]=MoonHalo();
	return sz++;
}
void extend(int c)
{
	int cur=newnode();
	st[cur].len=st[last].len+1;
	cnt[cur]=1;
	int p=last;
	while(p!=-1&&st[p].next[c]==-1)
	{
		st[p].next[c]=cur;
		p=st[p].link;
	}
	if(p==-1) st[cur].link=0;
	else
	{
		int q=st[p].next[c];
		if(st[p].len+1==st[q].len) st[cur].link=q;
		else
		{
			int cl=newnode();
			st[cl]=st[q];
			st[cl].len=st[p].len+1;
			while(p!=-1&&st[p].next[c]==q)
			{
				st[p].next[c]=cl;
				p=st[p].link;
			}
			st[q].link=st[cur].link=cl;
		}
	}
	last=cur;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	string s;
	cin>>s;
	newnode();
	for(int i=0;i<s.size();i++) extend(s[i]-'a');
	for(int i=0;i<sz;i++) a[st[i].len]++;
	for(int i=1;i<=s.size();i++) a[i]+=a[i-1];
	for(int i=0;i<sz;i++) id[--a[st[i].len]]=i;
    for(int i=sz-1;i>=1;i--)
    {
        int u=id[i];
        cnt[st[u].link]+=cnt[u];
    }
	// 统计每个出现次数对应的子串数量
    // 对于每个状态 u，它代表了一组长度在 (st[st[u].link].len+1,st[u].len] 的子串
    // 子串的出现次数是 cnt[u]
	for(int i=1;i<sz;i++) ans[cnt[i]]+=st[i].len-st[st[i].link].len;
	for(int i=1;i<=s.size();i++) cout<<ans[i]<<'\n';
	return 0;
}
```
