## 思路

注意到一个很重要的性质：前缀 $\gcd$ 的不同值个数最多为 $\log V$，因为每次 $\gcd$ 变化至少会除以 $2$，这意味着整个序列的不同 $\gcd$ 段最多只会有 $n \log V$ 个。

我们对询问的 $l$ 扫描线，变为求前缀 $\gcd \times \operatorname{sum}$ 最大值。当 $\gcd$ 相同时，显然右端点最大的序列最优，考虑 st 表预处理区间 $\gcd$，每次新加入 $l$ 时二分 $\gcd$ 相同的右端点最大值，并使用树状数组维护前缀 $\max$。

这时我们发现一个问题，即使右端点最大后可能超出询问的 $r$，最大值序列还可能以询问的 $r$ 作为右端点，于是变为求以 $r$ 为右端点的后缀 $\gcd \times \operatorname{sum}$ 最大值，可以同样使用上面的方法处理。

总时间复杂度 $O((n+q)\log^2V\log n)$，常数很小，可以通过。

## 代码

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
int n,q,a[200005],st[200005][25];
LL aa[200005],ans[200005],c[200005];
struct node{
	int l,r,id;
}b[200005];
bool cmp(node x,node y){
	return x.l>y.l;
}
void add(int x,LL v){
	while(x<=n) c[x]=max(c[x],v),x+=(x&-x);
}
LL qu(int x){
	LL res=0;
	while(x) res=max(res,c[x]),x-=(x&-x);
	return res;
}
int sol(int l,int r){
	int k=log2(r-l+1);
	return __gcd(st[l][k],st[r-(1<<k)+1][k]);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(),cout.tie();
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i],st[i][0]=a[i],aa[i]=a[i]+aa[i-1];
	for(int j=1;(1<<j)<=n;j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			st[i][j]=__gcd(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	for(int i=1;i<=q;i++)
		cin>>b[i].l>>b[i].r,b[i].id=i;
	sort(b+1,b+1+q,cmp);
	int r=n;
	for(int i=1;i<=q;i++){
		while(r>=b[i].l){
			int nw=r;
			while(nw<=n){
				int L=nw,R=n,mid;
				while(L<=R){
					mid=(L+R)/2;
					if(sol(r,nw)==sol(r,mid))
						L=mid+1;
					else
						R=mid-1;
				}
				add(L-1,sol(r,L-1)*(aa[L-1]-aa[r-1]));
				nw=L;
			}
			r--;
		}
		ans[b[i].id]=qu(b[i].r);
		int nw=b[i].r;
		while(nw>=b[i].l){
			int L=b[i].l,R=nw,mid;
			while(L<=R){
				mid=(L+R)/2;
				if(sol(nw,b[i].r)==sol(mid,b[i].r))
					R=mid-1;
				else
					L=mid+1;
			}
			ans[b[i].id]=max(ans[b[i].id],sol(R+1,b[i].r)*(aa[b[i].r]-aa[R]));
			nw=R;
		}
	}
	for(int i=1;i<=q;i++)
		cout<<ans[i]<<endl;
	return 0;
}
```
