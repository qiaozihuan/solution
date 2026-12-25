题意已经够简洁了不再赘述。

思路：一个炸弹被引爆会向左右扩散引爆更多炸弹，状态难以确定。考虑令 $dp_i$ 为仅考虑前 $i$ 个炸弹，且钦定第 $i$ 个炸弹不被引爆。这保证了 $i$ 后面炸弹的状态不收到影响，避免了后效性。

那么统计答案可以在最右端加一个炸弹 $n+1$，坐标和半径均为正无穷，这样所有答案都会转移至 $dp_{n+1}$，且所有炸弹都不会引爆 $n+1$。

考虑转移，若从 $j$ 转移至 $i$，需要满足 $i$ 和 $j$ 之间的炸弹不会引爆 $i$ 和 $j$。令 $lst_i$ 为 $i$ 左边第一个能引爆 $i$ 的炸弹，$nxt_i$ 为 $i$ 右边第一个能引爆 $i$ 的炸弹。那么 $j$ 要满足 $i\le nxt_j$，$lst_i\le j$，也就是 $dp_i \gets dp_i +\sum\limits_{j=lst_i}^{i-1}[i\le nxt_j]dp_j$。

考虑如何优化转移。可以通过类似离线的方式，把 $\sum\limits_{j=lst_i}^{i-1}[i\le nxt_j]dp_j$ 拆成 $\sum\limits_{j=0}^{i-1}[i\le nxt_i]dp_j-\sum\limits_{j=0}^{lst_i-1}[i\le nxt_i]dp_j$，这样可以使用树状数组来优化转移啦。

显然的， $lst_i$ 和 $nxt_i$ 可以用单调栈正反各做一遍 $\mathcal{O}(n)$ 求出来，树状数组优化转移 $\mathcal{O}(n\log n)$。

当 $lst_i$ 为 $0$ 即左边没有炸弹能引爆 $i$，也就是无处转移至 $i$，所以赋初始值为 $1$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=3e5+5;
#define ll long long
const ll mod=1e9+7;
const int inf=0x3f3f3f3f;
const ll Inf=0x3f3f3f3f3f3f3f3f;
int n;ll a[N],r[N];
int lst[N],nxt[N];
int sta[N],top;
vector<int>del[N],add[N];
ll num[N],dp[N];
inline int lowbit(int x){return x&(-x);}
inline void update(int x,ll k){
	while(x<=n+1)(num[x]+=k)%=mod,x+=lowbit(x);
	return;
}
inline ll query(int x){
	ll cnt=0;
	while(x)(cnt+=num[x])%=mod,x-=lowbit(x);
	return cnt;
}
inline void solve(){
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i]>>r[i];
	a[0]=-Inf;a[n+1]=r[0]=r[n+1]=Inf;
	for(int i=1;i<=n;++i){
		nxt[i]=n+1;
		while(top&&a[i]-r[i]<=a[sta[top]])nxt[sta[top--]]=i;
		sta[++top]=i;
	}
	top=0;nxt[n+1]=n+1;
	for(int i=n;i>=1;--i){
		while(top&&a[i]+r[i]>=a[sta[top]])lst[sta[top--]]=i;
		sta[++top]=i;
	}
	for(int i=1;i<=n+1;++i){
		if(!lst[i])++lst[i],++dp[i];
		else del[lst[i]-1].push_back(i);
		add[i-1].push_back(i);
	}
	for(int i=1;i<=n+1;++i){
		update(nxt[i],dp[i]);
		for(vector<int>::iterator it=del[i].begin();it!=del[i].end();++it)
			(dp[*it]+=mod-(query(n+1)+mod-query(*it-1))%mod)%=mod;
		for(vector<int>::iterator it=add[i].begin();it!=add[i].end();++it)
			(dp[*it]+=(query(n+1)+mod-query(*it-1))%mod)%=mod;
	}
	cout<<dp[n+1]<<endl;
	return;
}
int main(){
	IOS;
	int _=1;
	while(_--)solve();
	return 0;
}
/*
华风夏韵，洛水天依！
*/
```
[记录](https://www.luogu.com.cn/record/290754214)。
