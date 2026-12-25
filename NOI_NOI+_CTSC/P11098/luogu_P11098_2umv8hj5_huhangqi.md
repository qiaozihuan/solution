感觉并不是很难想的不用虚树解法。

考虑每一次修改操作，都必定导致移动到的叶子节点左移。

之前的道路不变，只有在修改点变化，那么修改点就是新的叶子和上一个叶子的最近公共祖先。

于是对于两个叶子，我们可以直接利用 st 表查询到他们的最近公共祖先深度。

但是我们要求的不是两个叶子，而是两个树上的点。不过我们可以发现，每个点的子树叶子必定是一个连续区间。由于祖先的性质，显然两个区间只可能包含或者相离，所以我们只需要得到每个点的子树叶子范围即可。

假设我们已经得到范围，则相离时任意取一个叶子答案就是这两个叶子的最近公共祖先，否则包含时取出深度更小的。

考虑如何求出子树叶子范围，之前说过每次操作都会让叶子左移，所以叶子范围取决于这个点在哪一段区间内可以遍历到。

如果要影响这个点能不能到达，需要这个修改深度比这个点小。所以考虑按照深度扫描线，每次查询时，通过前面移动的数量查询到开始时间，移动数量继续增加时这个点就不会被遍历到了。

这样得到区间之后，就可以得到具体答案的深度了。

至于最后的答案，我们已经知道了这个答案在哪一次的序列中被遍历，那么就可以再进行一个二维数点，得到具体坐标。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[500005],q,st[500005][20],id[500005];
pair<int,int> ans[500005];
int query(int l,int r){
	int k=__lg(r-l+1);
	return min(st[l][k],st[r-(1<<k)+1][k]);
}
struct P{
	int x,y,id,l,r;
}b[1000005];
bool cmp(int x,int y){
	return a[x]<a[y];
}
bool cmp1(P a,P b){
	return a.x<b.x;
}
bool cmp2(P a,P b){
	return a.id<b.id;
}
struct BT{
	int c[500005];
	void init(){
		memset(c,0,sizeof(c));
	}
	void add(int x,int y){
		for(int i=x;i<=n;i+=(i&-i))c[i]+=y;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=(i&-i))res+=c[i];
		return res;
	}
	int kth(int k){
		if(!k)return 0;
		int x=0;
		for(int i=20;i>=0;i--)if(x+(1<<i)<=n&&k>c[x+(1<<i)])x+=1<<i,k-=c[x];
		return x+1;
	}
}bit;
struct Q{
	int d,id;
};
vector<Q> ve[500005];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i],id[i]=i;
	for(int i=n;i>=1;i--)st[i-1][0]=a[n-i+1]-1;
	sort(id+1,id+n+1,cmp);
	for(int j=1;j<20;j++)for(int i=0;i+(1<<j)-1<n;i++)st[i][j]=min(st[i][j-1],st[i+(1<<j-1)][j-1]);
	cin>>q;
	for(int i=1;i<=q;i++)cin>>b[i].x>>b[i].y>>b[i+q].x>>b[i+q].y,b[i].id=b[i+q].id=i;
	sort(b+1,b+2*q+1,cmp1);
	int w=1;
	while(w<=2*q&&b[w].x==0)b[w].l=0,b[w].r=n,w++;
	for(int i=1;i<=n;i++){
		bit.add(id[i],1);
		while(w<=2*q&&b[w].x==i){
			b[w].r=n-bit.kth(b[w].x-b[w].y);
			if(b[w].x-b[w].y==i)b[w].l=0;
			else b[w].l=n-bit.kth(b[w].x-b[w].y+1)+1;
			w++;
		}
	}
	sort(b+1,b+2*q+1,cmp2);
	for(int i=1;i<=2*q;i+=2){
		if(b[i].l==b[i+1].l&&b[i].r==b[i+1].r)ans[i+1>>1]=min(make_pair(b[i].x,b[i].y),make_pair(b[i+1].x,b[i+1].y));
		else if(b[i].l<=b[i+1].l&&b[i].r>=b[i+1].r)ans[i+1>>1]={b[i].x,b[i].y};
		else if(b[i+1].l<=b[i].l&&b[i+1].r>=b[i].r)ans[i+1>>1]={b[i+1].x,b[i+1].y};
		else ve[b[i].l].push_back({query(min(b[i].l,b[i+1].l),max(b[i].l,b[i+1].l)-1),i+1>>1});
	}
	bit.init();
	for(Q t:ve[n])ans[t.id]={t.d,t.d};
	for(int i=1;i<=n;i++){
		bit.add(a[i],1);
		for(Q t:ve[n-i])ans[t.id]={t.d,t.d-bit.query(t.d)};
	}
	for(int i=1;i<=q;i++)cout<<ans[i].first<<' '<<ans[i].second<<'\n';
	return 0;
}

```
