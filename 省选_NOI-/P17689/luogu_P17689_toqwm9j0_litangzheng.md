### 前言：  
好玩的题目。  
### 思路：  
（下文所说的 $\operatorname{GCD}$ 与 $\operatorname{Max}$，皆为题目中对这些函数的定义，如不了解可先查看题面。）  
题目要我们求这一坨，考虑枚举 $\operatorname{Max}(i,j)$ 的值。这个用笛卡尔树就好了。  

然后 DFS 扫这个笛卡尔树，对于笛卡尔树上的一个节点，设其下标为 $x$，左儿子区间最左为 $l$，右儿子区间最右为 $r$。则答案加上 $a_x \cdot \sum_{a=l}^{x} \sum_{b=x}^{r} \gcd(\operatorname{GCD}(a,x),\operatorname{GCD}(x,b))$。这个是 $O(n^2)$ 的。但注意到左端点或右端点固定时， $\operatorname{GCD}(i,j)$ 最多只有 $\log V\text{（} V\text{ 为值域）}$ 种取值（因为当左右端点固定时， $\operatorname{GCD}(i,j)$ 要增加时，至少会乘二）。于是我们随便维护一下就做完了。时间复杂度 $O(n \log^2 V)$，空间复杂度 $O(n \log V)$。  
### 代码：  
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int n,a[200005],ls[200005],rs[200005],sta[200005],top,ans;
typedef pair<int,int> PII;
vector<PII> pre[200005];
vector<PII> suf[200005];
inline void dfs(int u){
// suf_u 与 pre_u 的第一个数代表 gcd 的值，第二个数代表 gcd 为这个值的有多少个。
	if(ls[u]) dfs(ls[u]);
	if(rs[u]) dfs(rs[u]);
	vector<PII> P,S;
	int G[40];
	P.push_back({a[u],1});
	S.push_back({a[u],1});
	int res=a[u];
	for(int i=0;i<pre[rs[u]].size();i++){
		res=__gcd(res,pre[rs[u]][i].first);
		P.push_back({res,pre[rs[u]][i].second});
	}res=a[u];
	for(int i=0;i<suf[ls[u]].size();i++){
		res=__gcd(res,suf[ls[u]][i].first);
		S.push_back({res,suf[ls[u]][i].second});
	}
	for(int i=0;i<P.size();i++) G[i]=1;
	for(int i=((int)S.size())-1,kk;i>=0;i--){
		if(i==((int)S.size())-1) kk=S[i].first;
		else kk=S[i].first/S[i+1].first;
		for(int j=0;j<P.size();j++){
			int kkk=P[j].first/G[j];
			G[j]*=__gcd(kkk,kk);
			ans=(ans+((a[u]*P[j].second)%mod*S[i].second)%mod*G[j])%mod;
		}
	}//神秘优化，为保证严格 n log^2 V 而不受 gcd 复杂度影响。
	res=0;
	for(int i=0;i<pre[ls[u]].size();i++){
		if(res==0) res=pre[ls[u]][i].first;
		res=__gcd(res,pre[ls[u]][i].first);
		if(pre[u].empty()) pre[u].push_back({res,pre[ls[u]][i].second});
		else if(pre[u][pre[u].size()-1].first!=res) pre[u].push_back({res,pre[ls[u]][i].second});
		else pre[u][pre[u].size()-1].second+=pre[ls[u]][i].second;
	}
	for(int i=0;i<P.size();i++){
		if(res==0) res=P[i].first;
		res=__gcd(res,P[i].first);
		if(pre[u].empty()) pre[u].push_back({res,P[i].second});
		else if(pre[u][pre[u].size()-1].first!=res) pre[u].push_back({res,P[i].second});
		else pre[u][pre[u].size()-1].second+=P[i].second;
	}//更新 pre_u
	res=0;
	for(int i=0;i<suf[rs[u]].size();i++){
		if(res==0) res=suf[rs[u]][i].first;
		res=__gcd(res,suf[rs[u]][i].first);
		if(suf[u].empty()) suf[u].push_back({res,suf[rs[u]][i].second});
		else if(suf[u][suf[u].size()-1].first!=res) suf[u].push_back({res,suf[rs[u]][i].second});
		else suf[u][suf[u].size()-1].second+=suf[rs[u]][i].second;
	}
	for(int i=0;i<S.size();i++){
		if(res==0) res=S[i].first;
		res=__gcd(res,S[i].first);
		if(suf[u].empty()) suf[u].push_back({res,S[i].second});
		else if(suf[u][suf[u].size()-1].first!=res) suf[u].push_back({res,S[i].second});
		else suf[u][suf[u].size()-1].second+=S[i].second;
	}//更新 suf_u
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++){
		int la=0;
		while(top&&a[sta[top]]<a[i]) la=sta[top],sta[top--]=0;
		ls[i]=la;rs[sta[top]]=i;
		sta[++top]=i;
	}
	dfs(sta[1]);
	cout<<ans;
}
```
