## 思路

先考虑最简单的 dp。设 $f_{i,j}$ 表示游览到第 $i$ 个景点，用了 $j$ 天的答案，显然有 $f_{i,j}=\displaystyle\max_{p=i-k}^{i-1} (f_{p,j-1}+\displaystyle\max_{q=p+1}^i a_i)$。但这样做时间复杂度是 $O(nk)$ 的，空间复杂度也是 $O(nk)$，过不去。

因为有天数最少的限制，所以我们可以设 $f_i$ 表示游览到第 $i$ 个景点且花费天数最少的答案。这么一来，我们可以省掉一维。转移方程变为 $f_i=\displaystyle\max_{p=i-k}^{i-1} (f_p+\displaystyle\max_{q=p+1}^i a_i-inf)$，其中，$inf$ 是一个极大值。这样可以保证花费天数最少。但这样时间复杂度仍为 $O(nk)$。所以接下来要优化转移过程。

我们发现，上述转移相当于求两次区间最大值。我们可以用线段树维护 $f_i$ 的区间最大值。那么如何修改呢？我们可以使用单调栈，每次找到一段会被当前 $a_i$ 影响的区间，并修改，即把以前的最大值减掉，加上新的最大值。再思考一下，会发现每个 $f_i$ 其实只能由 $[i-k,\lfloor \dfrac{i-1}{k} \rfloor\times k]$ 中转移过来。否则无法满足最小天数。至此，本题就解决了。总时间复杂度 $O(n\log n)$。

## 代码

```
#include<bits/stdc++.h>
#define int long long 
using namespace std;
const int N=1e6+5;
const int inf=1e12;
struct tree{
	int l,r,mx,tag;
}t[N<<2];
int n,k,a[N],dp[N];
stack<int>st;
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
void build(int p,int l,int r){
	t[p].l=l;t[p].r=r;
	if(l==r)return;
	int mid=(l+r)>>1;
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r); 
}
void change(int p,int l,int r,int w){
	if(l<=t[p].l&&t[p].r<=r){
		t[p].mx+=w;
		t[p].tag+=w;
		return;
	}
	int mid=(t[p].l+t[p].r)>>1;
	if(l<=mid)change(p<<1,l,r,w);
	if(r>mid)change(p<<1|1,l,r,w);
	t[p].mx=max(t[p<<1].mx,t[p<<1|1].mx); 
}
void solve(int x){
	change(1,x-1,x-1,a[x]);
	int lst=x-2;
	while(!st.empty()&&a[st.top()]<a[x]){
		int sss=a[st.top()];st.pop();
		change(1,st.top(),lst,a[x]-sss);
		lst=st.top()-1;
	}
	st.push(x);
}
void spread(int p){
	if(t[p].tag){
		t[p<<1].mx+=t[p].tag;
		t[p<<1|1].mx+=t[p].tag;
		t[p<<1].tag+=t[p].tag;
		t[p<<1|1].tag+=t[p].tag;
		t[p].tag=0;
	}
}
int ask(int p,int l,int r){
	if(l<=t[p].l&&t[p].r<=r)return t[p].mx;
	spread(p);
	int mid=(t[p].l+t[p].r)>>1;
	int aaa=-1e18;
	if(l<=mid)aaa=max(aaa,ask(p<<1,l,r));
	if(r>mid)aaa=max(aaa,ask(p<<1|1,l,r));
	return aaa;
}
signed main(){
	n=read();k=read();
	for(int i=1;i<=n;i++)a[i]=read();
	build(1,0,n);
	st.push(0);
	a[0]=1e18;
	for(int i=1;i<=n;i++){
		solve(i);
		int lll=i-k,rrr=(i-1)/k*k;if(lll<0)lll=0;
		/*int mx=a[i],w=-1e18; 
		for(int j=i-1;j>=lst;j--){
			w=max(w,dp[j]+mx-inf);
			mx=max(mx,a[j]);
		}
		dp[i]=w;*/
		dp[i]=ask(1,lll,rrr);
		change(1,i,i,dp[i]);
		//cout<<dp[i]<<endl;
	}
	cout<<dp[n];
	return 0;
}

```
