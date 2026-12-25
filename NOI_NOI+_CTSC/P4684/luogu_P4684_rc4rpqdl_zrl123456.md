:::::success[Hint 1]
考虑每条鱼能够吃到的鱼的范围，考虑让每种情况只在最后一次出现的时候统计，考察这样的充要条件。
:::::
:::::success[Hint 2]
考虑使用线段树维护这个过程。
:::::
#### 对应 Hint 1：
每条鱼能够吃掉所有长度不超过自身长度一半的鱼，那么我们考虑按照自身长度排序，接下来我们考虑让每种情况只在最后一次出现的时候统计，我们考虑需要满足什么条件。

我们首先容易观察到，我们对于某种颜色，我们最后一个元素可以选择出来的集合一定是比前面的元素多的，那么每种颜色我们只考虑最后一个即可。

同时我们发现，即使是不同的颜色，那么后面元素的集合也几乎是比前面的不劣的，那么有哪些限制导致不是完全不劣呢？

一共有两个限制：
- 后面的元素结尾的集合会强制包含这个元素，前面的元素的极大的集合可能没有这个元素。
- 前面的集合结尾的集合会强制包含这个元素，后面的元素的极大的集合可能没有这个元素。

为方便我们将这些颜色按照每个颜色出现的最后一个位置升序排序并进行重编号，那么一种颜色 $i$ 结尾的一个子集 $S$ 要满足条件，当且仅当以下条件之一成立：
- $\max_{x\in S}x=i$，容易发现这样就不会有更往后的元素包含它了。
- $S$ 包含了所有的 $i$ 并且从 $i$ 到 $S$ 的最大值的所有颜色的最后一个元素都不可能再包含除了「除结尾元素外的 $S$」外的其它任意颜色为 $i$ 的元素。

那么接下来我们考虑怎么对满足这样条件的集合计数。
#### 对应 Hint 2：
我们枚举一种颜色 $i$，容易通过双指针找到长度不超过「颜色 $i$ 的最后一个元素的长度」的一半的元素集合，设最后一个元素为 $j$，然后我们考虑刻画两种情况的方案数。

对于第一种情况是非常简单的，我们在双指针的过程中也可以维护出任意一种颜色 $c$ 在这个前缀中出现的次数 $cnt_c$，那么我们可以直接得到方案数为：
$$cnt_i\prod_{p=1}^{i-1}(cnt_p+1)$$
对于第二种情况也不难，设 $nxt$ 为 $j$ 后面一个和其颜色相同的元素，我们考虑通过二分找到最后一个满足不会取到 $nxt$ 的最后一个颜色 $p$，然后我们可以得到答案为：
$$\left(\prod_{l=1}^{i-1}(cnt_l+1)\right)\left(\prod_{l=i+1}^p(cnt_l+1)\right)$$
使用线段树维护即可，可能空间有点卡常。

这样我们就做完了这道题。  
时间复杂度为 $\Theta(n\log n)$，空间复杂度为 $\Theta(n)$。  

:::::success[code]
```cpp
#include<bits/stdc++.h>
#define inl inline
//#define int long long
#define lll __int128
#define fst ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define rep(i,x,y) for(int i=x;i<=(y);++i) 
#define per(i,x,y) for(int i=x;i>=(y);--i)
#define rpr(i,x,y,z) for(int i=x;i<=(y);i+=z)
#define epe(i,x,y,z) for(int i=x;i>=(y);i-=z)
#define repe(i,x,y) for(i=x;i<=(y);++i) 
#define endl '\n'
#define INF 1e18
#define pb push_back
#define pob pop_back
#define pf push_front
#define pof pop_front 
#define fi first
#define se second
#define lcm(x,y) x/__gcd(x,y)*y
#define ull unsigned long long
#define prr make_pair
#define pii pair<int,int> 
#define gt(s) getline(cin,s)
#define at(x,y) for(const auto &x:y)
#define ff fflush(stdout)
#define mt(x,y) memset(x,y,sizeof(x))
#define idg isdigit
#define fp(s) string ssss=s;freopen((ssss+".in").c_str(),"r",stdin);freopen((ssss+\
".out").c_str(),"w",stdout);
#define sstr stringstream 
#define all(x) x.begin(),x.end()
#define mcy(a,b) memcpy(a,b,sizeof(b))
#define ui unsigned
#define si signed
#define eb emplace_back
#define pff(x) ((x)*(x))
#define eush emplace
#define double long double
#define pdi pair<double,int>
#ifdef __unix__
#define gc getchar_unlocked
#else
#define gc _getchar_nolock
#endif
#ifdef __unix__
#define pc putchar_unlocked
#else
#define pc _putchar_nolock
#endif
using namespace std;
const int N=5e5+5;
struct node{
	int len,col;
	inl node(){
		len=col=0;
	} 
	inl node(int len,int col):len(len),col(col){}
}a[N]; 
struct pr{
	int mx,id;
	inl pr(){
		mx=id=0;
	}
	inl pr(int mx,int id):mx(mx),id(id){}
}b[N];
int MOD,idx[N],cnt[N],pl[N],lst[N],head[N],nxt[N];
struct segts{
	struct node{
		int l,r,tim;
		inl node(){
			l=r=tim=0;
		}
		inl node(int l,int r,int tim):l(l),r(r),tim(tim){}
	}t[N<<2];
	inl void pushup(int x){
		t[x].tim=t[x<<1].tim*t[x<<1|1].tim%MOD;
	}
	inl void build(int x,int l,int r){
		t[x].l=l;
		t[x].r=r;
		if(l==r){
			t[x].tim=(cnt[l]+1)%MOD;
			return;
		}
		int mid=l+r>>1;
		build(x<<1,l,mid);
		build(x<<1|1,mid+1,r);
		pushup(x);
	}
	inl void update(int x,int pos,int k){
		if(t[x].l==t[x].r){
			t[x].tim=k%MOD;
			return;
		}
		int mid=t[x].l+t[x].r>>1;
		if(pos<=mid) update(x<<1,pos,k);
		else update(x<<1|1,pos,k);
		pushup(x);
	}
	inl int query(int x,int l,int r){
		if(l>r) return 1;
		if(l<=t[x].l&&t[x].r<=r) return t[x].tim;
		int mid=t[x].l+t[x].r>>1,ans=1;
		if(l<=mid) (ans*=query(x<<1,l,r))%=MOD;
		if(r>mid) (ans*=query(x<<1|1,l,r))%=MOD;
		return ans;
	} 
}sgt;
inl int lower(int l,int r,int k){
	int ans=-1;
	while(l<=r){
		int mid=l+r>>1;
		if(pl[mid]<k){
			ans=mid;
			l=mid+1;
		}else r=mid-1;
	}
	return ans;
}
si main(){
	fst;
	int n,k,j,ans=0;
	cin>>n>>k>>MOD;
	j=n;
	rep(i,1,n) cin>>a[i].len>>a[i].col;
	sort(a+1,a+n+1,[&](node x,node y){
		return x.len<y.len;
	});
	rep(i,1,n) b[a[i].col].mx=max(b[a[i].col].mx,i);
	rep(i,1,k) b[i].id=i;
	sort(b+1,b+k+1,[&](pr x,pr y){
		return x.mx<y.mx;
	});
	rep(i,1,k) idx[b[i].id]=i;
	rep(i,1,n) a[i].col=idx[a[i].col];
	rep(i,1,n) ++cnt[a[i].col];
	rep(i,1,n){
		lst[i]=head[a[i].col];
		nxt[head[a[i].col]]=i;
		head[a[i].col]=i;
	}
	sgt.build(1,1,k);
	per(i,k,1){
		while(j>=1&&a[j].len<<1>a[b[i].mx].len){
			--cnt[a[j].col];
			sgt.update(1,a[j].col,cnt[a[j].col]+1);
			--j;
		}
		pl[i]=j;
		(ans+=sgt.query(1,1,i-1)*(cnt[i]%MOD))%=MOD;
//		rep(j,1,k) cout<<cnt[j]<<' ';
//		cout<<endl;
//		cout<<i<<' '<<ans<<endl; 
		int x=head[i];
		while(x){
			if(lst[x]<=j) break; 
			x=lst[x]; 
		}
		int id=lower(i,k,x);
		(ans+=sgt.query(1,1,i-1)*sgt.query(1,i+1,id))%=MOD;
//		cout<<i<<' '<<ans<<endl;
	}
	cout<<ans<<endl;
	return 0;
} 
```
:::::
