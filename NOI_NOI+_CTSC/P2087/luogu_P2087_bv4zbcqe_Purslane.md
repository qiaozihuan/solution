# Solution

典中典。

首先，我们需要有一种快速判断一个集合是否被覆盖过的方法。我们发现，虽然一共有 $2^n$ 种可能的集合，但实际上在整个过程中可能出现的集合只有 $O(n+q)$ 种。因此，我们可以用经典的随机数异或来描述一个集合（这样做把 $O(n+q)$ 种集合映射到 $2^{63}$ 个整数上，发生冲突的概率比较小，可以忽略不计。）下文定义权值为这个集合异或的哈希值。

但是怎样能快速确定一个集合是否被第二种操作覆盖过呢？~~你用树套树维护这个区间里面所有节点的权值好像也不是不可以，但我懒得试。~~ 我们发现，如果一个位置躺在原地不改变，那么我们并没有必要去管这个集合是否被覆盖过，因为在里面所有数都移到另一个位置或者加入一些数又删掉之前，我们都不会遇到与之相同的集合。但是根据上述的可能再次遇到他的情形，分析知道我们只需要关心修改时原位置的权值和将要修改到的位置的权值即可。因此可以做到 $O(n \log n)$。


代码：

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,m,q,id[MAXN],pos[MAXN],tot[MAXN],cnt[MAXN];
map<int,int> mp;
namespace DS {
	int flg[MAXN<<2],sum[MAXN<<2];
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)
	void push_down(int k,int l,int r) {
		if(flg[k]) {
			flg[lson]=flg[rson]=1;
			sum[lson]=sum[rson]=0;
			flg[k]=0;
		}
		return ;
	}
	void update(int k,int l,int r,int pos,int v) {
		if(l==r) return sum[k]=v,void();
		push_down(k,l,r);
		if(pos<=mid) update(lson,l,mid,pos,v);
		else update(rson,mid+1,r,pos,v);
		return sum[k]=sum[lson]+sum[rson],void();	
	}
	int query(int k,int l,int r,int x,int y) {
		if(x<=l&&r<=y) return sum[k];
		push_down(k,l,r);
		if(y<=mid) return query(lson,l,mid,x,y);
		if(x>mid) return query(rson,mid+1,r,x,y);
		return query(lson,l,mid,x,y)+query(rson,mid+1,r,x,y);	
	}
	void modify(int k,int l,int r,int x,int y) {
		if(x<=l&&r<=y) return flg[k]=1,sum[k]=0,void();
		push_down(k,l,r);
		if(x<=mid) modify(lson,l,mid,x,y);
		if(y>mid) modify(rson,mid+1,r,x,y);
		sum[k]=sum[lson]+sum[rson];
		return ;	
	}
}using namespace DS;
mt19937 myrand(20071226);
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q; ffor(i,1,n) id[i]=myrand()*1ll*myrand(),pos[i]=1,tot[1]^=id[i],cnt[1]++;
	update(1,1,m,1,n);
	//考察对于 mp 的更改 我们把一个人扔走的时候再去看这个人当前的组合是否被标记过了
	mp[0]=1;
	ffor(i,1,q) {
		char ch; int x,y;
		cin>>ch>>x>>y;
		if(ch=='C') {
			if(query(1,1,m,pos[x],pos[x])==0) mp[tot[pos[x]]]=1;
			if(query(1,1,m,y,y)==0) mp[tot[y]]=1;
			tot[pos[x]]^=id[x],tot[y]^=id[x];
			cnt[pos[x]]--,cnt[y]++;
			if(mp[tot[pos[x]]]==0) update(1,1,m,pos[x],cnt[pos[x]]);
			else update(1,1,m,pos[x],0);
			if(mp[tot[y]]==0) update(1,1,m,y,cnt[y]);
			else update(1,1,m,y,0);
			pos[x]=y;
		}
		else {
			cout<<query(1,1,m,x,y)<<'\n';
			modify(1,1,m,x,y);	
		}
	}
	return 0;
}
```
