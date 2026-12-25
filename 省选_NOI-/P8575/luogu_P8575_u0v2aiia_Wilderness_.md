### 思路
题目给定一棵树，要求每个点 $i$ 子树内满足两种星亮度均小于 $i$ 的点 $j$ 的个数，即 $j\in son_i,\tt{Red_j\le Red_i},\tt{Blue_j\le Blue_i}$ 的 $j$ 的个数。

不难发现后两个条件形式类似于偏序形式，考虑把第一个条件转化为偏序形式。由于是一棵树，我们取 $dfs$ 序作为偏序条件，则第一个条件可以转化为 $\tt{dfs_i<dfs_j<dfs_i+size_i}$，其中 $\tt{size_i}$ 为点 $i$ 子树大小。

以 $\tt{Red_i}$、$\tt{Blue_i}$、$\tt{dfs_i}$ 分别作为三个维度进行三维偏序即可。

### Code:
这里使用树状数组套动态开点线段树解决，时间复杂度 $O(n\log^2n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
	{
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while(ch<='9'&&ch>='0')
	{
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x*f;
}
inline void write(int x)
{
    if(x>9)write(x/10);
    putchar(x%10+48);
    return;
}
const int M=400004;
struct node{int to,nxt;}edge[M];
int n,K,tot,tim,len,syh[M],hd[M],ans[M],cnt[M],rt[M];
inline void addedge(int u,int v)
{
    edge[++tot].to=v;
    edge[tot].nxt=hd[u];
    hd[u]=tot;
    return;
}
struct point
{
    int id,x,y,z,sz;
    inline bool operator==(point b){return x==b.x&&y==b.y&&z==b.z;}
    inline bool operator<(point b)
    {
        if(x^b.x)return x<b.x;
        if(y^b.y)return y<b.y;
        return z>b.z;
    }
}p[M];
struct SegmentTree
{
    struct node
    {
        int val;
        node*lson,*rson;
        node(int val=0):val(val){lson=rson=nullptr;}
    };
    node*root;
    SegmentTree(){root=nullptr;}
    inline void modify(node*&rt,int l,int r,int pos,int val)
    {
        if(!rt)rt=new node();
        if(l==r)
        {
            rt->val+=val;
            return;
        }
        int mid=l+r>>1;
        if(pos<=mid)modify(rt->lson,l,mid,pos,val);
        else modify(rt->rson,mid+1,r,pos,val);
        rt->val=(rt->lson?rt->lson->val:0)+(rt->rson?rt->rson->val:0);
        return;
    }
    inline int query(node*rt,int l,int r,int posl,int posr)
    {
        if(!rt)return 0;
        if(posl==l&&posr==r)return rt->val;
        int mid=l+r>>1;
        if(posr<=mid)return query(rt->lson,l,mid,posl,posr);
        if(posl>mid)return query(rt->rson,mid+1,r,posl,posr);
        return query(rt->lson,l,mid,posl,mid)+query(rt->rson,mid+1,r,mid+1,posr);
    }
}tr[M<<1];
inline int lowbit(int x){return x&(-x);}
inline void Modify(int x,int y,int val)
{
    for(int i=x;i<=K;i+=lowbit(i))tr[i].modify(tr[i].root,1,K,y,val);
    return;
}
inline int Query(int x,int y)
{
    int res=0;
    for(int i=x;i;i-=lowbit(i))res+=tr[i].query(tr[i].root,1,K,1,y);
    return res;
}
inline void dfs(int pos,int fa)
{
	p[pos].z=++tim,p[pos].sz=1;
	for(int i=hd[pos];i;i=edge[i].nxt)
	{
        int to=edge[i].to;
		if(to==fa)continue;
		dfs(to,pos);
		p[pos].sz+=p[to].sz;
	}
    return;
}
int main()
{
    K=n=read();
    for(int i=1;i<n;++i)
    {
        int u=read(),v=read();
        addedge(u,v);
        addedge(v,u);
    }
    for(int i=1;i<=n;++i)
    {
        p[i].id=i,p[i].x=read(),p[i].y=read();
        syh[++len]=p[i].y;
    }
    sort(syh+1,syh+len+1);
    len=unique(syh+1,syh+len+1)-syh-1;
    for(int i=1;i<=n;++i)p[i].y=lower_bound(syh+1,syh+len+1,p[i].y)-syh;
    dfs(1,0);
    sort(p+1,p+n+1);
    for(int i=1;i<=n;++i)
    {
        ans[p[i].id]+=Query(p[i].y,min(p[i].z+p[i].sz-1,n))-Query(p[i].y,p[i].z);
		Modify(p[i].y,p[i].z,1);
    }
	for(int i=1;i<=n;++i)if(ans[i])write(ans[i]),puts("");
    return 0;
}
```
