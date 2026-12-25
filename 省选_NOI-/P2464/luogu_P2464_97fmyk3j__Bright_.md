补一篇**动态开点线段树**的题解。

注意到查询的操作只与一个编码 $K$ 有关，其他编码的书都不需要考虑。我们可以对每种编码分别建立一棵维护值域 $[1,N]$ 的线段树。对于每种编码的线段树，如果位置 $i$ 为 $1$，则表示这种编码的书在第 $i$ 书位放置了，为 $0$ 则表示没有放置。

- 对初始书架预处理：相当于对每个 $1 \le i \le N$，在编码 $A_i$ 的线段树上，将位置 $i$ 的值加 $1$。
- 替换操作：要将第 $A$ 书位的书取下，再将一本编码为 $P$ 的书放在第 $A$ 书位。设原来第 $A$ 书位的书的编码为 $book_A$，那么我们在编码 $book_A$ 的线段树上将位置 $A$ 的值减 $1$，在编码 $P$ 的线段树上将位置 $A$ 的值加 $1$ 即可，然后把 $book_A$ 的值更新为 $P$。
- 查询操作：要查询编码为 $K$ 的书在第 $A$ 到第 $B$ 书位放置了多少本。在编码 $K$ 的线段树上查询 $[A,B]$ 的区间和即可。

但是，如果把每棵树都完整地建出来，空间开销将无法承受，而实际上线段树有效节点总数只有 $O((N+M) \log N)$ 级别，使用[动态开点线段树](https://oi-wiki.org/ds/seg/#%E5%8A%A8%E6%80%81%E5%BC%80%E7%82%B9%E7%BA%BF%E6%AE%B5%E6%A0%91)即可解决空间问题。

另外，由于编码值域很大，达到 $2^{31}-1$，我们需要对编码进行类似离散化的处理，当出现一个新的编码时为它分配一个编号。最多只会有 $(N+M)$ 种不同的编码，所以分配的编号不会超过 $(N+M)$ 个。

程序总体时间复杂度和空间复杂度均为 $O((N+M) \log N)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long

int n,m;
int book[100005];
unordered_map<int,int> id;
int cnt;

struct segtree
{
	int lc,rc,dat;
}
tr[4000006];
int root[200005];
int tot;

void change(int &p,int l,int r,int x,int k)
{
	if (!p) p=++tot;
	if (l==r)
	{
		tr[p].dat+=k;
		return;
	}
	int mid=(l+r)>>1;
	if (x<=mid) change(tr[p].lc,l,mid,x,k);
	else change(tr[p].rc,mid+1,r,x,k);
	tr[p].dat=tr[tr[p].lc].dat+tr[tr[p].rc].dat;
	return;
}

int ask(int p,int l,int r,int ql,int qr)
{
	if (!p) return 0;
	if (ql<=l&&r<=qr) return tr[p].dat;
	int ans=0;
	int mid=(l+r)>>1;
	if (ql<=mid) ans+=ask(tr[p].lc,l,mid,ql,qr);
	if (qr>mid) ans+=ask(tr[p].rc,mid+1,r,ql,qr);
	return ans;
}

int main()
{
	scanf("%d%d",&n,&m);
	for (int i=1,a;i<=n;i++)
	{
		scanf("%d",&a);
		book[i]=a;
		if (id.find(a)==id.end()) id[a]=++cnt;
		change(root[id[a]],1,n,i,1);
	}
	char op[3];
	int a,b,p,k;
	while (m--)
	{
		scanf("%s",op);
		if (op[0]=='C')
		{
			scanf("%d%d",&a,&p);
			if (id.find(p)==id.end()) id[p]=++cnt;
			change(root[id[book[a]]],1,n,a,-1);
			change(root[id[p]],1,n,a,1);
			book[a]=p;
		}
		else
		{
			scanf("%d%d%d",&a,&b,&k);
			if (id.find(k)==id.end()) printf("0\n");	//注意特判，查询的编码可能从未出现过 
			else printf("%d\n",ask(root[id[k]],1,n,a,b));
		}
	}
	return 0;
}
```
