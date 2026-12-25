校赛题，卡在 $O(n2^n)$，发现是 trick，遂记录。
## 思路
把区间包含关系转为树上关系。即若 $u$ 包含 $v$，则 $u$ 是 $v$ 的父亲。最后所有树构成一个森林。把每个树的答案求出来然后乘起来即可。

对于单个树，考虑容斥。设当前限制匹配在一起的括号对集合为 $S$，令 $ans_u$ 为点 $u$ 到根的路径上 $v\not \in S$ 的 $v$ 的个数，则 $u$ 可以匹配的就是这些点，那么答案就是 $(-1)^{|S|}\prod ans_u$（当 $u\in S$ 时 $ans_u=1$）。

使用树形 DP 来维护。设 $dp_{u,i}$ 为点 $u$ 到根的路径上有 $i$ 个点 $v\not \in S$（不含点 $u$）时的答案。则有 $dp_{u,i}=-\prod dp_{v,i}+(i+1)\prod dp_{v,i+1}$（即分 $u\in S$ 和 $u$ 无限制讨论）。复杂度 $O(n^2)$。

## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=6e3+5,mod=1e9+7;
bool tp[N],f[N];
ll n,l,r,cnt,p[N],dp[N][N],dep[N],fa[N],tot,res,t;
ll q[N],tl;
vector<int> G[N];
void dfs1(int pos) {
    f[pos]=1;
	for(auto nxt:G[pos]) {
        //cout<<"#"<<pos<<" "<<nxt<<" "<<G[pos].size()<<endl;
		dep[nxt]=dep[pos]+1;
		dfs1(nxt);
	} 
}
void dfs2(int pos) {
	for(auto nxt:G[pos]) {
		dfs2(nxt);
	}
	for(ll i=0;i<=dep[pos];i++) {
		ll res1=1,res2=1;
        for(auto nxt:G[pos]) {
    		res1=(res1*dp[nxt][i])%mod;
    		res2=(res2*dp[nxt][i+1])%mod;
    	}
		dp[pos][i]=((res2*(i+1)-res1)%mod+mod)%mod;
        //cout<<pos<<" "<<res1<<" "<<res2<<" "<<i<<" "<<dp[pos][i]<<endl;
	}
}
int main() {
	cin>>t;
	while(t--) {
		cin>>n;
		for(int i=1;i<=n;i++) {
			scanf("%lld %lld",&l,&r);
			tp[l]=1,tp[r]=0,f[i]=0,fa[l]=fa[r]=i;
			p[l]=r,p[r]=l;
            G[i].clear();
		}
        tl=0;
		for(int i=1;i<=2*n;i++) {
			if(tp[i]) q[++tl]=fa[i];
			else {
				tl--;
				G[q[tl]].push_back(fa[i]);
			}
		}
		res=1;
		for(int i=1;i<=2*n;i++) {
			if(!f[fa[i]]) dep[fa[i]]=0,dfs1(fa[i]),dfs2(fa[i]),res=(res*dp[fa[i]][0])%mod;
		}
        cout<<res<<endl;
        for(int i=1;i<=n;i++) {
            for(int j=0;j<=n;j++) dp[i][j]=0;
        }
	}
}
```
