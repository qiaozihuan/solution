牛逼，前缀和能写挂，$q$ 写成 $n$ 了。

这个交换一看很困难，我们先不分析它的性质。考虑一下询问啥。我们发现，每个查询遍历子树，这个子树是很复杂的，所以说枚举查询很难。

既然不能预处理子树，我们可以试试预处理查询。具体地，我们考虑给查询排序，判断掉一些没出现过这样的边界。

那么考虑一个子树，怎么构成答案。我们先分析 $k=n$ 怎么做，此时我们可以任取一个子集作为我们的子树。我们发现，中位数最小值就是最小的一堆数组成的中位数，中位数最大值同理。如此，我们发现答案在一个区间里。

那么剩余的数字一定可以构造出来，我们可以考虑求出最少的交换次数。

具体地有两种情况，一个是中位数太小了，一个是太大了。我们先考虑中位数小了的情况。

中位数小了，我们可以维护 $>x$ 的数字的数量。那么答案就是 $>x$ 的数字的数量和标准的差值。有问题啊！发现这样需要分类讨论 $x$ 在不在。这里有个很好的做法，把 $>x$ 这一条件改为 $\ge x$ 是对的。

那么中位数大了是同理的。配合上双指针，时间复杂度 $\mathcal O(nq)$。过不了啊！

发现一个性质，就是我们两个条件分别可以删除一个前缀个一个后缀。那么满足的仍然是一个区间。两个性质求交，还是区间！因此贡献是一个区间的形式。

于是做完了，两个条件二分边界即可。时间复杂度 $O(n\log n\log q)$。我们只需要维护子树二分信息，启发式合并加树状数组就可以了。

这里边界处理写得很难看，主要看 sol 函数即可。

```c++
#include<bits/stdc++.h>
#define int long long
#define lowbit(x) (x&-x)
using namespace std;

namespace Firefly{

	int n,k,subtask;
	const int N=1e5+10;
	int a[N];
	int sum[N];
	vector<int>g[N];
	struct node{
		int x,id,flag;
	}e[N];
	int ans[N];
	int q;
	int d[N],len;
	
	namespace BIT{
		int c[N];
		void change(int pos,int v){
			while(pos<=n)c[pos]+=v,pos+=lowbit(pos);
		}
		int getsum(int pos){
			int ret=0;
			while(pos)ret+=c[pos],pos-=lowbit(pos);
			return ret;
		}
		int query(int l,int r){
			return getsum(r)-getsum(l-1);
		}
	}using namespace BIT;
	
	int siz[N],son[N],dfn[N],idfn[N],dfc,output[N];
	
	void prepdfs(int u,int from){
		dfn[u]=++dfc;
		idfn[dfc]=u;
		siz[u]=1;
		for(int v:g[u]){
			if(v==from)continue;
			prepdfs(v,u);
			siz[u]+=siz[v];
			if(siz[v]>=siz[son[u]])son[u]=v;
		}
	}
	
	int A[N];
	bool ok[N];
	
	int allsmall(int x){
		return upper_bound(A+1,A+n+1,x)-A-1;
	}
	int allbig(int x){
		return n-(lower_bound(A+1,A+n+1,x)-A)+1;
	}
	
	void dfs(int u,int from){
		for(int v:g[u]){
			if(v==from||v==son[u])continue;
			dfs(v,u);
			for(int i=dfn[v];i<=dfn[v]+siz[v]-1;i++){
				int x=idfn[i];
				change(a[x],-1);
			}
		}
		if(son[u]){
			dfs(son[u],u);
		}
		for(int v:g[u]){
			if(v==from||v==son[u])continue;
			for(int i=dfn[v];i<=dfn[v]+siz[v]-1;i++){
				int x=idfn[i];
				change(a[x],1);
			}
		}
		change(a[u],1);
		int small=siz[u]/2+1;
		int big=(siz[u]+1)/2;
		int Lpoint,Rpoint;
		int L=1,R=q+1;
		while(L<R){
			int mid=(L+R)>>1;
			if(small-query(1,e[mid].x)<=k&&allsmall(e[mid].x)>=small)R=mid;
			else L=mid+1;
		}
		if(L==q+1)return;
		Lpoint=L;
		L=0,R=q;
		while(L<R){
			int mid=(L+R+1)>>1;
			if(big-query(e[mid].x,n)<=k&&allbig(e[mid].x)>=big)L=mid;
			else R=mid-1;
		}
		if(L==0)return;
		Rpoint=L;
		if(Lpoint>Rpoint)return;
		ans[Lpoint]++;
		ans[Rpoint+1]--;
	}
	
	void sol(){
		prepdfs(1,0);
		dfs(1,0);
		for(int i=1;i<=q;i++)ans[i]+=ans[i-1];
	}
	
	void main(){
		cin>>n>>k>>subtask;
		map<int,bool>flag;
		for(int i=1;i<=n;i++)cin>>a[i],flag[a[i]]=1,d[++len]=a[i];
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		sort(d+1,d+len+1);len=unique(d+1,d+len+1)-d-1;
		for(int i=1;i<=n;i++)a[i]=lower_bound(d+1,d+len+1,a[i])-d,A[i]=a[i];
		sort(A+1,A+n+1);
		cin>>q;
		for(int i=1;i<=q;i++){
			cin>>e[i].x;
			e[i].id=i; 
			e[i].flag=flag.count(e[i].x);
			e[i].x=lower_bound(d+1,d+len+1,e[i].x)-d;
		} 
		sort(e+1,e+q+1,[](node x,node y){return x.x<y.x;});
		sol();
		for(int i=1;i<=q;i++)output[e[i].id]=(e[i].flag?ans[i]:0);
		for(int i=1;i<=q;i++){
			cout<<output[i];
			cout<<' '; 
		} 
		
	}
}

signed main(){
	freopen("country.in","r",stdin);
	freopen("country.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}


```
