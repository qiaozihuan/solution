## 题意：

> 给定 $n$ 条边，$m$ 个点的无向图，每次询问如果删掉编号为 $l \sim r$ 的边，剩下的图是否含有奇环。

## 分析

若设 $f_r$ 表示当右端点为 $r$，左端点最小为 $f_r$ 能够保证删掉 $f_r \sim r$ 的边后剩下的图含有奇环。

则若询问是 $l,r$，当且仅当 $l \ge f_r$ 含有奇环，否则没有奇环。

注意到若 $i<j$，则 $f_i \le f_j$。

证明：

> 如果 $i<j$，那么从 $i$ 扫到 $j$ 的过程中，右边的 边肯定是越来越少，那么肯定左边的边至少要达到 $f_i$ 才能满足以上条件。

然后这就是一个决策单调性转移。

如果用双指针的话，需要用 LCT 来动态维护二分图，但是我这里用的是分治处理决策单调性的转移，所以可以用带撤销的并查集。

并查集判定二分图的技巧可以左转 [[NOIP2010 提高组] 关押罪犯](https://www.luogu.com.cn/problem/P1525) 学习。

然后注意一个细节（不限于本题）：

当下述变量中 $t$ 可以为 $0$，那么请不要这么写：

```cpp
while(t--) solve();
```

应该改成：

```cpp
while(t>0) t--,solve();

//或for(int i=1;i<=t;i++) solve();
```

如果按第一种写法，$t$ 就会减成 $-1$，影响后面的循环处理。

**还有一点，如果没有一个 $l \le f_r$ 使得满足上述条件，那么 $f_r$ 的值应该比 $r$ 设置得要大，否则可能会 Wrong Answer 几个测试点。**

## 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 500005
using namespace std;
struct node{ll x,y,p,c;};
ll n,m,q,x[N],y[N],dp[N],i,fath[N],dep[N],now,cnt,s,t;
ll gf(ll x){return x==fath[x]?x:gf(fath[x]);}
stack<node> sta;
inline void merge_extra(ll f1,ll f2,ll c){
	node temp = (node){0,0,0,0};
	cnt += c;
	if(f1==f2){
		temp.p = -1;
		temp.c = c;
		sta.push(temp);
		return ;
	}
	if(dep[f1]<dep[f2]) temp.x=f1,temp.y=f2,temp.p=0,fath[f1]=f2,temp.c=c,sta.push(temp);
	else if(dep[f1]>dep[f2]) temp.x=f2,temp.y=f1,temp.p=0,fath[f2]=f1,temp.c=c,sta.push(temp);
	else temp.x=f1,temp.y=f2,temp.p=1,fath[f1]=f2,dep[f2]++,temp.c=c,sta.push(temp);
}
inline void merge(ll x,ll y){
	ll c = 0;
	if(gf(x)==gf(y)||gf(x+n)==gf(y+n)) c=1;
	ll f1 = gf(x),f2 = gf(y+n);
	merge_extra(f1,f2,c);
	f1 = gf(x+n),f2 = gf(y);
	merge_extra(f1,f2,c);
}
inline void pop(){
	node temp = sta.top();
	sta.pop();
	cnt -= temp.c;
	if(temp.p==-1) return ;
	fath[temp.x] = temp.x,dep[temp.y] -= temp.p;
}
void solve(ll l,ll r,ll s,ll t,ll now){
	if(l>r||s>t) return ;
	ll mid = (l+r)/2,ans = mid+1,t1 = 0,t2 = 0,t3 = now,ttt = min(t,mid);
	while(now>mid+1){
		now--;
		merge(x[now],y[now]);
		t1++;
	}
	for(ll i=s;i<=ttt;i++){
		if(cnt){
			ans = i;
			break;
		}
		merge(x[i],y[i]);
		t2++;
	}
	dp[mid] = ans;
	while(t2>0) t2--,pop(),pop();
	solve(l,mid-1,s,ans,now);
	while(t1>0) t1--,pop(),pop();
	for(ll i=s;i<ans;i++){
		merge(x[i],y[i]);
		t2++;
	}
	solve(mid+1,r,ans,t,t3);
	while(t2>0) t2--,pop(),pop();
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>m>>q;
	for(i=1;i<=2*n;i++) fath[i]=i,dep[i]=1;
	for(i=1;i<=m;i++) cin>>x[i]>>y[i];
	solve(1,m,1,m,m+1);
	while(q--){
		cin>>s>>t;
		if(s>=dp[t]) cout<<"YES\n";
		else cout<<"NO\n";
	}
	return 0;
}
```

## 复杂度

时间复杂度为严格 $O(n \log^2 n)$，而且常数很小（可撤销并查集还有一个 $\log$）；空间复杂度为 $O(n)$；代码复杂度也很低，2kb 左右就可以搞定。
