考虑线段树合并。令 $a_i\leftarrow\frac{a_i}2$，最后再将答案 $\times 4$，对于每个正方形用动态开点线段树维护一个序列，第 $i$ 个值为 $0/1$ 表示颜色为白/黑。

对于线段树上的每个节点记录区间异或和以及 $0/1$ 的面积。

合并时对两棵线段树记录当前区间右边所有值的异或和，直接合并即可。

时间复杂度 $\mathcal O(n\log V)$。

参考代码：
```cpp
#include<bits/stdc++.h>
#define ll long long
#define mxn 100003
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define rept(i,a,b) for(int i=(a);i<(b);++i)
#define drep(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
struct node{
	int x,ls,rs;
	ll s[2];
}t[mxn*40];
int n,tot,a[mxn],rt[mxn<<1];
ll ans;
inline ll get(ll x,ll y){
	return y*y-(x-1)*(x-1);
}
void push_up(int p,int l,int r,int mid){
	t[p].x=t[t[p].ls].x^t[t[p].rs].x;
	t[p].s[0]=(t[p].rs?t[t[p].rs].s[0]:get(mid+1,r))+(t[p].ls?t[t[p].ls].s[t[t[p].rs].x]:t[t[p].rs].x==0?get(l,mid):0);
	t[p].s[1]=t[t[p].rs].s[1]+(t[p].ls?t[t[p].ls].s[!t[t[p].rs].x]:t[t[p].rs].x?get(l,mid):0);
}
void upd(int &p,int x,int l,int r){
	if(!p)p=++tot;
	if(l==r){
		t[p].x=1,t[p].s[1]=x*2-1;
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid)upd(t[p].ls,x,l,mid);
	else upd(t[p].rs,x,mid+1,r);
	push_up(p,l,r,mid);
}
int mrg(int x,int y,int a,int b,int l,int r){
	if(!x&&!y){
		if(a&&b)ans+=get(l,r);
		return 0;
	}
	if(!x){
		if(a)ans+=t[y].s[b^1];
		return y;
	}
	if(!y){
		if(b)ans+=t[x].s[a^1];
		return x;
	}
	if(l==r){
		if((t[x].x^a)&&(t[y].x^b))ans+=l*2-1;
		t[x].x^=t[y].x;
		t[x].s[t[x].x]=l*2-1,t[x].s[t[x].x^1]=0;
		return x;
	}
	int mid=(l+r)>>1;
	t[x].ls=mrg(t[x].ls,t[y].ls,a^t[t[x].rs].x,b^t[t[y].rs].x,l,mid);
	t[x].rs=mrg(t[x].rs,t[y].rs,a,b,mid+1,r);
	push_up(x,l,r,mid);
	return x;
}
signed main(){
	scanf("%d",&n);
	rep(i,1,n){
		scanf("%d",&a[i]),a[i]>>=1;
		upd(rt[i],a[i],1,1e6);
	}
	int x,y;
	rept(tt,1,n){
		scanf("%d%d",&x,&y);
		ans=0;
		rt[n+tt]=mrg(rt[x],rt[y],0,0,1,1e6);
		cout<<ans*4<<'\n';
	}
	return 0;
}
```
