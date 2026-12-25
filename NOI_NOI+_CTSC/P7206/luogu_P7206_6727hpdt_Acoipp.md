## 题意

有一个 $n$ 个点的树，输上每个节点有一个字符，问最长的一条回文路径的长度。

$n \le 5 \times 10^4,ch_i \in \{a \sim z\}$。

## 分析

首先是输出最长的合法路径，因此我们想到了点分治。

并且根据回文串的单调性，我们分成奇数长度的回文串和偶数长度的回文串进行统计。

这里可以二分答案，问题转化为一个判定性的，我们接下来考虑判定一个长度为 $k$ 的回文串是否在树中出现。

首先考虑对于分治中心 $l$ 的答案如何计算。

如果一条路径为 $u \to l \to v$，并且这条路径长度为 $k$ 也是回文串，我们钦定 $\operatorname{dis}(u,l) > \operatorname{dis}(l,v)$，那么一定有一个在 $u \to l$ 上的点 $p$ 满足 $p \to l$ 是回文串，并且 $u \to p$ 构成的回文串等于 $v \to l$ 构成的回文串。

因为 $l$ 和长度 $k$ 都是固定的，所以当我们知道了 $\operatorname{dis}(u,l)$ 之后，$p$ 的位置就可以算出来。

按照点分治的经典套路，我们用一个 `map` 存下来所有 $v \to l$ 构成的字符串的哈希值，在遍历另一棵子树的时候首先判断 $p \to l$ 构成的字符串是不是回文串（这个可以通过简单的正反哈希得到），然后再判断 $u \to p$ 字符串的哈希值是否曾经出现过，如果出现过，则 $k$ 是一个答案，否则继续点分治即可。

时间复杂度是 $O(n \log^3 n)$。

## 优化

这个时间复杂度在洛谷和 LOJ 上均可通过，我们有没有更加优秀的方式呢？

1. `map` 可以换成手写哈希表。
2. 如果当前 $l$ 为分治中心的连通块的直径小于 $k$，肯定不存在答案。
3. 如果找到了答案直接返回即可。

这样的话时间复杂度就是 $O(n \log^2 n)$，并且常数也不大了。

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mod 1000000007
#define base 13331
#define N 100005
using namespace std;
mt19937 rnd(time(0));
vector<int> now;
int n,m,k,i,x,y,z,la[N],ne[N<<1],to[N<<1],dep[N],tot,col[N],siz[N],tim,ans,l,r,mid,depth,hass,sta[N],top,vis[N],du[N],ps[N],iddd[N],a[N],maxlen,dp[N];
ll p[N],has[N];
char s[N];
struct hsh_table{
	int val[2000005],ne[2000005],head[2000005],tot=0;
	void clear(){
		for(int i=1;i<=tot;i++) head[val[i]%1999997]=0,ne[i]=0;
		tot=0;
	}
	void insert(int x){
		int p = x%1999997;
		tot++,ne[tot] = head[p],head[p] = tot,val[tot] = x;
	}	
	bool found(int x){
		int p = x%1999997;
		for(int i=head[p];i;i=ne[i]) if(val[i]==x) return 1;
		return 0;
	}
}lenth,lenth2;
inline void merge(int x,int y){tot++,ne[tot]=la[x],la[x]=tot,to[tot]=y;}
void found(int x,int fa,int &pos,int &now,int all){
	int cut = 0;
	siz[x] = 1,dp[x] = 1;
	for(int i=la[x];i;i=ne[i]){
		if(to[i]==fa||col[to[i]]!=col[x]) continue;
		found(to[i],x,pos,now,all);
		siz[x] += siz[to[i]];
		maxlen = max(maxlen,dp[x]+dp[to[i]]),dp[x] = max(dp[x],dp[to[i]]+1);
		cut = max(cut,siz[to[i]]);
	}
	maxlen = max(maxlen,dp[x]);
	cut = max(cut,all-siz[x]);
	if(cut<now) now=cut,pos=x;
}
void solve(int x,int fa,ll s1,ll s2,ll s3){
	has[x] = s1,sta[++top] = x;
//	if(depth==5&&x==6) cout<<s1<<" "<<s2<<endl;
	if(s1==s2) vis[x]=1;
	if(dep[x]+1==depth&&vis[x]) hass=1;   //son to root
	
	if(lenth.found(s3)) hass=1;
	int len = depth-(dep[x]+1);
//	if(depth==5) cout<<"? "<<x<<" "<<len<<" "<<top<<endl;
	if(dep[x]+1-len>=1&&vis[sta[dep[x]+1-len]]){
		if(lenth2.found(((has[x]-has[sta[dep[x]+1-len]]*p[len])%mod+mod)%mod)) hass=1;
	}
	if(len<0){
		top--;
		return ;
	}
	for(int i=la[x];i;i=ne[i]){
		if(to[i]==fa||col[x]!=col[to[i]]) continue;
		dep[to[i]] = dep[x]+1;
		solve(to[i],x,(s1*base+a[to[i]])%mod,(s2+a[to[i]]*p[dep[to[i]]])%mod,(s3*base+a[to[i]])%mod);
	}
	top--;
}
void solve2(int x,int fa,ll s1,ll s2,ll s3){
	sta[++top] = x,has[x] = s1,lenth2.insert(s3);
	int len = depth-(dep[x]+1);
	if(len<0){
		top--;
		return ;
	}
	if(dep[x]+1-len>=1&&vis[sta[dep[x]+1-len]]) lenth.insert(((has[x]-has[sta[dep[x]+1-len]]*p[len])%mod+mod)%mod);
	for(int i=la[x];i;i=ne[i]){
		if(to[i]==fa||col[x]!=col[to[i]]) continue;
		solve2(to[i],x,(s1*base+a[to[i]])%mod,(s2+a[to[i]]*p[dep[to[i]]])%mod,(s3*base+a[to[i]])%mod);
	}
	top--;
}
void solve3(int x,int fa,int tim){
	vis[x] = 0;
	for(int i=la[x];i;i=ne[i]){
		if(to[i]==fa||col[x]!=col[to[i]]) continue;
		solve3(to[i],x,tim);
	}
	col[x] = tim;
}
void dfs(int x,int all){
	int pos = -1,now = INT_MAX;
	maxlen = 1;
	found(x,-1,pos,now,all);
//	cout<<pos<<" "<<maxlen<<endl;
	if(maxlen<depth) return ;
//	cout<<"! "<<pos<<endl;
//	cout<<depth<<endl;
//	if(depth==5) cout<<"! "<<pos<<endl;
	sta[++top] = pos,vis[pos] = 1,has[pos] = a[pos],dep[pos] = 0;
	for(int i=la[pos];i;i=ne[i]){
		if(col[to[i]]!=col[pos]) continue;
		dep[to[i]]=1,solve(to[i],pos,(a[pos]*base+a[to[i]])%mod,(a[to[i]]*base+a[pos])%mod,a[to[i]]);
		solve2(to[i],pos,(a[pos]*base+a[to[i]])%mod,(a[to[i]]*base+a[pos])%mod,a[to[i]]);
		if(hass) break; 
	}
	top--,lenth.clear(),lenth2.clear();
	if(hass) return ;
	for(int i=la[pos];i;i=ne[i]){
		if(col[to[i]]!=col[pos]) continue;
		solve3(to[i],pos,++tim);
		dfs(to[i],siz[to[i]]);
	}
}
inline bool check(int x){
	if(x==0||x==1) return 1;
	if(x>n) return 0;
	for(int i=1;i<=n;i++) sta[i]=0,dep[i]=0,dep[i]=0,has[i]=0,vis[i]=0,col[i]=0;
	tim=0,depth=x,hass=0;
	dfs(1,n);
	return hass;
}
void dfss(int x,int fa){
	dp[x] = 1;
	for(int i=la[x];i;i=ne[i]){
		if(to[i]==fa) continue;
		dfss(to[i],x);
		maxlen = max(maxlen,dp[to[i]]+dp[x]);
		dp[x] = max(dp[x],dp[to[i]]+1);
	}
	maxlen = max(maxlen,dp[x]);
}
signed main(){
//	freopen("1.in","r",stdin);
	scanf("%d%s",&n,s+1);
	p[0]=1;
	for(i=1;i<=n;i++) p[i]=p[i-1]*base%mod;
	for(i=1;i<n;i++) scanf("%d%d",&x,&y),merge(x,y),merge(y,x),du[x]++,du[y]++;
	if(du[1]==1&&du[n]==1){
		for(i=2;i<n;i++){
			if(du[i]!=2) break;
		}
		if(i==n){
			a[++m]='#';
			for(i=1;i<=n;i++) a[++m]='*',a[++m]=s[i];
			a[++m]='*',a[++m]='$';
			for(i=1,l=0,r=0;i<=m;i++){
				if(i<=r) ps[i]=min(ps[2*l-i],r-i+1);
				while(i>ps[i]&&i+ps[i]<=m&&a[i-ps[i]]==a[i+ps[i]]) ps[i]++;
				if(i+ps[i]-1>=r) l=i,r=i+ps[i]-1;
				ans=max(ans,ps[i]-1);
			}
			cout<<ans<<endl;
			return 0;
		}
	}
	for(i=1;i<=10000;i++) iddd[i]=i;
	random_shuffle(iddd+1,iddd+10001);
	for(i=1;i<=n;i++) a[i]=iddd[s[i]];
	dfss(1,-1);
	int maxlens = maxlen;
	l=1,r=maxlen/2+1;
	while(l<r){
		mid=(l+r+1)/2;
//		cout<<l<<" "<<r<<" "<<mid*2-1<<" "<<check(mid*2-1)<<endl;
		if(check(mid*2-1)) l=mid;
		else r=mid-1;
	}
	ans=max(ans,l*2-1);
	if(!check(l*2)){
		cout<<ans<<endl;
		return 0;
	}
	r=maxlens/2;
	while(l<r){
		mid=(l+r+1)/2;
		if(check(mid*2)) l=mid;
		else r=mid-1;	
	}
	ans=max(ans,l*2);
	cout<<ans<<endl;
	return 0;
}
```
