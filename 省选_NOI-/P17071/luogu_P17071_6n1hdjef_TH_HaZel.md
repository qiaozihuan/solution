tmd 赛时饭堂了，忘了自己写的倍增了，赛后幡然醒悟。

显然，将这个关系建成一张图，由于所有节点出度皆为 $1$，则一定会出现环。所以本质上就是对这个图上长度为 $n$ 的路径进行排序。

用倍增维护每个节点走若干步到达的节点。具体地，设 $f_{i,j}$ 为 $i$ 号节点走 $\color{red}{2^{j-1}}$ 步到达的节点。特别地，令 $f_{i,0}=i$。

这里倍增的特殊定义是为了处理基数排序的第一关键字。

于是我们就可以套 SA 板子了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int t,n,m,p;
int sa[150010],rk[150010],oldsa[150010],oldrk[150010];
int nxt[150010][21];
int cnt[150010];
string s;
void jishu_sort(int w)
{
	fill(cnt,cnt+1+m,0);
	memcpy(oldsa,sa,sizeof(int)*(n+5));
	for(int i=1;i<=n;i++)
		cnt[rk[nxt[oldsa[i]][w]]]++;
	for(int i=1;i<=m;i++)cnt[i]+=cnt[i-1];
	for(int i=n;i>=1;i--)sa[cnt[rk[nxt[oldsa[i]][w]]]--]=oldsa[i];
}
void get_rk(int w)
{
	p=0;
	for(int i=1;i<=n;i++)
	{
		if(oldrk[sa[i]]!=oldrk[sa[i-1]] or oldrk[nxt[sa[i]][w]]!=oldrk[nxt[sa[i-1]][w]])p++;
		rk[sa[i]]=p;
	}
	memcpy(oldrk,rk,sizeof(int)*(n+5));
}
void solve()
{
	cin>>n;
	cin>>s;
	s=' '+s;
	for(int i=1;i<=n;i++)
	{
		nxt[i][0]=i;
		nxt[i][1]=((i-1)*(i-1)+1)%n+1;
	}
	for(int i=2;i<=20;i++)
	{
		for(int j=1;j<=n;j++)
		{
			nxt[j][i]=nxt[nxt[j][i-1]][i-1];
		}
	}
	m=10;
	for(int i=1;i<=n;i++)
		sa[i]=i,oldrk[i]=rk[i]=s[i]-'0';
	jishu_sort(0);
	get_rk(0);
	for(int w=1;w<n;w<<=1,m=p)
	{
        int ww=__lg(w)+1;//注意这里，赛时没注意
		jishu_sort(ww);
		jishu_sort(0);
		get_rk(ww);
		if(p==n)break;
	}
	int ans=sa[n];
	for(int i=1;i<=n;i++)
	{
		cout<<s[ans];
		ans=nxt[ans][1];
	}
	cout<<'\n';
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>t;
	for(int i=1;i<=t;i++)
	{
		cout<<"Case #"<<i<<": ";
		solve();
	}
} 
```
