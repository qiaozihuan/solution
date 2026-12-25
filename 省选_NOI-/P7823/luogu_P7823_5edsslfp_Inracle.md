前置知识：DP、线段树。

### Step 1

我们先想一个 DP。可以用一维表示那个不一定等于 $k_i$ 的闹钟。所以我们令 $dp_{i,j}$ 为第 $i$ 天，一个闹钟等于 $k_i$（已合法），另一个等于 $j$ 时，最小的代价是多少。

转移时把上一天的任意一个闹钟变成 $k_i$，分讨，有

$$
dp_{i,k_{i-1}}=\min(dp_{i-1,j}+|j-k_i|)\\

dp_{i,j}=\min(dp_{i,j},dp_{i-1,j}+|k_i-k_{i-1}|)
$$

这两种。

这样的时间复杂度是 $O(nV)$ 的，显然过不了。

### Step 2

柿子感觉优化不了，只能**优化转移**。我们注意到，第一个式子能**拆绝对值**，拆成

$$
dp_{i,k_{i-1}}=\min(dp_{i-1,j}+j-k_i)\ \ \ (j \ge k_i)\\
dp_{i,k_{i-1}}=\min(dp_{i-1,j}-j+k_i)\ \ \ (j < k_i)
$$

之类的。诶，这下我们就可以用线段树维护 $dp_{i,j}+j$ 和 $dp_{i,j}-j$ 了，全局查最小值了！然后再把 $dp_{i,k_i}$ 单点修改。

而对于第二个式子，其实就是全局加 $|k_i-k_{i-1}|$，如果不想写 `update`（比如我），记录一个**全局偏移量**就可以了。

所以，我们的线段树只维护的是当前的 $dp_i$ 这样的一维数组。又注意到值域有点大，所以先离散化掉（$dp$ 的第二个下标只会是 $0/k_i$）。

这样，我们来总结线段树从 $dp_{i-1}$ 维护到 $dp_i$ 的全过程：

1. 先查第一个式子转移的 $\min$，加上全局偏移量，存下来**不**急着插入；
2. 对全局偏移量加上 $|k_i-k_{i-1}|$，相当于转移了第二个式子。
3. 插入第一步里的 $\min$，注意到全局偏移量改变，所以插入 $\min$ 减去全局偏移量的值。

最后对线段树的每个叶子拿出 $dp_{n,j}-j$，获得 $dp_{n,j}$ 取最小值，做完了。

时间复杂度 $O(n\log n)$。

### Step 3

```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db long double
#define Pii pair<int,int>
#define fi first
#define se second
#define inline
#define swap(x,y) x^=y^=x^=y
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

#define mi ((L+R)>>1)
#define idl (id<<1)
#define idr (id<<1|1)

using namespace std;
const int N=1e5+10;
const int rp=1e6+10;

int n,p[N],b[N],mp[N]; ll ans=1e18,phi;//phi 是全局偏移量
struct node{int l,r; ll v1,v2;}tr[N<<2];
char buf[rp],*p1=buf,*p2=buf;

inline int read()
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

inline void up(int id)
{
	tr[id].v1=min(tr[idl].v1,tr[idr].v1);
	tr[id].v2=min(tr[idl].v2,tr[idr].v2);
}

inline void build(int id,int L,int R)
{
	tr[id]={L,R};
	if(L==R)
	{
		if(L>1) tr[id].v1=tr[id].v2=1e18;
		mp[L]=id; return;//mp 存的是叶子结点的 id
	}
	build(idl,L,mi); build(idr,mi+1,R); up(id);
}

inline ll get1(int id,int L,int R)
{
	if(tr[id].l>R||tr[id].r<L) return 1e18;
	if(L<=tr[id].l&&tr[id].r<=R) return tr[id].v1;
	return min(get1(idl,L,R),get1(idr,L,R));
}//求 min(dp_{i,j}+j)

inline ll get2(int id,int L,int R)
{
	if(tr[id].l>R||tr[id].r<L) return 1e18;
	if(L<=tr[id].l&&tr[id].r<=R) return tr[id].v2;
	return min(get2(idl,L,R),get2(idr,L,R));
}//求 min(dp_{i,j}-j)

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n;++i) cin>>p[i],b[i]=p[i];
	sort(b+1,b+n+2); int cnt=unique(b+1,b+n+2)-b-1;//j 可能是 0/k_i，离散化要注意
	for(int i=1;i<=n;++i) p[i]=lower_bound(b+1,b+cnt+1,p[i])-b;
	build(1,1,cnt);
	for(int i=1;i<=n;++i)
	{
		ll res=min(get1(1,p[i],cnt)-b[p[i]],get2(1,1,p[i]-1)+b[p[i]])+phi;
		//先找第一个式子的最小值，加上偏移量得到真实值
		phi+=abs(b[p[i]]-b[p[i-1]]);//加偏移量
		int nw=mp[p[i-1]];
		tr[nw].v1=min(tr[nw].v1,res+b[p[i-1]]-phi);//减去现在偏移量，得到线段树值
		tr[nw].v2=min(tr[nw].v2,res-b[p[i-1]]-phi);
		while(nw>1) nw>>=1,up(nw);//反正是单点改，不用写函数
	}
	for(int i=1;i<=cnt;++i) ans=min(ans,tr[mp[i]].v1-b[i]+phi);//统计每个叶子
	cout<<ans;
	return 0;
}

//dp[i][j]=min(dp[i-1][j]+abs(p[i]-p[i-1]))
//dp[i][p[i-1]]=min(dp[i-1][j]+abs(j-p[i]))
//j>=p[i] dp[i][p[i-1]]=min(dp[i-1][j]+j-p[i])
//j<p[i] dp[i][p[i-1]]=min(dp[i-1][j]-j+p[i])
```
