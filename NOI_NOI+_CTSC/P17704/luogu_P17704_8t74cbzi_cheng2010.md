:::error[赛时被叉的奶龙思路和赛后的奶龙补丁]

这种多串题一律考虑根号分治，可以解决 $90\%$ 的情况。

考虑长度 $> B$ 串，由于 $\sum |s_i| \le 2 \times n$，只有 $\frac{n}{B}$ 个，直接暴力判断哈希值即可。

否则串的长度很小，支持我们暴力匹配，所以将串插入线段树的对应节点上，一共只用插入 $\log n$ 个节点，所以单次插入是 $O(B \log n)$ 的。

修改和查询直接在线段树上做即可，可能要做一个垃圾回收，复杂度也是 $O(B \log n)$。

最终复杂度 $O(nB\log n+\frac{n^2}{B})$，取 $B=\sqrt{\frac{n}{\log n}}$ 即可做到 $O(n \sqrt{n \log n})$。

事实上存在更强的性质，$k$ 只有 $\sqrt n$ 种，可以做到 $O(n \sqrt n)$。更是可以直接 CDQ 做到 $O(n \log^2 n)$，但是我太区了赛时只想到上面那种。~~不过可以强制在线。~~


update：被 [hack](https://www.luogu.com.cn/ticket/QWTG880706) 了，没有关系，考虑怎么优化。

原本的线段树套 tire 太慢了，改成树状数组套 tire，节约时空复杂度。

发现 $B$ 小的时候真的太慢了，考虑将 $B$ 调得很小，取 $B=20$ 就通过了 hack，可喜可贺。


被叉了叫我一声。

:::

我生气了！为什么这个世界对分块敌意这么大。

首先，将串建立 trie 树，然后维护 $(i,dfn_i)$，每次相当于交换两个点的横坐标。

考虑**分块**，将横纵坐标按照 $B$ 分块，用一个二维树状数组维护整块信息。

整块直接查询，复杂度 $\log^2 \frac{n}{B}$。

散块直接遍历一遍，维护 $i$ 对应的 $dfn$ 和 $dfn$ 对应的 $i$ 即可。

取 $B=\sqrt n$，最后复杂度 $O(n \log^2n+n\sqrt n)$，空间复杂度线性，取下 qoj 最优解。

我不信这还能叉。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200005;
const int Z=1505;
int tr[N][26],head[N],nxt[N],tot=1;
int L[N],R[N],cur[N],stk[N],idv[N];
int a[N],where[N],bit[Z][Z];
int n,m,B,K;
inline void add(int x,int y,int v)
{
	for(int i=x;i<=K;i+=i&-i)
		for(int j=y;j<=K;j+=j&-j)
			bit[i][j]+=v;
}
inline int getsum(int x,int y)
{
	int ans=0;
	for(int i=x;i;i-=i&-i)
		for(int j=y;j;j-=j&-j)
			ans+=bit[i][j];
	return ans;
}
inline int rect(int x1,int y1,int x2,int y2)
{
	return getsum(x2,y2)-getsum(x1-1,y2)
		-getsum(x2,y1-1)+getsum(x1-1,y1-1);
}
inline int ask(int l,int r,int vl,int vr)
{
	int ans=0;
	int bl=(l-1)/B+1,br=(r-1)/B+1;
	if(bl==br)
	{
		for(int i=l;i<=r;i++)
			if(vl<=a[i]&&a[i]<=vr)ans++;
		return ans;
	}
	int ml=bl*B,mr=(br-1)*B+1;
	for(int i=l;i<=ml;i++)
		if(vl<=a[i]&&a[i]<=vr)ans++;
	for(int i=mr;i<=r;i++)
		if(vl<=a[i]&&a[i]<=vr)ans++;
	int x1=bl+1,x2=br-1;
	if(x1>x2)return ans;
	int y1=(vl-1)/B+1,y2=(vr-1)/B+1;
	int pl=ml+1,pr=mr-1;
	if(y1==y2)
	{
		for(int v=vl;v<=vr;v++)
		{
			int p=where[v];
			if(pl<=p&&p<=pr)ans++;
		}
	}
	else
	{
		for(int v=vl;v<=y1*B;v++)
		{
			int p=where[v];
			if(pl<=p&&p<=pr)ans++;
		}
		for(int v=(y2-1)*B+1;v<=vr;v++)
		{
			int p=where[v];
			if(pl<=p&&p<=pr)ans++;
		}
		if(y1+1<=y2-1)
			ans+=rect(x1,y1+1,x2,y2-1);
	}
	return ans;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		string s;
		cin>>s;
		int u=1;
		for(int j=0;j<(int)s.size();j++)
		{
			int c=s[j]-'a';
			if(!tr[u][c])tr[u][c]=++tot;
			u=tr[u][c];
		}
		nxt[i]=head[u];
		head[u]=i;
	}
	int dfn=0,top=1;
	stk[1]=1;
	while(top)
	{
		int u=stk[top];
		if(!cur[u])
		{
			L[u]=dfn+1;
			for(int i=head[u];i;i=nxt[i])
			{
				idv[i]=++dfn;
				where[dfn]=i;
			}
			cur[u]=1;
		}
		if(cur[u]<=26)
		{
			int c=cur[u]-1;
			cur[u]++;
			if(tr[u][c])stk[++top]=tr[u][c];
		}
		else
		{
			R[u]=dfn;
			top--;
		}
	}
	for(int i=1;i<=n;i++)a[i]=idv[i];
	B=max(1,(int)sqrt(n)/3);
	K=(n+B-1)/B;
	for(int i=1;i<=n;i++)
		bit[(i-1)/B+1][(a[i]-1)/B+1]++;
	for(int i=1;i<=K;i++)
	{
		int x=i+(i&-i);
		if(x<=K)
			for(int j=1;j<=K;j++)
				bit[x][j]+=bit[i][j];
	}
	for(int j=1;j<=K;j++)
	{
		int y=j+(j&-j);
		if(y<=K)
			for(int i=1;i<=K;i++)
				bit[i][y]+=bit[i][j];
	}
	while(m--)
	{
		int opt;
		cin>>opt;
		if(opt==1)
		{
			int i,j;
			cin>>i>>j;
			if(i==j)continue;
			int x=a[i],y=a[j];
			int bi=(i-1)/B+1,bj=(j-1)/B+1;
			int bx=(x-1)/B+1,by=(y-1)/B+1;
			if(bi!=bj&&bx!=by)
			{
				add(bi,bx,-1);
				add(bi,by,1);
				add(bj,by,-1);
				add(bj,bx,1);
			}
			swap(a[i],a[j]);
			where[x]=j;
			where[y]=i;
		}
		else
		{
			string q;
			int k,l,r;
			cin>>q>>k>>l>>r;
			int u=1;
			for(int i=0;i<k;i++)
			{
				u=tr[u][q[i]-'a'];
				if(!u)break;
			}
			if(!u)cout<<0<<'\n';
			else cout<<ask(l,r,L[u],R[u])<<'\n';
		}
	}
}
```
:::
