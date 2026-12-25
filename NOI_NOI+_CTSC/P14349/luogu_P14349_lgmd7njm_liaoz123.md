由于顺序可以任意排，我们可以将蛋糕按 $C_i$ 进行排序来去掉第二个和式中的绝对值，变成 $2(C_{max}-C_{min})$。

如果确定了头尾元素，我们便可以直接得出第二个和式的值，对于第一个和式，可以考虑使用主席树求出区间前 $m$ 大之和，从而不难求出整个的值。

但是我们不可能去真的枚举头尾元素，只能再尝试去找一些性质。由于主席树的存在，我们不便于用数据结构，cdq 等技巧直接优化转移。于是大胆猜测该转移具有决策单调性。

实际上也确实是有的，设 $f_i$ 为强制选择第 $i$ 块蛋糕最为尾部元素的最优代价，如果我们已知 $f_i$ 及其最优头部元素 $p_i$，考虑 $f_{i+1}$ 与 $p_{i+1}$，如果 $p_{i+1}<p_i$，则说明 $[p_{i+1},i]$ 中的前 $m-1$ 大之和要**大于** $[p_i,i]$ 中的前 $m-1$ 大，如果前者包含了第 $i$ 块，那必然在 $i$ 处选择 $p_i$ 作为决策点**不优于**以 $p_{i+1}$ 作为转移点。前者不包含第 $i$ 块蛋糕的情况也是同理。

所以我们可以套路地使用分治，并结合主席树快速计算代价。复杂度 $O(n\log ^2n)$。

注意题目要求恰好 $m$ 个蛋糕，所以需要注意决策点枚举的范围。答案可能是负数。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
struct node{
	int ls,rs,cnt;
	ll sum;
}s[N<<5];
struct obj{
	ll a,b;
	bool operator <(const obj x)const{
		if(b!=x.b)return b<x.b;
		return a<x.a;
	}
}a[N];
int root[N],cnt,cc,m,n;ll b[N],f[N];
int change(int kk,int l,int r,int x){
	int k=++cnt;s[k]=s[kk];
	s[k].cnt++;s[k].sum+=b[x];
	if(l==r)return k;int mid=(l+r>>1);
	if(x<=mid)s[k].ls=change(s[kk].ls,l,mid,x);
	else s[k].rs=change(s[kk].rs,mid+1,r,x);
	return k;
}
ll query(int k,int kk,int l,int r,int x){
	if(l==r)return b[l]*x;
	int res=s[s[k].rs].cnt-s[s[kk].rs].cnt;int mid=(l+r>>1);
	if(res<=x)return s[s[k].rs].sum-s[s[kk].rs].sum+query(s[k].ls,s[kk].ls,l,mid,x-res);
	else return query(s[k].rs,s[kk].rs,mid+1,r,x);
}
void solve(int l,int r,int pl,int pr){
	if(l>r)return;
	int mid=(l+r>>1),pmid=pl;
	for(int i=pl;i<=min(pr,mid-m+1);i++){
		ll w=query(root[mid],root[i-1],1,cc,m)-2*(a[mid].b-a[i].b);
		if(w>f[mid])f[mid]=w,pmid=i;
	}
	solve(l,mid-1,pl,pmid);
	solve(mid+1,r,pmid,pr);
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld%lld",&a[i].a,&a[i].b);
		b[++cc]=a[i].a;f[i]=-2e18;
	}
	sort(a+1,a+n+1);sort(b+1,b+cc+1);
	cc=unique(b+1,b+cc+1)-b-1;
	for(int i=1;i<=n;i++){
		a[i].a=lower_bound(b+1,b+cc+1,a[i].a)-b;
		root[i]=change(root[i-1],1,cc,a[i].a);
	}
	solve(1,n,1,n);ll ss=-2e18;
	for(int i=1;i<=n;i++)ss=max(ss,f[i]);
	cout<<ss<<endl;
	return 0;
}
```
