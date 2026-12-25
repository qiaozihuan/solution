决策单调性板子题。

考虑将原问题转化，先选择一部分 $a$，然后选择被选当中 $k$ 个 $a+b$ 最大的，减掉，即为一个合法的备选答案。

于是我们考虑将原序列按 $a_i+b_i$ 排序，那么对于一个 $k$，我们就可以将问题转化为找到一个 $p$，使得 $\displaystyle\sum_{i=p}^{n}a_i$ 减去前 $p-1$ 中 $b$ 的前 $k$ 小最大。这个最大值就是答案。

考虑优化，发现转移时有单调性，直接分治即可做到 $O(n\log n\log V)$。


```cpp
#include<bits/stdc++.h>
#define int long long
#define fir first
#define sec second
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=2e5+5,V=1e9,inf=1e18;
int n,q;
struct node{
	int a,b;
}p[Maxn];
int suf[Maxn];
struct Tree{
	int ls,rs,data,sum;
}t[Maxn<<6];
int root[Maxn],cnt;
void change(int&x,int y,int l,int r,int d){
	x=++cnt;t[x]=t[y];t[x].data+=d;t[x].sum++;if(l==r)return;
	int mid=l+r>>1;
	if(mid>=d)change(t[x].ls,t[y].ls,l,mid,d);
	else change(t[x].rs,t[y].rs,mid+1,r,d);
}
int query(int x,int l,int r,int k){
	if(l==r)return k*l;
	int mid=l+r>>1;
	if(t[t[x].ls].sum<k)return t[t[x].ls].data+query(t[x].rs,mid+1,r,k-t[t[x].ls].sum);
	return query(t[x].ls,l,mid,k);
}
int ans[Maxn];
inline int get(int i,int j){
	return suf[j]-query(root[j-1],1,V,i);
}
void solve(int l,int r,int L,int R){
	if(l>r||L>R)return;
	int mid=l+r>>1;
	pair<int,int>tmp={-inf,0};
	for(int i=max(L,mid+1);i<=R;i++)tmp=max(tmp,make_pair(get(mid,i),i));
	ans[mid]=tmp.fir;solve(l,mid-1,L,tmp.sec);solve(mid+1,r,tmp.sec,R);
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	n=read();q=read();
	for(int i=1;i<=n;i++)p[i]={read(),read()};
	sort(p+1,p+1+n,[&](node i,node j){return i.a+i.b>j.a+j.b;});
	for(int i=1;i<=n;i++)change(root[i],root[i-1],1,V,p[i].b);
	for(int i=n;i;i--)suf[i]=suf[i+1]+p[i].a;
	solve(0,n,1,n+1);
	while(q--)printf("%lld\n",ans[read()]);
	return 0;
}

```
