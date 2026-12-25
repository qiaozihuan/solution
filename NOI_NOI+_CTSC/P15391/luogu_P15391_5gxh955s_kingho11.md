非常好学习线段树合并的模板题。~~虽然我订这题之前不会线段树合并~~

考虑将每一个集合都分别看作线段树，那么合并操作就是线段树合并的过程了。

注意要使用动态开点线段树，那么我们下面来说说线段树维护什么信息。

对于以 $x$ 为根的线段树中的某一个节点，维护的区间是 $l,r$，我们需要维护三个值 $val1,val2,ans$，分别是以下的意思（$S_x$ 就是题目中的集合 $x$）

$val1$：维护 $\max_{i \in S_x 且 i \in [l,r] } A_i$。
$val2$：维护 $\max_{i \notin S_x 且 i \in [l,r] } B_i$。
$ans$：表示 $[l,r]$ 在 $S_x$ 集合下，这一区间的答案。

然后说说 ```push_up```。

显然 $val1_{fa}=\max(val1_{ls},val1_{rs})$
对于不存在的节点，他的 $val2$ 就是这一段对应区间的 $B$ 的最小值，可以用st表实现，具体实现看代码。
对于有的节点 $val2_{fa}=\max(val2_{ls},val2_{rs})$
那么 $ans$ 如何维护也就可以推出来了，如下：
$ans=\max(ans_{ls},ans_{rs},val1_{ls}+val2_{rs})$，第三项是因为答案要求选择的两个下标要满足 $i<j$，故只能是左儿子的 $val1$ 加上右儿子的 $val2$。

当然这题还有一些细节，比如要用并查集维护 $S$ 合并的状态和用st表处理不存在节点的 $B$ 的最小值等等，这些细节可以看我的代码，我把它贴在下面了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+5;
int st[N][25],tot,fa[N],logg[N];
struct seg{
	int ls,rs,l,r,val1,val2,ans;
}tr[N*20];
int cid,n,typ,a[N],b[N],rt[N];
int query(int l,int r)
{
	int len=r-l+1;
	int lg=logg[len];
	return max(st[l][lg],st[r-(1<<lg)+1][lg]);
}
void push_up(int id)
{
	if(tr[id].l==tr[id].r) return ;
	int ls=tr[id].ls,rs=tr[id].rs;
	tr[id].val1=max(tr[ls].val1,tr[rs].val1);
	int mid=tr[id].l+tr[id].r>>1;
	tr[id].val2=max((ls?tr[ls].val2:query(tr[id].l,mid)),(rs?tr[rs].val2:query(mid+1,tr[id].r)));
	tr[id].ans=max(tr[ls].ans,max(tr[rs].ans,(ls?(tr[ls].val1+(rs?tr[rs].val2:query(mid+1,tr[id].r))):0)));
}
void build(int &id,int l,int r,int pos)
{
	if(!id) id=++tot;
	tr[id].l=l,tr[id].r=r,tr[id].val1=-1;
	if(l==r)
	{
		tr[id].val1=a[l];
		tr[id].val2=-1e18; 
		return ;
	}
	int mid=l+r>>1;
	if(pos<=mid) build(tr[id].ls,l,mid,pos);
	else build(tr[id].rs,mid+1,r,pos);
	push_up(id);
}
int merge(int id,int id2)//线段树合并的时候返回合并后节点的编号 
{
	if(!id || !id2) return id+id2;
	tr[id].ls=merge(tr[id].ls,tr[id2].ls);
	tr[id].rs=merge(tr[id].rs,tr[id2].rs);
	push_up(id);
	return id;
}
int find(int x)
{
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
void init_lg()
{
	logg[0]=-1;
	logg[1]=0;
	for(int i=2;i<=n;i++) logg[i]=logg[i>>1]+1;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0); 
	freopen("sosomst.in","r",stdin);
	freopen("sosomst.out","w",stdout);
	cin>>cid>>n>>typ;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=1;i<=n;i++) st[i][0]=b[i],fa[i]=i;
	init_lg();
	for(int i=1;(1<<i)<=n;i++)
	{
		for(int j=1;j+(1<<i)-1<=n;j++) st[j][i]=max(st[j][i-1],st[j+(1<<(i-1))][i-1]);
	}
	for(int i=1;i<=n;i++) build(rt[i],1,n,i);
	int lans=0;
	for(int i=1;i<=n-1;i++)
	{
		int x,y;
		cin>>x>>y;
		x^=(lans*typ),y^=(lans*typ);
		int xx=find(x),yy=find(y);
		fa[yy]=xx;
		rt[xx]=merge(rt[xx],rt[yy]);
		lans=tr[rt[xx]].ans;
		cout<<lans<<"\n";
	}
}
```
