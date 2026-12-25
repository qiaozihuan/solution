## 思路：
三维偏序板题。

显然，满足条件二时一定满足条件一，证明如下：

设数对 $(a,b)$ 满足条件二，那么 $(b,a)$ 一定满足条件二，然而，$(a,b),(b,a)$ 必然有一者满足条件一。

于是我们只要管后三个条件，这不就跟三位偏序模板没区别了么，我们约定 $pos_{i_j}$ 表示 $i$ 在 $P(j)$ 所在的位置，那么条件就是：

$$pos_{i_1}\le pos_{j_1},pos_{i_2}\le pos_{j_2},pos_{i_3}\le pos_{j_3}$$

这个 $pos$ 的计算显然不用说，那么就完事了。
## code：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int NA=5e5+5;
struct node{
	int a,b,c;
}a[NA],tmp[NA];
bool cmp(node x,node y){
	if(x.a!=y.a) return x.a<y.a;
	if(x.b!=y.b) return x.b<y.b;
	return x.c<y.c;
}
int n,k,cnt,tr[NA];
long long ans;
int lowbit(int x){
	return x&-x;
}
void modify(int x,int v){
	while(x<=n){
		tr[x]+=v;
		x+=lowbit(x);
	}
}
int query(int x){
	int ans=0;
	while(x){
		ans+=tr[x];
		x-=lowbit(x);
	}
	return ans;
}
void CDQ(int l,int r){
	if(l==r) return ;
	int mid=(l+r)>>1;
	CDQ(l,mid);
	CDQ(mid+1,r);
	int p=l,q=mid+1,tot=l;
	while(p<=mid&&q<=r){
		if(a[p].b<=a[q].b){
			modify(a[p].c,1);
			tmp[tot++]=a[p++];
		}
		else{
			ans+=query(a[q].c);
			tmp[tot++]=a[q++];
		}
	}
	while(p<=mid){
		modify(a[p].c,1);
		tmp[tot++]=a[p++];
	}
	while(q<=r){
		ans+=query(a[q].c);
		tmp[tot++]=a[q++];
	}
	for(int i=l;i<=mid;i++){
		modify(a[i].c,-1);
	}
	for(int i=l;i<=r;i++){
		a[i]=tmp[i];
	}
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		a[x].a=i;
	}
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		a[x].a=i;
	}
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		a[x].b=i;
	}
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		a[x].c=i;
	}
	sort(a+1,a+n+1,cmp);
	CDQ(1,n);
	cout<<ans; 
	return 0;
} 
```
