**思路**

先将式子拆成 $\lbrack 0,c-1 \rbrack $ 和 $\lbrack 0,d \rbrack $ 两段，分别求出答案后作差。

设 $lef_i$ 为满足 $\lbrack j,i\rbrack$ 中逆序对数不超过 $d$ 的最小的 $j$ ，显然 $lef_i$ 具有单调性。于是我们可以双指针扫一遍，用树状数组或线段树维护逆序对数，求出 $lef$ 数组。

计算答案时，我们可以在 $\lbrack l,r \rbrack$ 中二分找出最后一个满足 $lef_i < l$ 的 $i$ ，$\lbrack l,i \rbrack$ 中每个右端点的贡献构成一个等差数列，可以直接求和，$\lbrack i+1,r \rbrack$ 中每个右端点的贡献均被 $\lbrack l,r \rbrack$ 覆盖，可以直接用前缀和求出。

分别对 $d$ 和 $c-1$ 计算一次即可求出答案。

**Code**

写的线段树，巨慢。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+10;
int n,c,d;
#define lson k<<1
#define rson k<<1|1
#define mid ((l+r)>>1)
#define mid1 ((l+r+1)>>1)
#define s(k) tree[k]
int tree[N<<2];
void update(int k,int l,int r,int x,int y){
	if(l>x||r<x)return ;
	if(l==r){
		s(k)+=y;return;
	}
	update(lson,l,mid,x,y);update(rson,mid+1,r,x,y);
	s(k)=s(lson)+s(rson);	
}
int query(int k,int l,int r,int x,int y){
	if(l>y||r<x)return 0;
	if(x<=l&&r<=y)return s(k);
	return query(lson,l,mid,x,y)+query(rson,mid+1,r,x,y);
}
int lef1[N],lef2[N],a[N];
int sum1[N],sum2[N];
int calc(int x,int y){
	int l=x,r=y,ans=0;
	while(l<r){
		if(lef1[mid1]<x)l=mid1;
		else r=mid1-1;
	}
	ans+=((1+r-x+1)*(r-x+1)/2);
	ans+=(sum1[y]-sum1[r]);
	l=x,r=y;
	while(l<r){
		if(lef2[mid1]<x)l=mid1;
		else r=mid1-1;
	}
	ans-=((1+r-x+1)*(r-x+1)/2);
	ans-=(sum2[y]-sum2[r]);
	return ans;
}
int q;
signed main(){
	ios::sync_with_stdio(0);
	cin>>n>>c>>d;
	c--;
	for(int i=1;i<=n;i++)cin>>a[i];
	int lef=1,tot=0;
	for(int i=1;i<=n;i++){
		tot+=query(1,1,500000,a[i]+1,500000);
		update(1,1,500000,a[i],1);
		while(tot>d){
			tot-=query(1,1,500000,1,a[lef]-1);
			update(1,1,500000,a[lef],-1);
			lef++;
		}
		lef1[i]=lef;
	}
	while(lef<=n)update(1,1,500000,a[lef],-1),lef++;
	lef=1;tot=0;
	for(int i=1;i<=n;i++){
		tot+=query(1,1,500000,a[i]+1,500000);
		update(1,1,500000,a[i],1);
		while(tot>c){
			tot-=query(1,1,500000,1,a[lef]-1);
			update(1,1,500000,a[lef],-1);
			lef++;
		}
		lef2[i]=lef;
	}
	for(int i=1;i<=n;i++)sum1[i]=sum1[i-1]+i-lef1[i]+1,sum2[i]=sum2[i-1]+i-lef2[i]+1;
	cin>>q;
	while(q--){
		int l,r;
		cin>>l>>r;
		cout<<calc(l,r)<<endl;
	}
	return 0;
}

```
