这篇题解比较长，它完整详细地展示了我学习这道题的心路历程，同时每一档部分分都给出了代码实现，希望能帮到屏幕前的你。

## 题意转化

有结论：一个序列冒泡排序成升序的次数，等于原序列中的逆序对数。

简要证明：

- 冒泡排序的规则是只要发现相邻逆序对就交换，所以每交换一次逆序对数减少量为 $1$；
- 当逆序对数为 $0$ 时算法终止；
- 由于总减少量等于初始逆序对数 $inv$，而每一步交换恰好减少 $1$，所以交换次数就等于 $inv$。

所以题意转化为：任意交换一对 $a_i,a_j$，求可能得到的序列的最少逆序对个数。

读题时一些要注意的点：

1. 必须**恰好交换一次**，不能选择“不换”，所以即使初始逆序对个数为 $0$ 也只能被迫交换一次变成个数为 $1$。
2. 由于值域区间很大，有 $10^9$，所以输入后应先离散化，把值域给归到 $[1,n]$。
3. 序列中可能有重复出现的值，统计逆序对的时候要注意特殊处理。

## 暴力解法

首先可以 $O(n^2)$ 枚举要交换的位置 $i,j(i<j)$，易得只有当初始序列中 $a_i>a_j$ 时交换操作才可能减少逆序对数量，所以可以只枚举逆序对。

然后考虑交换两个位置 $i,j$ 会对序列逆序对个数产生哪些影响：

- 逆序对 $(i,j)$ 消失，数量减少 $1$；
- 显然区间 $[i,j]$ 之外的数字不会有影响；
- 对区间 $[i,j]$ 之内的数字 $a_k$：
  - 若 $a_k<a_j$ 或 $a_k>a_i$，交换前后与 $k$ 有关的逆序关系都不变，可以忽略；
  - 若 $a_j<a_k<a_i$，交换 $i,j$ 会同时破坏 $(i,k)$ 和 $(k,j)$ 两个逆序对，减少 $2$；
  - 由于元素可能重复，还要多看两种取等的情况：$a_k=a_j$ 时只有 $(i,k)$ 消失，减少 $1$；$a_k=a_i$ 时同样也只减少 $1$。
- 于是减少量可以统一写成：

$$
1+2\sum_{i<k<j}[a_j<a_k<a_i]+\sum_{i<k<j}[a_k=a_j]+\sum_{i<k<j}[a_k=a_i]
$$

在元素互不相同的经典版本里后两项恒为 $0$，就退化回熟知的 $1+2\sum[a_j<a_k<a_i]$。

计算上面的限制可以在双层枚举的同时顺便用树状数组计算。设原序列中逆序对数为 $S$，时间复杂度为 $O(n+nS)$。

:::success[参考代码（赛时）]
```cpp
// 因为效果相同，没有写单独把逆序对摘出来枚举的做法
struct BIT{
	int n; vector<ll> t;
	BIT(int l):n(l),t(l+1){}
	void add(int i,ll x){ for(;i<=n;i+=i&(-i))t[i]+=x; }
	ll sum(int i){ ll res=0; for(;i>0;i-=i&(-i))res+=t[i]; return res; }
};
void solve()
{
	int n; rd(n); vector<int> a(n+1);
	for(int i=1;i<=n;i++) rd(a[i]);
	// 先离散化，把 a[i] 压缩到 [1,m]

	ll sum=0; BIT b0(m+1);
	for(int i=n;i>=1;i--){
		sum+=b0.sum(a[i]-1); b0.add(a[i], 1);
	}
	ll ans=INF; // 必须恰好交换一次，初值不能设成 sum
	for(int i=1;i<=n;i++){
		BIT bit(m); //维护a[i+1...j-1]的值
		for(int j=i+1;j<=n;j++){
			if(a[i]==a[j]) ans=min(ans,sum); // 交换两个相等元素，逆序数不变
			else{
				int low=min(a[i],a[j]);
				int high=max(a[i],a[j]);
				ll s1=bit.sum(high-1)-bit.sum(low);  // low<a[k]<high
				ll e1=bit.sum(low)-bit.sum(low-1);   // a[k]==low
				ll e2=bit.sum(high)-bit.sum(high-1); // a[k]==high
				ll dec=2*s1+e1+e2+1;
				ll delta=dec*(a[i]<a[j]?1:-1);
				ans=min(ans,sum+delta);
			}
			bit.add(a[j],1);
		}
	}
	printf("%lld\n", ans);
}
```
:::

## 优化 1

思考上面的暴力思路能如何优化，我们要快速解决两个东西：逆序对位置和 $s(i,j)=\sum_{i<k<j}[a_j<a_k<a_i]$。

有一个很妙的数形结合的思路：

- 建立坐标系，并把每个数字标记为点 $(i,a_i)$；
- 则逆序对关系 $(i,j)$ 等价于点 $i$ 在点 $j$ 的左上方；
- 发现每交换一对 $(i,a_i)$ 和 $(j,a_j)$，根据上述限制 $k\in(i,j),a_k\in(a_j,a_i)$，受影响的元素 $k$ 只可能是以这两点为左上、右下顶点构成的**矩形中的点**；
- 减少的逆序对数即为矩形中的点数，这样就把逆序对计数问题转化为了二维数点问题。

代码实现上：

- 逆序对可以用权值线段树，叶子存储每个值出现的位置，维护值域区间内的最小下标，每次枚举 $j$ 时递归找出“值大于 $a_j$ 且位置在 $j$ 之前”的点。（糖了，如果只是求逆序对位置，跑一遍归并排序就行）
- 区间查询，即坐标系中查询一个矩形范围内的点数。考虑用类似二维前缀和的公式，定义 $d(x,y)=\#\{p\le x,a_p\le y\}$，则 $s(i,j)=d(j-1,a_i-1)-d(i,a_i-1)-d(j-1,a_j)+d(i,a_j)$，即可将每次询问拆成四次查询。

  这里用 $a_i-1$、$a_j$ 卡住边界，天然只统计严格落在矩形内部的点，等于端点的元素不会被误算进来。

  将所有查询按照 $x$ 排序，扫描时维护值域树状数组桶，即可 $O(n+S\log n)$ 解决。

:::success[参考代码]
```cpp
//刚开始没想到相等的情况，所以这里并未处理，为错误示例，仅参考

//---------值域树状数组---------
struct BIT{
	int n; vector<ll> t;
	BIT(int l):n(l),t(l+1){}
	void add(int i,ll d){ for(;i<=n;i+=i&(-i))t[i]+=d; }
	ll sum(int i){ ll res=0; for(;i>0;i-=i&(-i))res+=t[i]; return res; }
};

//-----------线段树-----------
struct Segtree{ //叶子u存储数值u的下标
#define ls rt<<1
#define rs rt<<1|1
	int n; vector<int> minn,pos; //子树最小下标、每个值在原序列中对应的下标
	Segtree(int l,const vector<int> &vis){ //初始化，vis[i]为数值i出现的下标
		n=l; pos=vis; minn.assign(4*n+7,1e9);
		build(1,n);
	}
	void build(int l,int r,int rt=1){ //建树
		if(l==r){ minn[rt]=pos[l]; return; }
		int mid=(l+r)>>1;
		build(l,mid,ls),build(mid+1,r,rs);
		minn[rt]=min(minn[ls],minn[rs]);
	}
	void get(int L,int R,int j,int l,int r,vector<int> &p,int rt=1){ //查询在值域区间[L,R]中，所有下标<j的位置，返回到p数组中
		if(r<L||l>R||minn[rt]>=j) return; //不合法情况
		if(l==r){ p.push_back(minn[rt]); return; } //统计答案
		int mid=(l+r)>>1;
		get(L,R,j,l,mid,p,ls),get(L,R,j,mid+1,r,p,rs);
	}
	vector<int> query(int L,int R,int j){ //借口
		vector<int> p; get(L,R,j,1,n,p); return p;
	}
};

struct Query{
	int x,y,sign,id; //d(x,y)，符号为sign，对应逆序对为id
	bool operator<(const Query &p)const{
		return x<p.x;
	}
};

void solve()
{
	int n; rd(n); vector<int> a(n+1),pos(n+1);
	for(int i=1;i<=n;i++) rd(a[i]),pos[a[i]]=i;
	
	//获取所有逆序对
	Segtree T(n+1,pos); vector<array<int,2>> v;
	for(int j=1;j<=n;j++){
		if(a[j]==n) continue;
		vector<int> it=T.query(a[j]+1,n,j); //值域区间表示查询比a[j]大的数字
		for(int i:it) v.push_back({i,j});
	}
	ll sum=v.size(); //初始逆序对个数

	vector<Query> Q; Q.reserve(4*sum);
	for(int k=0;k<sum;k++){
		int i=v[k][0],j=v[k][1];
		Q.push_back({j-1,a[i]-1,+1,k});
		Q.push_back({i,a[i]-1,-1,k});
		Q.push_back({j-1,a[j],-1,k});
		Q.push_back({i,a[j],+1,k});
	}
	sort(Q.begin(),Q.end());
	
	BIT bit(n+1); int p=0; //按照横坐标扫描，树状数组维护
	vector<ll> m(sum+1);
	for(auto q:Q){
		while(p<q.x){ p++; bit.add(a[p],1); }
		m[q.id]+=q.sign*bit.sum(q.y);
	}
	ll maxn=0; for(ll i:m)maxn=max(maxn,i);
	printf("%lld\n",max(0LL,sum-(2*maxn+1)));
}
```
:::

## 优化 2

发现我们唯一能优化的就是枚举所有逆序对的部分。

还是从数形结合的角度，考虑每一对逆序对其实是限定了一块矩形区域。假设存在 $k<i$ 满足 $a_k>a_i$，那么用 $(k,a_k)$ 代替 $(i,a_i)$ 作为矩形的左上顶点显然能够包括更多的点数，对于右下顶点同理。

这其实是一个贪心思想，可得重要结论：选取矩形的左上顶点 $a_i$ 一定作为**前缀最大值**出现，右下顶点 $a_j$ 一定作为**后缀最小值**出现！

设前缀最大值、后缀最小值中构成有效逆序对数为 $P$，结合之前的所有优化思路，总时间复杂度为 $O(n\log n+P\log n)$。因为其依然依赖逆序对个数，在最坏情况下有效对数可以达到 $(\frac{n}{2})^2$ 对，仍然可能超时。

> 最坏构造：前一半放递增的大值、后一半放递增的小值，如设 $v=\frac{n}{2}$，$a=[v+1,v+2,\dots,1,2,\dots,v]$ 此时前缀最大值、后缀最小值各 $v$ 个，且任意一对都构成逆序对。

## 正解

可以感觉到上面的做法已经非常接近正解了。思考能否对前缀最大值和后缀最大值的选取再进行一些优化，即能否快速确定哪些点作为顶点是最优的？

判断一对顶点是否更优，本质是比较以这两点为顶点的矩形内包含的点数，优化核心在于快速统计各点带来的贡献：

- **正难则反**：转而考虑点 $(k,a_k)$ 会对哪些下标对 $(i,j)$ 产生贡献，合法条件为：$(i<k<j)$ 且 $a_i>a_k>a_j$；
- 观察可得：满足 $i<k,a_i>a_k$ 的 $i$ 对应前缀最大值序列上的一段区间，同理满足条件的 $j$ 对应后缀最小值序列上的一段区间；
- 由于每个 $k$ 的贡献在两个维度上都**对应一段范围区间**，因此考虑**构造矩形**做区间加法：把前缀最大值序列、后缀最小值序列分别作为平面两个坐标轴，每个合法组合等价于给一个矩形整体贡献 $1$，最终目标是求平面上的最大权值；
- 允许存在重复值时的减少量公式为 $1+2M+m_L+m_R$，完整贡献需要将每个点拆分为三类：
  - 对严格位于内部的矩形加 $2$；
  - 若 $a_k$ 与左侧某个前缀最大值相等，则对以该位置为左端点的一整行额外加 $1$；
  - 若 $a_k$ 与右侧某个后缀最小值相等，则对以该位置为右端点的一整列额外加 $1$；
  - 后两类等价于退化为单行、单列的矩形，同样可以在扫描线中用区间加实现，只是增量为 $1$。
- 在其中一维上跑扫描线，需要支持区间加、查询全局最大值，可用线段树维护；最终的减少量等于 $1$（对应 $i,j$ 自身的减少）加上全局最大值。

最后统计答案：

- 一般情况：原序列存在逆序对时，答案为 $inv-(1+mx)$；
- 特殊情况：$inv=0$（序列已经有序），此时必须执行一次交换：
  - 若序列存在重复元素：交换一对相等的相邻元素，逆序对不变，答案为 $0$；
  - 若无重复元素：只能交换相邻不同元素，产生一对逆序对，答案为 $1$。

该程序时间复杂度为 $O(n\log n)$，可以通过所有测试数据。

我们做到了！我们成功了！

:::success[参考实现]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

//---------值域树状数组---------
struct BIT{
	int n; vector<ll> t;
	BIT(int l):n(l),t(l+1){}
	void add(int i,ll d){ for(;i<=n;i+=i&(-i))t[i]+=d; }
	ll sum(int i){ ll res=0; for(;i>0;i-=i&(-i))res+=t[i]; return res; }
};

//-----------线段树-----------
struct Segtree{ //支持区间加、区间max
#define ls rt<<1
#define rs rt<<1|1
	int n; vector<ll> maxn,lazy;
	Segtree(int l){
		n=l; maxn.assign(4*n+5,0),lazy.assign(4*n+5,0);
	}
	void pushdown(int rt){
		if(!lazy[rt]) return;
		ll x=lazy[rt]; lazy[rt]=0;
		maxn[ls]+=x,lazy[ls]+=x; 
		maxn[rs]+=x,lazy[rs]+=x;
	}
	void modify(int L,int R,ll x,int l,int r,int rt=1){
		if(L<=l&&r<=R){
			maxn[rt]+=x,lazy[rt]+=x; return;
		}
		if(l==r) return;
		pushdown(rt);
		int mid=(l+r)>>1;
		if(L<=mid) modify(L,R,x,l,mid,ls);
		if(R>mid) modify(L,R,x,mid+1,r,rs);
		maxn[rt]=max(maxn[ls],maxn[rs]);
	}
	ll query(){
		return maxn[1]; //全局max
	}
};

struct Node{
	int c,l,r,d;
	bool operator<(const Node &p1)const{ return c<p1.c; } //按照扫描的维度升序
};

void solve()
{
	int n; cin>>n; vector<int> a(n+1),b(n+1);
	for(int i=1;i<=n;i++) cin>>b[i],a[i]=b[i];
	sort(b.begin()+1,b.end()); b.erase(unique(b.begin()+1,b.end()),b.end());
	for(int i=1;i<=n;i++) a[i]=lower_bound(b.begin()+1,b.end(),a[i])-b.begin(); //离散化
	int m=b.size();
	
	BIT b0(m+1); ll sum=0; //初始逆序对个数
	for(int i=n;i>=1;i--){
		sum+=b0.sum(a[i]-1); b0.add(a[i],1);
	}
	
	if(sum==0){
		cout<<(m<n?0:1); return; //特判，因为必须“恰好”交换一次
	}
	
	int L=0,maxn=0; vector<int> pre(n+1),vp(n+1); //前缀最大值
	for(int i=1;i<=n;i++){
		if(a[i]>maxn) maxn=a[i],pre[++L]=i,vp[L]=a[i];
	}
	int R=0,minn=m+5; vector<int> suf(n+1),vs(n+1); //后缀最小值
	for(int i=n;i>=1;i--){
		if(a[i]<minn) minn=a[i],suf[++R]=i,vs[R]=a[i];
	}
	reverse(suf.begin()+1,suf.begin()+R+1);
	reverse(vs.begin()+1,vs.begin()+R+1);
	
	vector<Node> v; v.reserve(2*n+3);
	for(int k=1;k<=n;k++){
		int x=a[k];
		//二分出(k,a[k])在网格上贡献矩形的范围
		int t0=upper_bound(vp.begin()+1,vp.begin()+L+1,x)-vp.begin();
		int t1=lower_bound(pre.begin()+1,pre.begin()+L+1,k)-pre.begin()-1;
		int u0=upper_bound(suf.begin()+1,suf.begin()+R+1,k)-suf.begin();
		int u1=lower_bound(vs.begin()+1,vs.begin()+R+1,x)-vs.begin()-1;
		bool f1=(t0<=t1),f2=(u0<=u1);
		if(f1&&f2){ //a[k]严格介于中间 a[i]>a[k]>a[j]，贡献2对
			v.push_back({u0,t0,t1,2});
			v.push_back({u1+1,t0,t1,-2});
		}
		if(f1){ //一端相等，贡献1对
			int u1x=u1+1;
			if(u1x<=R&&vs[u1x]==x&&suf[u1x]>k){
				v.push_back({u1x,t0,t1,1});
				v.push_back({u1x+1,t0,t1,-1});
			}
		}
		if(f2){
			int t0x=lower_bound(vp.begin()+1,vp.begin()+L+1,x)-vp.begin();
			if(t0x<=L&&vp[t0x]==x&&pre[t0x]<k){
				v.push_back({u0,t0x,t0x,1});
				v.push_back({u1+1,t0x,t0x,-1});
			}
		}
	}
	sort(v.begin(),v.end());
	
	Segtree T(L);
	ll mx=0; int cur=0;
	for(int c=1;c<=R;c++){
		while(cur<v.size()&&v[cur].c==c){ //将同一位置的都加完
			T.modify(v[cur].l,v[cur].r,v[cur].d,1,L);
			cur++; 
		}
		mx=max(mx,T.query());
	}
	cout<<max(0LL,sum-(mx+1));
}

signed main()
{
//	freopen("light.in","r",stdin);
//	freopen("light.out","w",stdout);
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	solve();
	return 0;
}
```
:::
