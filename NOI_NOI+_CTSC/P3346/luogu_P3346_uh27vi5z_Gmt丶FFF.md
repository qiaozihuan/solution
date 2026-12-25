广义 SAM 板题，但有值得去思考的点。

在序列上找本质不同的子串就用 SAM 即可，而本题是在树上找，可以想到我们用广义 SAM 解决多个字符串的问题时是在字典树上建出 SAM，而本题也同理，我们在树上建出 广义 SAM，每个点的 last 设为父亲即可。

而由于这题是无根树，所以我们需要对于于每一个可能的根建，那这样时空复杂度会退化到 $O(n^2)$，所以我们考虑题中还有一个性质，即为叶子节点最多只有 $20$ 个，那么我们直接枚举每一个叶子作为根即可，这样一定能把所有情况考虑完。

证明：实际上每个串我们需要考虑正和反，而从这个串的两个端点延伸出去一定会到达至少两个不同的叶子，所以一定能统计到。

然后不知道有没有人跟我有一样的问题，假设我们插入两次相同的串能否正确统计，我尝试插入了两次 $00$ 这个串，发现第二次插入的 $00$ 与第一次并列，且不与根节点联通（在不算回边的情况下），所以不会出问题。

至于答案统计很简单，即为 $\sum len_i-len_{fa_i}$。

时间复杂度：$O(kn)$，其中 $k$ 为叶子节点数，且 $k\in [1,20]$。

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<queue>
#include<vector>
using namespace std;
const int N=4e6+5;
int n,m,cnt,last[N],l[N],s[N],r[N],fa[N];
vector<int>t[N],b[N];
struct node
{
	int son[11],link,len,num;
}a[N];
queue<int>q;
void dfs(int x)
{
	int len=b[x].size();
	for(int i=0;i<len;i++)
	{
		dfs(b[x][i]);
		a[x].num+=a[b[x][i]].num;
	}
}
void build(int y)
{
	for(int i=1;i<=n;i++)last[i]=fa[i]=l[i]=0;
	q.push(0);
	t[0].clear();
	t[0].push_back(y);
	a[0].link=-1;
	while(!q.empty())
	{
		int now=q.front();
		q.pop();
		int len=t[now].size();
		for(int i=0;i<len;i++)
		{
			if(fa[now]==t[now][i])continue;
			fa[t[now][i]]=now;
//			if(a[last[now]].son[s[t[now][i]]])
//			{
//				q.push(t[now][i]);
//				last[t[now][i]]=a[last[now]].son[s[t[now][i]]];
//				continue;
//			}
			int p=last[now],x=++cnt;
			l[t[now][i]]=l[now]+1;
			a[x].len=l[now]+1;
			a[x].num=1;
			while(p!=-1&&!a[p].son[s[t[now][i]]])a[p].son[s[t[now][i]]]=x,p=a[p].link;
			if(p==-1)a[x].link=0;
			else
			{
				int q=a[p].son[s[t[now][i]]];
				if(a[p].len+1==a[q].len)a[x].link=q;
				else
				{
					int tt=++cnt;
					a[tt]=a[q];
					a[tt].len=a[p].len+1;
					a[tt].num=0;
					while(p!=-1&&a[p].son[s[t[now][i]]]==q)a[p].son[s[t[now][i]]]=tt,p=a[p].link;
					a[q].link=a[x].link=tt;
				}
			}
			last[t[now][i]]=x;
			q.push(t[now][i]); 
		}
	}
//	for(int i=0;i<=cnt;i++)
//	{
//		cout<<i<<" "<<a[i].link<<" "<<a[i].len<<" :\n"; 
//		for(int j=0;j<=1;j++)cout<<a[i].son[j]<<" ";
//		cout<<endl;
//	}
}
long long query()
{
	long long res=0;
	for(int i=1;i<=cnt;i++)res+=(a[i].len-a[a[i].link].len);
	return res;
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%d",&s[i]);
	for(int i=1;i<n;i++)
	{
		int x,y;
		scanf("%d%d",&x,&y);
		t[x].push_back(y);
		t[y].push_back(x);
		r[x]++;
		r[y]++; 
	}
	for(int i=1;i<=n;i++)if(r[i]<=1)build(i);
	for(int i=1;i<=cnt;i++)b[a[i].link].push_back(i);
	dfs(0);
	long long res=query();
	printf("%lld",res);
	return 0;
}
```
