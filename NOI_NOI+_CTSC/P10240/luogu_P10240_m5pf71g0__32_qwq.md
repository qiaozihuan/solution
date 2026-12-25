首先最大化搬走的数量是板子，直接在权值线段树上二分即可得到数量。

注意到每件物品只会删除一次，所以说假如我们找到一件物品并删除的时间复杂度是 $O(\Delta)$，那么总的时间复杂度是 $O(n\Delta)$ 的。

对于字典序的最大/最小化，我们有一种方法是依次确定每一位。容易发现可行性是具有单调性的，所以说满足可二分性，那么问题转化为选出 $[mid,n]$ 的前 $k$ 大，树状数组套权值线段树即可，时间复杂度 $O(n\log^3n)$。

更进一步地，我们发现每次二分得到的位置显然是递增的，否则因为前一个选出来的条件是后面有合法的方案，所以后面这些数就能选出来合法的所以显然不会去选更靠前的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e4+5;
int n,k,m,rest,ans,tot,root[N],a[N],lsh[N];
struct node{ int ls,rs,sum,cnt; }t[N<<9];
void update(int p,int l,int r,int pos,int val){
	t[p].cnt+=val,t[p].sum+=lsh[pos]*val;
	if(l==r) return;
	int mid=l+r>>1;
	if(pos<=mid){
		if(!t[p].ls) t[p].ls=++tot;
		update(t[p].ls,l,mid,pos,val);
	} else{
		if(!t[p].rs) t[p].rs=++tot;
		update(t[p].rs,mid+1,r,pos,val);
	}
}
int lowbit(int x){ return x&-x; }
void add(int x,int y){ for(int i=x;i<=n;i+=lowbit(i)) update(root[i],1,m,a[x],y); }
int Kth(int l,int r,int k){
	vector<int> add,del;
	int x=r;
	for(;x;x-=lowbit(x)) add.emplace_back(root[x]);
	x=l-1;
	for(;x;x-=lowbit(x)) del.emplace_back(root[x]);
	int L=1,R=m,sum=0,c=0;
	for(auto p:add) c+=t[p].cnt;
	for(auto p:del) c-=t[p].cnt;
	if(c<k) return 1e18;
	while(L<R){
		int mid=L+R>>1,c=0;
		for(auto p:add) c+=t[t[p].ls].cnt;
		for(auto p:del) c-=t[t[p].ls].cnt;
		if(c<=k){
			L=mid+1;
			k-=c;
			for(int i=0,len=add.size();i<len;++i) sum+=t[t[add[i]].ls].sum,add[i]=t[add[i]].rs;
			for(int i=0,len=del.size();i<len;++i) sum-=t[t[del[i]].ls].sum,del[i]=t[del[i]].rs;
		} else{
			R=mid;
			for(int i=0,len=add.size();i<len;++i) add[i]=t[add[i]].ls;
			for(int i=0,len=del.size();i<len;++i) del[i]=t[del[i]].ls;
		}
	}
	return sum+k*lsh[R];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>k,rest=n;
	for(int i=1;i<=n;++i) cin>>a[i],lsh[i]=a[i];
	sort(lsh+1,lsh+n+1);
	m=unique(lsh+1,lsh+n+1)-lsh-1;
	for(int i=1;i<=n;++i) a[i]=lower_bound(lsh+1,lsh+m+1,a[i])-lsh;
	for(int i=1;i<=n;++i) root[i]=++tot;
	for(int i=1;i<=n;++i) add(i,1);
	while(rest){
		++ans;
		int l=1,r=n;
		while(l<r){
			int mid=l+r+1>>1;
			if(Kth(1,n,mid)<=k) l=mid;
			else r=mid-1;
		}
		int K=r,s=k;
		while(K){
			int l=1,r=n;
			while(l<r){
				int mid=l+r+1>>1;
				if(Kth(mid,n,K)<=s) l=mid;
				else r=mid-1;
			}
			s-=lsh[a[r]];
			add(r,-1);
			--K,--rest;
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
