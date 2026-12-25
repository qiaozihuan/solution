# Solution

由于多边形之间没有相交关系，因此只要多边形 $P$ 的一个点在 $Q$ 的内部，则 $P$ 就被 $Q$ 包含。

考虑直接包含关系只有 $O(n)$ 对，我们把他们全找出来即可。

具体的，按照竖直边进行扫描线，如图

![](https://s21.ax1x.com/2024/11/08/pAyjXCV.md.png)

每条边有加入和删除两种情况。但是我们并不能直接得出。

考虑用线段树维护纵轴上的颜色连续段。加入一条线段时，我们先计算其覆盖的颜色：如果和当前矩形相同，那么这条线段是删，加上这个矩形外部紧包含矩形的颜色；如果不相同，可以计算出紧包含矩形的颜色，这条线段是加。这个线段树只需要实现区间赋值单点查询即可，相当简单。

复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=400000+10;
struct SEG {int d,u,id;};
int n,lst[MAXN],dp[MAXN],x[MAXN],tot,lsh[MAXN];
map<int,vector<SEG>> mp;
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
int col[MAXN<<2],tag[MAXN<<2];
void push_down(int k,int l,int r) {
	if(tag[k]!=-1) return tag[lson]=tag[rson]=col[lson]=col[rson]=tag[k],tag[k]=-1,void();	
}
void update(int k,int l,int r,int x,int y,int c) {
	if(x<=l&&r<=y) return col[k]=tag[k]=c,void();
	push_down(k,l,r);
	if(x<=mid) update(lson,l,mid,x,y,c);
	if(y>mid) update(rson,mid+1,r,x,y,c);
	return ;	
}
int query(int k,int l,int r,int pos) {
	if(l==r) return col[k];
	push_down(k,l,r);
	if(pos<=mid) return query(lson,l,mid,pos);
	return query(rson,mid+1,r,pos);	
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) {
		int c;
		cin>>c;
		ffor(j,1,c) cin>>x[j];
		ffor(j,1,c) if(j%2==1) {
			int l=j-1,r=j+1;
			if(!l) l=c;
			int u=x[l],d=x[r];
			if(u<d) swap(u,d);
			mp[x[j]].push_back({d,u-1,i}),lsh[++tot]=d,lsh[++tot]=u-1;	
		}
	}
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	for(auto ps:mp) {
		auto vc=ps.second;
		for(auto pr:vc) {
			int u=pr.u,d=pr.d,id=pr.id;
			u=lower_bound(lsh+1,lsh+tot+1,u)-lsh,d=lower_bound(lsh+1,lsh+tot+1,d)-lsh;
			int c=query(1,1,tot,u);
			if(c!=id) lst[id]=c,dp[id]=dp[c]+1,update(1,1,tot,d,u,id);
			else update(1,1,tot,d,u,lst[id]);
		}
	}
	cout<<*max_element(dp+1,dp+n+1);
	return 0;
}
```
