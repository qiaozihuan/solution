由于是求重儿子，很容易让人想到每次大小变为一半，那么单次操作的时间复杂度就变为 $\log n$ 级别的这一性质。

暴力做法是在整个链上跳，那么考虑优化这一做法。

我们在删除一个点以后，这个点上的链大小必定减少，那么我们就可以通过倍增找到第一个可能变化的点，这个点需要满足 $\frac {siz_{rt}} 2\ge siz_p$ 时 $p$ 有可能从重儿子变为轻儿子，并且这样做也可以保证修改次数稳定在 $\log n$ 级别，然后再以 $p$ 为新的根继续直到下面没有修改点为止。这个倍增可以让我们下一个位置明显不会变时找到可能变的位置，跳过重儿子过大导致不变的情况，从而保证了正确性和时间复杂度，非常巧妙。

但是总修改次数已经是 $\log n$ 级别，加上倍增就是 $\log^2 n$ 的了，但是我们还没有解决查询子树大小的问题。

很明显不能暴力修改，但是如果用树状数组或者线段树等数据结构维护，虽然能过但是时间复杂度较大，并不推荐。

由于修改次数最多只有 $n$ 次左右，而查询次数却达到了 $n\log^2 n$，因此考虑修改时间复杂度较高但是可以 $O(1)$ 查询的数据结构。

明显可以分块，我们通过维护前缀和来让查询变成单点查询，修改则进行区间修改，即可在合适的时间复杂度内得到答案。

最终时间复杂度为 $O(n\sqrt n +n\log^2 n)$。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,L[505],R[505],id[200005],add[505],c[200005],ls[200005],rs[200005],siz[200005],dfnl[200005],dfnr[200005],cnt,son[200005],st[200005][20],dep[200005],fa[200005],ans;
void init(){
	int B=sqrt(n)+1;
	for(int i=1;i<=n;i++){
		id[i]=(i-1)/B+1;
		if(!L[id[i]])L[id[i]]=i;
		R[id[i]]=i;
		c[i]=i;
	}
}
void change(int x,int y){
	for(int i=x;i<=R[id[x]];i++)c[i]+=y;
	for(int i=id[x]+1;i<=id[n];i++)add[i]+=y;
}
int query(int x){
	return c[x]+add[id[x]];
}
void dfs(int p,int f){
	fa[p]=f;
	dep[p]=dep[f]+1;
	st[p][0]=f;
	for(int i=1;i<20;i++)st[p][i]=st[st[p][i-1]][i-1];
	dfnl[p]=++cnt;
	siz[p]=1;
	if(ls[p])dfs(ls[p],p),siz[p]+=siz[ls[p]],son[p]=ls[p];
	if(rs[p])dfs(rs[p],p),siz[p]+=siz[rs[p]],son[p]=rs[p];
	if(ls[p]&&rs[p])son[p]=siz[ls[p]]>=siz[rs[p]]?ls[p]:rs[p];
	ans+=son[p];
	dfnr[p]=cnt;
}
int get_size(int p){
	return query(dfnr[p])-query(dfnl[p]-1);
}
int bro(int p){
	if(p==ls[fa[p]])return rs[fa[p]];
	return ls[fa[p]]; 
} 
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>ls[i]>>rs[i];
	init();
	dfs(1,0);
	cin>>m;
	cout<<ans<<endl;
	for(int i=1,x;i<=m;i++){
		cin>>x;
		change(dfnl[x],-1);
		int rt=1;
		while(rt!=x){
			int p=x;
			for(int i=19;i>=0;i--){
				if(dep[st[p][i]]>dep[rt]&&get_size(st[p][i])<=get_size(rt)/2)p=st[p][i];
			}
			int q=bro(p);
			if(son[fa[p]]==p){
				if(get_size(p)+1==get_size(q))ans-=p-q,son[fa[p]]=q;
				else if(!get_size(p)&&!get_size(q))ans-=p,son[fa[p]]=0;
			}
			rt=p;
		}
		cout<<ans<<endl;
	}
	return 0;
}
``````
