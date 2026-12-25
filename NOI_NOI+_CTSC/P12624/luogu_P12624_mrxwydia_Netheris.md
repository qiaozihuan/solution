很板的题。

首先发现 $h,a$ 数组没什么用，一看就可以直接处理为一个数组：我们设 $b_i$ 为第 $i$ 个试验的贡献，当 $h_i>a_i$ 时 $b_i=h_i-a_i$，否则 $b_i=(a_i-h_i)\times k$。

交换操作可以看作是将一个 $b_i>0$ 的地方改为 $-b_i\times k$。

那么现在我们将问题转化为了选择一个子区间，选择最大的大于 $0$ 的 $b$ 改掉（没有就不改）后，子区间 $b$ 的和大于等于 $0$ 的方案数。

直接用单调栈貌似并不好做，所以考虑分治，枚举最大值双指针做，用一个数据结构维护即可。

时间复杂度 $O(n\log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define rnd() abs((int)_rnd())
#define int long long
using namespace std;
inline int read(){
  int x=0;bool f=0;char ch=getchar();
  while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
  while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
  return f?-x:x;
}
mt19937 _rnd(time(0));
const int Maxn=2e5+5;
int n,k;
int a[Maxn],h[Maxn];
struct tree{
	int ls,rs,key,val,tag,si;
}t[Maxn];
int rt,cnt;
inline void add_(int x,int p){
	if(!x)return;
	t[x].val+=p;t[x].tag+=p;
}
inline void spread(int x){
	if(!x)return;
	add_(t[x].ls,t[x].tag);add_(t[x].rs,t[x].tag);
}
inline void update(int x){
	t[x].si=t[t[x].ls].si+t[t[x].rs].si+1;
}
void split(int root,int&x,int&y,int val){
	if(!root)return void(x=y=0);
	spread(root);
	if(t[root].val<=val){
		x=root;split(t[x].rs,t[x].rs,y,val);
	}else{
		y=root;split(t[y].ls,x,t[y].ls,val);
	}update(root);
}
int merge(int x,int y){
	if(!x||!y)return x^y;
	spread(x);
	if(t[x].key>t[y].key){t[x].rs=merge(t[x].rs,y);update(x);return x;}
	t[y].ls=merge(x,t[y].ls);update(y);return y;
}
inline void ins(int val){
	int x,y;split(rt,x,y,val);
	t[++cnt]={0,0,rnd(),val,0,1};
	rt=merge(merge(x,cnt),y);
}
inline int query(int val){
	int x,y;split(rt,x,y,val-1);
	int res=t[y].si;
	rt=merge(x,y);return res;
}
inline void clear(){rt=0;while(cnt)t[cnt--]={0,0,0,0,0,0};}
int ans;
int ma[Maxn],sum[Maxn];
void solve(int l,int r){
	if(l==r)return void(ans+=(a[l]==0));
	int mid=l+r>>1;
	clear();
	ma[mid]=max(0ll,a[mid]);sum[mid]=a[mid];
	for(int i=mid-1;i>=l;i--)ma[i]=max(ma[i+1],a[i]),sum[i]=sum[i+1]+a[i];
	ma[mid+1]=max(0ll,a[mid+1]);sum[mid+1]=a[mid+1];
	for(int i=mid+2;i<=r;i++)ma[i]=max(ma[i-1],a[i]),sum[i]=sum[i-1]+a[i];
	int p=mid;
	for(int i=mid+1;i<=r;i++){
		while(p>=l&&ma[p]<=ma[i])ins(sum[p--]);
		ans+=query(ma[i]*(k+1)-sum[i]);
	}
	
	clear();p=mid+1;
	for(int i=mid;i>=l;i--){
		while(p<=r&&ma[p]<ma[i])ins(sum[p++]);
		ans+=query(ma[i]*(k+1)-sum[i]);
	}
	solve(l,mid);solve(mid+1,r);
}
signed main(){
	n=read();k=read();
	for(int i=1;i<=n;i++)h[i]=read();
	for(int i=1;i<=n;i++){
		a[i]=h[i]-read();
		if(a[i]<0)a[i]*=k;
	}
	solve(1,n);printf("%lld\n",ans);
	return 0;
}

```
