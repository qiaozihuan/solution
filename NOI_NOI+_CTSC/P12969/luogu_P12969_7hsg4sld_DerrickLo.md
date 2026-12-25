以下认为数组从 $1$ 开始。首先显然需要满足 $\sum b_i=n-1$，考虑每次餐厅集合中必须有 $>0$ 个数，也就是说先将 $a_i-1$，然后对 $a_i$ 求前缀和后所有除了最后一项均 $\ge 0$。那么考虑将 $b$ 复制一份，并记前缀和为 $s_i$，那么满足条件 $i$ 即满足 $\forall i\le j<i+n$，都有 $s_j\ge s_{i-1}$。注意到 $s_{n+i}=s_i-1$，那么我们取消拼接的过程，先特判掉 $i=1$ 的情况，其他情况就是对于 $\forall j<i-1$，有 $s_{i-1}<s_j$，对于 $\forall j\ge i$，有 $s_{i-1}\le s_j$，显然有 $s_{i-1}$ 为 $[1,n)$ 的最左边的最小值，直接使用线段树维护 $s_i$ 即可，时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q,a[500005],x,y,sum,s[500005];
class Segment_Tree{public:
	struct tree{
		int l,r,mn,pos,flag;
		friend tree operator+(const tree&a,const tree&b){
			if(a.l==-1)return b;
			tree c;c.l=a.l,c.r=b.r,c.mn=min(a.mn,b.mn),c.flag=0;
			if(c.mn==a.mn)c.pos=a.pos;else c.pos=b.pos;return c;
		}
	}tr[2000005];
	void pushtag(int u,int k){tr[u].mn+=k,tr[u].flag+=k;}
	void pushdown(int u){
		if(!tr[u].flag)return;
		pushtag(u<<1,tr[u].flag),pushtag(u<<1|1,tr[u].flag);
		tr[u].flag=0;
	}
	void build(int u,int l,int r){
		if(l==r){tr[u]={l,r,s[l],l,0};return;}
		int mid=l+r>>1;
		build(u<<1,l,mid),build(u<<1|1,mid+1,r);
		tr[u]=tr[u<<1]+tr[u<<1|1];
	}
	void change(int u,int l,int r,int k){
		if(l>r)return;
		if(tr[u].l>=l&&tr[u].r<=r){pushtag(u,k);return;}
		pushdown(u);int mid=tr[u].l+tr[u].r>>1;
		if(l<=mid)change(u<<1,l,r,k);
		if(r>mid)change(u<<1|1,l,r,k);tr[u]=tr[u<<1]+tr[u<<1|1];
	}
}sgt; 
void calc(){
	if(sum!=-1){cout<<0<<" "<<0<<"\n";return;}
	int ans1=0,ans2=0;auto o=sgt.tr[1];
	if(o.mn<=-1)ans1++,ans2+=o.pos;
	else ans1++;
	cout<<ans1<<" "<<ans2<<"\n";
}
void update(int x,int k){sgt.change(1,x,n-1,k);}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i],a[i]--,sum+=a[i],s[i]=s[i-1]+a[i]; 
	if(n==1){for(int i=1;i<=q+1;i++)cout<<"1 0\n";return 0;}
	sgt.build(1,1,n-1),calc();
	while(q--)cin>>x>>y,x++,y++,update(x,a[y]-a[x]),update(y,a[x]-a[y]),swap(a[x],a[y]),calc();
}
```
