给一个更加简单粗暴的思路，什么 ST 表，给你这么大空间。无脑上线段树啊！

这个数据范围和内存大概率是个 dp 了。

显然的，这是三个连续区间，那么就只需要转移到到达第三行的位置就好了。

我们不妨先思考如何处理第二行的限制：定义 $dp[i]$ 代表解锁到 $i$，且 $i$ 是一个右端点的最大收益。

那么就有两种可能：

- 从第二行过来。
  
- 从第一行的一个位置下来。

我们假设现在处理的是 $(l,i,k)$。

那么 $dp[i]$ 可以是：

- 第一行的 $1 -> j$ 与第二行的 $j -> i$ 的贡献和减去 $k$，其中 $j∈[l,i]$

- $dp[j]$+第二行的 $j+1-> i$ 的贡献，再减去 $k$，其中 $j∈[l-1,i-1]$。

我们设 $s$ 数组是第二行的对应前缀和，$b$ 数组是第一行的对应前缀和，$g$ 是第三行的对应前缀和。

那么 $dp[i]$ 可以被如下方法转移：

- $(b[j]-s[j-1])+s[i]-k$

- $(dp[j]-s[j])+s[i]-k$

直接上两个线段树处理这个问题。

有了这个之后去处理代价，代价就是往右数的第一个 dp 减去这一段收益，再加上第三行的收益

发现一个性质：我们最多只有一个线段没有到达其右端点，否则我们可以删掉左端点更靠右的一个，因为其没有用。

所以我们去枚举这个线段 $[l,r]$。

假设我们走了 $[i,j]$。

- 若 $i$ 是右端点，则为 $(dp[i]-s[i])+(s[j]-g[j-1])+g[n]-k$，其中 $i,j∈[l-1,r]$
  
- 只走这一段，为 $(b[i]-s[i-1])+(s[j]-g[j-1])+g[n]-k$，其中 $i,j∈[l,r]$ 

这个是取值范围相同的 $A(i)+B(j)$，也可以用线段树。

所以就可以使用四颗线段树处理。

以下是代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ls(p) (p<<1)
#define rs(p) ((p<<1)|1)
#define mid ((l+r)>>1)
using namespace std;

const int N=5e5+5,M=2e6+5;
ll val1[N],val2[N];//统计答案的A(i)与B(j)记录 
int n,q;ll mp[5][N],sum[5][N],dp[N];//mp原数组，sum前缀和，dp是记录到第二行 
struct edge{int l,r,k;}a[N];vector<edge> v[N];//特殊帮助 
/**不想再写一遍了，套上来，T7_Daniel 你自己看着改： b,s,g 分别是 1,2,3 行 的前缀和 */
struct Seg1{//处理前两个的，tr1是(b[j]-s[j-1])，tr2是(dp[j]-s[j])  
	struct node{ll maxn;}tr[M];
	inline void init(){for(int i=1;i<=2e6;i++) tr[i].maxn=-1e18;}
	inline void change(int p,int l,int r,int x,ll k){
		tr[p].maxn=max(tr[p].maxn,k);
		if(l==r) return;
		if(x<=mid) change(ls(p),l,mid,x,k);
		else change(rs(p),mid+1,r,x,k);
	}
	inline ll ask(int p,int l,int r,int x,int y){
		if(x<=l && r<=y) return tr[p].maxn;
		ll res=-1e18;
		if(x<=mid) res=max(res,ask(ls(p),l,mid,x,y));
		if(y>mid) res=max(res,ask(rs(p),mid+1,r,x,y));
		return res; 
	}
}tr1,tr2; 
struct Seg2{//统计答案，tr3是(dp[i]-s[i]) & (s[j]-g[j-1])，tr4是(b[i]-s[i-1]) & (s[j]-g[j-1])
	struct node{ll maxn1,maxn2,sum;}tr[M];//maxn1是关于i的，maxn2是关于j的，sum是当前区间的和 
	inline void pushup(node &p,node x,node y){
		p.maxn1=max(x.maxn1,y.maxn1);
		p.maxn2=max(x.maxn2,y.maxn2);
		p.sum=max(x.maxn1+y.maxn2,max(x.sum,y.sum));//左i右j或者继承 
	}
	inline void build(int p,int l,int r){
		if(l==r){tr[p]={val1[l],val2[l],val1[l]+val2[l]};return;}
		build(ls(p),l,mid);build(rs(p),mid+1,r);pushup(tr[p],tr[ls(p)],tr[rs(p)]);
	}
	inline node ask(int p,int l,int r,int x,int y){
		if(x<=l && r<=y) return tr[p];
		if(y<=mid) return ask(ls(p),l,mid,x,y);//全都在左边
		if(x>mid) return ask(rs(p),mid+1,r,x,y);//全都在右边
		node lx=ask(ls(p),l,mid,x,y),rx=ask(rs(p),mid+1,r,x,y);//把两边的都得到
		node res;pushup(res,lx,rx);return res;//合并，返回答案 
	}
}tr3,tr4;

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

int main(){
	cin>>n>>q;
	for(int i=1;i<=3;i++)
		for(int j=1;j<=n;j++) mp[i][j]=read(),sum[i][j]=sum[i][j-1]+mp[i][j];
	for(int i=1;i<=q;i++) a[i]={read(),read(),read()},v[a[i].r].push_back(a[i]); 
	
	for(int i=1;i<=n;i++) dp[i]=-1e18;tr1.init();tr2.init();//初始化
	for(int i=1;i<=n;i++){
		tr1.change(1,1,n,i,sum[1][i]-sum[2][i-1]);
		for(int j=0;j<v[i].size();j++){//当前是右端点，枚举，线段树状态转移，更新 
			int l=v[i][j].l,k=v[i][j].k;
			if(i>1) dp[i]=max(dp[i],tr2.ask(1,1,n,max(l-1,1),i-1)+sum[2][i]-k);//当前点中有右端点的最优转移 
			dp[i]=max(dp[i],tr1.ask(1,1,n,l,i)+sum[2][i]-k);//在这里面走一段的最优转移 
		}
		tr2.change(1,1,n,i,dp[i]-sum[2][i]);//放入 
	}
	
	for(int i=1;i<=n;i++) val1[i]=dp[i]-sum[2][i],val2[i]=sum[2][i]-sum[3][i-1];
	tr3.build(1,1,n);//初始化tr3 
	
	for(int i=1;i<=n;i++) val1[i]=sum[1][i]-sum[2][i-1],val2[i]=sum[2][i]-sum[3][i-1];
	tr4.build(1,1,n);//初始化tr4 
	
	ll res=-1e18;//枚举是哪一个没走完
	for(int i=1;i<=q;i++) res=max(res,tr3.ask(1,1,n,a[i].l-1,a[i].r).sum+sum[3][n]-a[i].k);//当前走右端点 
	for(int i=1;i<=q;i++) res=max(res,tr4.ask(1,1,n,a[i].l,a[i].r).sum+sum[3][n]-a[i].k);//只走这一段 
	cout<<res; 
	return 0;
}
```
