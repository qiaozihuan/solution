~这道题对于蒟蒻来说还是太难了~

我们首先可以把这道题拆成两部分：

- 找到每个地雷能被离它最近的左边地雷与右边地雷引爆的编号。
- 定义 $dp_i$ 表示在前 $i$ 个地雷中，让第 $i$ 个地雷不爆炸的方案数。然后转移即可。（光是这一步我就想了很久）

这两部分均可以以 $O(n^2)$ 的暴力时间复杂度写出来，应该可以得一部分分。现在考虑如何优化这两部分。

首先看第一部分。这个优化很好想，观察到其在套上单调栈后具有单调性。二分即可。将 $l$ 与 $r$ 分开处理。

然后看第二部分。发现这是一段区间进行转移。这玩意随便拿个数据结构维护即可。~因为树状数组码量小，所以我写的树状数组~。可以把它拆成前缀和形式相减。然后就是区间修改，区间求和了。
::::info[Code]{close}
```cpp
#define int long long
#define pb push_back
#define eb emplace_back
#define is insert
#define es erase
#define fir first
#define sec second
const int N=3e5+5;
const int INF=2.1e18;
const int mod=1e9+7;
int n,dp[N],vis[N],ans,tr[N];
vector<int>st1,st2;
struct node{
	int a,b,l,r;
}d[N];
struct W{
	int l,r;
}w[N];
vector<pair<int,int>>rec[N];
inline void init(){
	d[0].a=-INF;
	d[n+1].a=INF;
	d[0].l=d[n+1].l=-INF;
	d[0].r=d[n+1].r=INF;
	dp[0]=dp[n+1]=1;
	w[0].r=w[n+1].r=n+1; 
	w[n+1].l=1;
	rec[n].eb(n+1,1);
}
inline int lowbit(int x){
	return (x&-x);
}
inline void add(int x,int w){
	for(;x<=n+1;x+=lowbit(x)){
		tr[x]=(tr[x]+w+mod)%mod;
	}
}
inline int ask(int x){
	int res=0;
	for(;x;x-=lowbit(x)){
		res=(res+tr[x]+mod)%mod;
	}
	return res;
}
signed main(){
	n=read();
	init();
	for(int i=1;i<=n;i++){
		d[i].a=read(),d[i].b=read();
		d[i].l=d[i].a-d[i].b;
		d[i].r=d[i].a+d[i].b; 
	}
	st1.eb(0);
	for(int i=1;i<=n;i++){
		int l=0,r=st1.size()-1;
		while(l<=r){
			int mid=(l+r)>>1;
			if(d[st1[mid]].r>=d[i].a){
				l=mid+1; 
			}
			else{
				r=mid-1;
			}
		}
		if(st1[l-1]==0){
			w[i].l=1;
			dp[i]=1;
		}
		else{
			w[i].l=st1[l-1];
		}
		rec[max(0ll,w[i].l-1)].eb(i,-1);
		rec[max(0ll,i-1)].eb(i,1);
		while(st1.size()&&d[st1.back()].r<d[i].r){
			st1.pop_back();
		}
		st1.eb(i);
	}
	st2.eb(n+1);
	for(int i=n;i>=1;i--){
		int l=0,r=st2.size()-1;
		while(l<=r){
			int mid=(l+r)>>1;
			if(d[st2[mid]].l<=d[i].a){
				l=mid+1; 
			}
			else{
				r=mid-1;
			}
		}
		w[i].r=st2[l-1];
		while(st2.size()&&d[st2.back()].l>d[i].l){
			st2.pop_back();
		}
		st2.eb(i);
	}
	for(int i=1;i<=n+1;i++){
		add(w[i].r,dp[i]);
		for(auto it:rec[i]){
			dp[it.fir]=(dp[it.fir]+it.sec*((ask(n+1)-ask(it.fir-1)+mod)%mod)+mod)%mod;
		}
	}
	write(dp[n+1]);
	flush_out();
}
```
::::
