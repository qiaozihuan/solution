### 前言

非常牛的题目啊，大战了 2h 勉强战胜了。思路貌似和其他题解不太一样。

前置知识：扫 $r$ 实时维护 $p_l=\max_{[l,r]}-\min_{[l,r]}$ 的做法（[P8600 [蓝桥杯 2013 省 B] 连号区间数](https://www.luogu.com.cn/problem/P8600)），极小 $\operatorname{mex}$ 区间（[可以见这个博客，非广告](https://www.cnblogs.com/gsc0618china/p/19211980)）。

### 思路

题目要求数区间 $[l,r]$ 满足 $\operatorname{mex}_{[l,r]}+\min_{[l,r]}+k\ge \max_{[l,r]}$。

根据经典笑话，我们想到 $\operatorname{mex}_{[l,r]}\times \min_{[l,r]}=0$，于是我们对 $\operatorname{mex}_{[l,r]}=0$ 和 $\min_{[l,r]}=0$ 分类讨论。

### $\operatorname{mex}_{[l,r]}=0$

移项，条件变为 $\max_{[l,r]}-\min_{[l,r]}\le k$，使用前置知识的方法扫 $r$ 维护 $p_l=\max_{[l,r]}-\min_{[l,r]}$，那么我们只需要数多少个 $l$ 满足 $\operatorname{mex}_{[l,r]}=0$ 且 $p_l\le k$。

对于前者，其等价于区间 $[l,r]$ 内没有 $0$，也就是对 $l$ 的上界做了限制；对于后者，观察到 $p_l$ 是单调不增的，线段树二分即可。

这一部分可以在 $O(n\log n)$ 的复杂度内解决。

### $\min_{[l,r]}=0$

可惜的是 $\max_{[l,r]}-\operatorname{mex}_{[l,r]}$ 没有单调性，不能套用上面的方法了。

移项，条件变为 $\max_{[l,r]}\le \operatorname{mex}_{[l,r]}+k$。考虑将用极小 $\operatorname{mex}$ 区间算出的 $\operatorname{mex}$ 矩阵按 $\operatorname{mex}$ 的值从小到大排序， 然后遍历每个矩阵，那么 $\max_{[l,r]}$ 的上界限制越来越松，每个数会从不能包含在区间中变成能包含在区间中。

但是你并不能直接对于每个矩阵算里面合法的区间个数，因为这些矩阵并不是两两无交的，会算重。

**考虑将这些矩阵按极长 $\operatorname{mex}$ 区间分类，极长 $\operatorname{mex}$ 区间相同的区间分为一组，那么对于 $\operatorname{mex}$ 相同的若干个组，组的矩阵并是两两无交的。**

于是在按 $\operatorname{mex}$ 值排序的前提下，我们枚举每个组，考虑**有多少个合法区间被这个组的极长区间完全包含**，那么问题转化为：

多次询问修改，修改将 $b_i$ 从 $0$ 修改成 $1$（表示位置 $i$ 从不可用到可用），询问给出一个大区间 $[L,R]$ 和若干个小区间 $[l_1,r_1],[l_2,r_2],\dots,[l_p,r_p]$，满足 $l_1<l_2<\dots<l_p,r_1<r_2<\dots<r_p$，$l\le L_1\le r_p\le R$。

求有多少个区间 $[pl,pr]$，满足：

- 被大区间 $[L,R]$ 包含

- 至少包含一个小区间 $[l_i,r_i]$

- $\forall i\in[pl,pr],b_i=1$

修改次数与 $\sum p$ 在 $O(n)$ 级别。

上面的大区间对应一个组的极长区间，小区间对应一个组的若干极短区间。

做法的话，考虑**分 $p$ 组枚举所有可能的合法区间左端点。**

具体地，定义 $l_0=L-1$，对于 $\forall i\in[1,p]$，考虑 $pl\in [l_{i-1}+1,l_i]$ 内的合法区间个数。可以发现这样枚举是不重不漏的。

此时，如果你想要满足前两个条件，唯一的限制就是 $pr\in[r_i,R]$，因为如果合法，你一定包含了第 $i$ 个小区间 $[l_i,r_i]$。

然后只剩下第三个条件的约束了，即我们要求有多少对 $pl\in [l_{i-1}+1,l_i],pr\in[r_i,R]$ 满足 $\forall i\in[pl,pr],b_i=1$。

这个就很简单了，如果 $b_{[l_i,r_i]}$ 中存在 $0$ 那肯定无解，否则去找 $pl$ 取值范围中最后一个 $0$，$pr$ 取值范围中第一个 $0$，让他们的取值范围不要包含这两个 $0$ 即可，然后就可以把他们的取值范围大小乘起来计入答案了。

实现上使用线段树维护 $b$ 即可，同样可以在 $O(n\log n)$ 的复杂度内解决。

---

将两种做法结合即可得到正解，时间复杂度 $O(n\log n)$，空间复杂度 $O(n)$。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using ull=unsigned long long;
using pii=pair<int,int>;
#define fi first
#define se second
#define mp make_pair
#define debug1(x) cerr<<(#x)<<"="<<(x)<<" "
#define debug2(x) cerr<<(#x)<<"="<<(x)<<"\n"
template<class T>
inline void operator += (vector<T>&a,const T &b){a.emplace_back(b);}
int n,k;
struct sgmnode{
	//左边 1 个数，右边 1 个数，是否全 1，权值
	int ls,rs;
	bool all;
	ll val;
};
inline ll calc(const int &x){return 1ll*x*(x+1)/2;}
inline sgmnode operator + (const sgmnode &a,const sgmnode &b){
	return {a.ls+(a.all?b.ls:0),b.rs+(b.all?a.rs:0),a.all and b.all,a.val+b.val-calc(a.rs)-calc(b.ls)+calc(a.rs+b.ls)};
}
namespace exstd{
	constexpr int maxs=2e6+10;
	struct sgmtree{
		//线段树，需要支持 (区间加，区间 min，区间找第一个 <p 的位置)
		#define ls(id) ((id)<<1)
		#define rs(id) (((id)<<1)|1)
		#define inr(l,r,cl,cr) ((cl)<=(l) and (r)<=(cr))
		int w[maxs],tag[maxs];
		void clear(int len){
			memset(w,0,sizeof(w[0])*len*4);
			memset(tag,0,sizeof(tag[0])*len*4);
		}
		void pushup(int id){
			w[id]=min(w[ls(id)],w[rs(id)]);
		}
		void maketag(int id,int pos){
			w[id]+=pos;tag[id]+=pos;
		}
		void pushdown(int id){
			if(tag[id]){
				maketag(ls(id),tag[id]);
				maketag(rs(id),tag[id]);
				tag[id]=0;
			}
		}
		void update(int id,int l,int r,int cl,int cr,int pos){
			if(inr(l,r,cl,cr)){
				maketag(id,pos);
				return;
			}
			pushdown(id);
			int mid=(l+r)>>1;
			if(cl<=mid)update(ls(id),l,mid,cl,cr,pos);
			if(cr>mid)update(rs(id),mid+1,r,cl,cr,pos);
			pushup(id);
		}
		int check(int id,int l,int r,int cl,int cr){
			if(inr(l,r,cl,cr))return w[id];
			pushdown(id);
			int mid=(l+r)>>1;
			if(cr<=mid)return check(ls(id),l,mid,cl,cr);
			if(cl>mid)return check(rs(id),mid+1,r,cl,cr);
			return min(check(ls(id),l,mid,cl,cr),check(rs(id),mid+1,r,cl,cr));
		}
		int find1(int id,int l,int r,int cl,int cr,int p){
			//在 [l,r] 中找第一个 <p 的位置，查找范围是 [cl,cr]
			if(r<cl or cr<l or w[id]>=p)return -1;
			if(l==r)return l;
			pushdown(id);
			int mid=(l+r)>>1,ans=find1(ls(id),l,mid,cl,cr,p);
			if(ans!=-1)return ans;
			return find1(rs(id),mid+1,r,cl,cr,p);
		}
		int find2(int id,int l,int r,int cl,int cr,int p){
			//在 [l,r] 中找最后一个 <p 的位置，查找范围是 [cl,cr]
			if(r<cl or cr<l or w[id]>=p)return -1;
			if(l==r)return l;
			pushdown(id);
			int mid=(l+r)>>1,ans=find2(rs(id),mid+1,r,cl,cr,p);
			if(ans!=-1)return ans;
			return find2(ls(id),l,mid,cl,cr,p);
		}
	};
}
namespace ARIS2_0{
	constexpr int maxn=1e6+10;
	int a[maxn],zero[maxn];
	struct node{int l1,r1,l2,r2,val;}p[maxn];
	int tot=0,lst[maxn];
	exstd::sgmtree t;
	vector<int>v[maxn];
	ll ans=0;
	int sta1[maxn],sta2[maxn],tot1=0,tot2=0;
	void solveMAXMIN(){
		t.clear(n);
		for(int i=1;i<=n;i++){
			//sta1 维护 MAX，sta2 维护 MIN
			while(tot1 and a[sta1[tot1]]<=a[i]){
				int l=(tot1-1)?sta1[tot1-1]+1:1;
				//[l,sta1[tot1]]
				t.update(1,1,n,l,sta1[tot1],a[i]-a[sta1[tot1]]);
				tot1--;
			}
			sta1[++tot1]=i;
			while(tot2 and a[sta2[tot2]]>=a[i]){
				int l=(tot2-1)?sta2[tot2-1]+1:1;
				//[l,sta2[tot2]]
				t.update(1,1,n,l,sta2[tot2],a[sta2[tot2]]-a[i]);
				tot2--;
			}
			sta2[++tot2]=i;
			int l=zero[i]+1;
			if(l>i)continue;
			int idx=t.find1(1,1,n,l,i,k+1);
			if(idx!=-1)ans+=i-idx+1;
		}
	}
	//启用是 1，禁用是 0
	int pos[maxn];
	void solveMAXMEX(){
		//MAX<=MEX+k
		//MEX 从小到大，MAX 禁用到启用
		t.clear(n);
		for(int i=1;i<=n;i++)pos[i]=i;
		sort(pos+1,pos+n+1,[](int pa,int pb){return a[pa]<a[pb];});
		sort(p+1,p+tot+1,[](node pa,node pb){
			return pa.val==pb.val?(pa.l2==pb.l2?(pa.r2==pb.r2?(pa.l1<pb.l1):(pa.r2<pb.r2)):pa.l2<pb.l2):(pa.val<pb.val);
		});
		int z=1,l=1;
		while(l<=tot){
			int r=l;
			while(r<tot and p[l].l2==p[r+1].l2 and p[l].r2==p[r+1].r2)r++;
			//[l,r] 这些矩阵的极大区间是一样的
			while(z<=n and a[pos[z]]<=p[l].val+k){
				t.update(1,1,n,pos[z],pos[z],1);
				z++;
			}
			int posl=p[l].l2;
			for(int i=l;i<=r;i++){
				int posr=p[i].l1;
				//考虑以 [posl,posr] 为左端点的情况，此时右端点要 >=p[i].r1
				int idx=t.find2(1,1,n,posl,posr,1);
				if(idx!=-1)posl=idx+1;
				if(t.find2(1,1,n,posr,p[i].r1,1)==-1){
					//此时去看最大的合法右端点
					idx=t.find1(1,1,n,p[i].r1,p[l].r2,1);
					if(idx==-1)idx=p[l].r2;
					else idx--;
					//[[posl,posr],[p[i].r1,idx]]
					ans+=1ll*(posr-posl+1)*(idx-p[i].r1+1);
				}
				posl=posr+1;
			}
			l=r+1;
		}
	}
	void solve(){
		cin>>n>>k;
		for(int i=1;i<=n;i++){
			cin>>a[i];v[a[i]]+=i;
			if(!a[i])zero[i]=i;
		}
		for(int i=2;i<=n;i++){
			if(!zero[i])zero[i]=zero[i-1];
		}
		//预处理 MEX 矩阵
		for(int r=1;r<=n;r++){
			int lmt=lst[a[r]];
			t.update(1,0,n,a[r],a[r],r-lst[a[r]]);
			lst[a[r]]=r;
			int l=t.check(1,0,n,0,a[r]);
			while(l>lmt){
				int val=t.find1(1,0,n,0,n,l);
				p[++tot]=node{l,r,0,0,val};
				l=t.check(1,0,n,0,val);
			}
		}
		for(int i=1;i<=tot;i++){
			auto it=lower_bound(v[p[i].val].begin(),v[p[i].val].end(),p[i].l1);
			p[i].l2=(it==v[p[i].val].begin()?1:(*(--it))+1);
			it=upper_bound(v[p[i].val].begin(),v[p[i].val].end(),p[i].r1);
			p[i].r2=(it==v[p[i].val].end()?n:(*it)-1);
		}
		solveMAXMIN();
		solveMAXMEX();
		cout<<ans<<"\n";
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T=1;
	while(T--)ARIS2_0::solve();
	return 0;
}
/*
g++ -std=c++14 -Wall -Wextra -Wshadow -Wconversion
MEX+MIN+k>=MAX
这啥阴啊。
首先我们有 MEX * MIN = 0。
if MEX = 0 -> MIN+k>=MAX , 维护 MAX-MIN 然后求 <=k 的数字个数，然后咋做啊。
哦哦 MAX-MIN 是有单调性的，我说我是 bbt。
if MIN = 0 -> MEX+k>=MAX，也就是 MAX<=MEX+k。
枚举 MEX=i，求 MEX=i 的矩阵并内满足 MAX<=MEX+k 的有多少个？
这个好像有点前途。
相当于，一些数字被禁用了。
事实上需要从极大区间的角度考虑。
你是要统计这样的区间的个数：
被区间 x 完全包含
包含区间 y1,y2,...,yp 中的任意一个
且不能包含 0 的位置
要求 O(p\log) 地统计
考虑到这 p 个区间左右端点均单调升
哦哦对于每个左端点统计最小合法右端点！
反正就是，这样那样弄一下，应该差不多的
*/
```
