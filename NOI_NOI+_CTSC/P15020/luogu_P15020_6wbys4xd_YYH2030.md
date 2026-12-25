水题。
-
容易发现题目中的区域指的就是子树。

假设当前子树已经交换完了，考虑 $x$ 是否是中位数。

设 $si_x$ 为子树大小，$cnt0_x$ 为子树中满足权值 $\le x$ 的点的个数，$cnt1_x$ 为子树中满足权值 $\ge x$ 的点的个数。

那么 $x$ 为中位数要满足一下条件：

$$
\begin{cases}
cnt0_x>\lfloor si_x\rfloor\\
cnt1_x\ge \lceil si_x\rceil
\end{cases}
$$

这两个东西显然是单调的，所以答案一定是一个区间，考虑二分。

先是如何维护 $cnt0/1$，主席树或者 dsu 都可以。

现在就是考虑如何 check 了，假设整棵树一共有 $cnt_x$ 个权值小于等于 $x$ 的。

那么对于第一个，假设现在 check 的是 $mid$ 那么要满足的条件为 $cnt0_{mid}+\min{k,cnt_x-cnt0_{mid}}\ge \lfloor si_x\rfloor$。

也就是最多换进来 $\min{k,cnt_x-cnt0_{mid}}$ 个小于等于 $mid$ 的值，看是否能够满足要求。

第二个同理。

最后输出时，看一下原树中是否存在一个权值为它所询问的权值，有的话就输出算出来的，没有就输出 0。

复杂度 $\mathcal{O}(n\log^2 n)$。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define endl '\n'
namespace yyh{
	struct zxs{
		int cnt;
		struct node{
			int ls,rs,sum;
		}tree[3300005];
		int New(int x){
			cnt++;
			tree[cnt]=tree[x];
			return cnt;
		}
		int modify(int k,int l,int r,int x){
			k=New(k);
			tree[k].sum++;
			if(l==r)return k;
			int mid=(l+r)>>1;
			if(x<=mid)tree[k].ls=modify(tree[k].ls,l,mid,x);
			else tree[k].rs=modify(tree[k].rs,mid+1,r,x);
			tree[k].sum=tree[tree[k].ls].sum+tree[tree[k].rs].sum;
			return k;
		}
		int query(int x,int y,int l,int r,int ql,int qr){
			if(ql<=l&&r<=qr)return tree[y].sum-tree[x].sum;
			int mid=(l+r)>>1;
			int s=0;
			if(ql<=mid)s+=query(tree[x].ls,tree[y].ls,l,mid,ql,qr);
			if(qr>mid)s+=query(tree[x].rs,tree[y].rs,mid+1,r,ql,qr);
			return s;
		}
	}s;
	int rt[100005];
	int n,k,sub;
	int a[100005],b[100005],len;
	vector<int>g[100005];
	bool v[100005];
	int h,dfn[100005],en[100005],rk[100005];
	void dfs(int x){
		v[x]=1;
		dfn[x]=++h;
		rk[h]=x;
		for(int j:g[x]){
			if(v[j])continue;
			dfs(j);
		}
		en[x]=h;
	}
	int ans[100005],cnt[100005];
	void get(int x){
		v[x]=1;
		int l=1,r=len,ans1=0;
		int lr=rt[dfn[x]-1],rr=rt[en[x]];
		int si=en[x]-dfn[x]+1;
		while(l<=r){
			int mid=(l+r)>>1;
			int si2=si/2;
			if(cnt[mid]<=si2){
				l=mid+1;
				continue;
			}
			int t=s.query(lr,rr,1,len,1,mid);
			if(t+min(k,cnt[mid]-t)>si2)ans1=mid,r=mid-1;
			else l=mid+1;
		}
		l=1,r=len;
		int ans2=0;
		while(l<=r){
			int mid=(l+r)>>1;
			int si2=(si-1)/2+1;
			if(n-cnt[mid-1]<si2){
				r=mid-1;
				continue;
			}
			int t=s.query(lr,rr,1,len,mid,len);
			if(t+min(k,n-cnt[mid-1]-t)>=si2)ans2=mid,l=mid+1;
			else r=mid-1;
		}
		if(ans1<=ans2){
			ans[ans1]++;
			ans[ans2+1]--;
		}
		for(int j:g[x]){
			if(v[j])continue;
			get(j);
		}
	}
	signed main(){
		cin>>n>>k>>sub;
		for(int i=1;i<=n;i++)cin>>a[i],b[i]=a[i];
		sort(b+1,b+n+1);
		len=unique(b+1,b+n+1)-b-1;
		for(int i=1;i<=n;i++){
			a[i]=lower_bound(b+1,b+len+1,a[i])-b;
			cnt[a[i]]++;
		}
		for(int i=1;i<=len;i++)cnt[i]+=cnt[i-1];
		for(int i=1;i<n;i++){
			int x,y;
			cin>>x>>y;
			g[x].push_back(y);
			g[y].push_back(x);
		}
		dfs(1);
		rt[0]=0;
		for(int i=1;i<=n;i++)
			rt[i]=s.modify(rt[i-1],1,len,a[rk[i]]);
		memset(v,0,sizeof(v));
		get(1);
		for(int i=1;i<=len;i++)ans[i]+=ans[i-1];
		int q;
		cin>>q;
		for(int i=1;i<=q;i++){
			int x;
			cin>>x;
			int p=lower_bound(b+1,b+len+1,x)-b;
			if(b[p]!=x){
				cout<<0<<' ';
				continue;
			}
			cout<<ans[p]<<' ';
		}
		cout<<endl;
		return 0;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	yyh::main();
	cerr<<"Time: "<<(double)clock()<<"ms";
	return 0;
}
```

:::
