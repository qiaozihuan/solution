对于扫描线的问题我喜欢画出二维图来。

![sample](https://cdn.luogu.com.cn/upload/image_hosting/xlax6hvv.png)

这是样例画出来的图，因为是扫描线，我们可以把这些操作的编号看成时间点，对应这张图的 `x` 轴就是时间轴了。 `y` 轴代表 $c_i$ 的 $i$。我们把样例给的线段放上去。

然后也能发现，每次询问的从操作 $x$ 到操作 $y$，其实也就是把图中 `x` 轴 $op_j \in [x,y]$ 的线段“并”起来，考虑带权的话准确来说是后面的覆盖掉前面的。

有了这个思想基础再去想，就能发现头疼的问题：处理不好重叠部分。

我们再随便画一个图来思考。

![a](https://cdn.luogu.com.cn/upload/image_hosting/t9rus7br.png)

我们可以用以下形式表示出现在我们从 1 到 2 执行这 2 个操作的结果：

$$3\times 4 - 3\times 1+1\times 2$$

即现去掉重叠部分的值再覆盖上新的值。

我们是怎么考虑扫描线的呢？

把扫描线 $x=i$ 从 1 扫到 $n$，处理出询问右端点为 $i$ 的所有答案，这个答案的组成部分就是，操作编号大于等于询问左端点的所有操作，用如上形式“并”起来，的结果。

那么其实我们只要在扫描线扫到 $i$ 的时候，去修改之前的所有与操作 $i$ 有重叠部分的操作的贡献即可。

把 $\ge$ 询问左端点每个操作的贡献加起来就是我们要的答案了。

比如上图，我们在查询 1 到 2 的结果时，第一个操作的贡献为 9，第二个操作的贡献为 2，加起来即可。

这里我们维护的就是操作编号（或者说时间轴）上的每个操作的贡献，要支持区间查询，单点修改。树状数组简单维护即可。

忘了说，快速做区间推平操作要用珂朵莉树。

时间复杂度 $O(n \log n)$。

```
#include<bits/stdc++.h>
#define reg register
#define int long long
#define rint reg int
#define rep(i,a,b) for(reg int i=a;i<=b;++i)
#define drep(i,a,b) for(reg int i=a;i>=b;--i)
#define pb push_back
#define ins insert
#define ls p<<1
#define rs p<<1|1
using namespace std;
const int N=5e5+10,mod=998244353;
int n,m,q,ans[N];
struct OP{
	int l,r,v;
}r[N];
struct BIT{
	int c[N];
	void add(int x,int y){for(;x<=n;x+=(x&(-x)))c[x]+=y;}
	int qry(int x,int res=0){for(;x;x-=(x&(-x)))res+=c[x];return res;}
}b;
map<int,pair<int,int>>t;
auto split(rint x){
	reg auto it=prev(t.upper_bound(x));
	t[x]=(*it).second;
	return it;
}
void assign(rint l,rint r,rint v,rint T) {
	split(l);split(r+1);
	reg auto it=t.find(l);
	while((*it).first!=r+1){
		if((*it).second.second!=0)
			b.add((*it).second.second,-((*next(it)).first-(*it).first)*(*it).second.first);
		it=t.erase(it);
	}
	t[l]={v,T};
	b.add(T,(r-l+1)*v);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	vector<vector<pair<int,int>>>Q(n+1);
	t[1]={0,0};
	rep(i,1,n)cin>>r[i].l>>r[i].r>>r[i].v;
	rep(i,1,q){
		int l,r;cin>>l>>r;
		Q[r].pb({l,i});
	}
	rep(i,1,n){
		assign(r[i].l,r[i].r,r[i].v,i);
		for(auto o:Q[i])ans[o.second]=b.qry(i)-b.qry(o.first-1);
	}
	rep(i,1,q)cout<<ans[i]<<'\n';
	return 0;
}
```
