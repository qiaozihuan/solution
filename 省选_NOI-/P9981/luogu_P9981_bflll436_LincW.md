这道题如果去掉字典序最小的要求，解法就是显然的：记忆化搜索一下，继承后续最长的相邻节点就行。

瓶颈就是比较两个节点的后续的字典序的复杂度。直接暴力做单次查询是 $O(m)$ 的，显然无法接受。

所以可以想想字典序比较算法有什么。

比较容易想到的是哈希+二分，这样就可以将查询复杂度降到 $O(\log m)$。

但这样还有问题，时间复杂度够了，但是哈希数组还是开不下（对于每个节点都要开一个 $O(m)$ 的数组）。

考虑使用倍增记录路径信息（途经点、标签和、哈希值），然后这道题就做完了。

时间复杂度 $O(n\log^2 m+m)$，空间复杂度 $O(n\log m+m)$。

参考代码（常数有点大）：

```cpp
#include<iostream>
#include<vector>
using namespace std;
typedef long long ll;
typedef pair<int,ll> pil;
const int N=200000+5;
const int LOG2N=20+5;
const int P=1001015413;
const int B=13331;
vector<int> adj[N];
vector<int> id[N];
int len[N];
ll sum[N];
int to[N][LOG2N];
int tid[N][LOG2N];
ll p[N][LOG2N];
int lg[N];
ll pw[N];
bool vis[N];
int n,m;
int get_to(int pt,int i)
{
	if(1<<lg[i]==i) return to[pt][lg[i]];
	else return get_to(to[pt][lg[i]],i-(1<<lg[i]));
}
int get_tid(int pt,int i)
{
	if(1<<lg[i]==i) return tid[pt][lg[i]];
	else return get_tid(to[pt][lg[i]],i-(1<<lg[i]));
}
ll get_p(int pt,int i)
{
	if(1<<lg[i]==i) return p[pt][lg[i]];
	else return (get_p(to[pt][lg[i]],i-(1<<lg[i]))*pw[1<<lg[i]]%P+p[pt][lg[i]])%P;
}
int read()
{
	int res=0;
	char c=0;
	while((c>'9' || c<'0'))
	{
		c=getchar();
	}
	while(c<='9' && c>='0')
	{
		res*=10;
		res+=(ll)(c-'0');
		c=getchar();
	}
	return res;
}
bool cmp(int pt1,int pt2,int l,int r)
{
	if(l==r)
	{
		return get_tid(pt1,l)<get_tid(pt2,l);
	}
	int mid=(l+r)>>1;
	if(get_p(pt1,mid)!=get_p(pt2,mid))
	{
		return cmp(pt1,pt2,l,mid);
	}
	else
	{
		return cmp(pt1,pt2,mid+1,r);
	}
}
void dfs(int cur)
{
	vis[cur]=1;
	int cb=0,cw=1000000005; 
	for(int i=0;i<adj[cur].size();++i)
	{
		if(!vis[adj[cur][i]])
		{
			dfs(adj[cur][i]);
		}
		if(len[cb]<len[adj[cur][i]])
		{
			cb=adj[cur][i];
			cw=id[cur][i];
		}
		else if(len[cb]==len[adj[cur][i]])
		{
			if(id[cur][i]<cw)
			{
				cb=adj[cur][i];
				cw=id[cur][i];
			}
			else if(id[cur][i]==cw)
			{
				if(len[cb]!=0&&cmp(adj[cur][i],cb,1,len[cb]))
				{
					cb=adj[cur][i];
					cw=id[cur][i];
				}
			}
		}
	}
	if(cw==1000000005)
	{
		return;
	}
	for(int i=1;i<=lg[len[cb]+1];++i)
	{
		to[cur][i]=get_to(cb,(1<<i)-1);
	}
	to[cur][0]=cb;
	for(int i=1;i<=lg[len[cb]+1];++i)
	{
		tid[cur][i]=get_tid(cb,(1<<i)-1);
	}
	tid[cur][0]=cw;
	for(int i=1;i<=lg[len[cb]+1];++i)
	{
		p[cur][i]=(get_p(cb,(1<<i)-1)*B%P+cw)%P;
	}
	p[cur][0]=cw%P;
	sum[cur]=sum[cb]+cw;
	len[cur]=len[cb]+1;
}
int main()
{
	n=read();
	m=read();
	pw[0]=1;
	lg[1]=0;
	for(int i=2;i<=n;++i)
	{
		lg[i]=lg[i/2]+1;
	} 
	for(int i=1;i<=n;++i)
	{
		pw[i]=pw[i-1]*B%P;
	}
	for(int i=1;i<=m;++i)
	{
		int a,b,l;
		a=read();
		b=read();
		l=read();
		adj[a].push_back(b);
		id[a].push_back(l);
	}
	for(int i=1;i<=n;++i)
	{
		if(!vis[i])
		{
			dfs(i);
		}
	}
	for(int i=1;i<=n;++i)
	{
		printf("%d %lld\n",len[i],sum[i]);
	}
	return 0;
}
```

另外感觉这个做法不太好写。
