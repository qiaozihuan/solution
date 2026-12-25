# Solution

考虑每个细菌的移动方式为一条链加一个环，且最多有 $4$ 种在陷阱上的方式。$4^K$ 枚举所有情况，暴力解方程即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=55,dx[5]={-1,0,1,0},dy[5]={0,1,0,-1};
int n,m,k,px,py,ans=LONG_LONG_MAX,spin[10][MAXN][MAXN],len[MAXN],X[MAXN],Y[MAXN],C[MAXN]; 
map<char,int> trans={{'U',0},{'R',1},{'D',2},{'L',3}};
pair<int,int> exgcd(int a,int b) {
	if(!b) return {1,0};
	auto pr=exgcd(b,a%b);
	return {pr.second,pr.first-(a/b)*pr.second};
}
int solve(vector<pair<int,int>> eq,vector<int> ok) {
	__int128 v=0,mod=1;
	//x=a1 mod b1 = a2 mod b2
	//a1 + x*b1 = a2 + y*b2
	for(auto EQ:eq) {
		__int128 rhs=EQ.first,MOD=EQ.second;
		rhs%=MOD;
		if((v-rhs)%__gcd(mod,MOD)) return LONG_LONG_MAX;
		auto pr=exgcd(mod,MOD);
		pr.first=-pr.first;
		__int128 mul=(v-rhs)/__gcd(mod,MOD);
		pr.first*=mul,pr.second*=mul;
		__int128 nv=v+pr.first*mod;
		v=nv,mod=mod/__gcd(mod,MOD)*MOD;
		v=(v%mod+mod)%mod;
	}
	int mx=v;
	for(auto pr:eq) while(mx<pr.first) mx+=mod;
	ffor(j,0,k-1) if(mx>eq[j].first&&!ok[j]) return LONG_LONG_MAX;
	return mx;
}
int lst_t[MAXN][MAXN][6],fst[MAXN];
vector<int> possible[MAXN];
void dfs(int dep,vector<pair<int,int>> eq,vector<int> ok) {
	if(dep==k+1) return ans=min(ans,solve(eq,ok)),void();
	for(auto id:possible[dep]) {
		auto neq=eq;
		auto nok=ok;
		neq.push_back({id,len[dep]}),nok.push_back(id>=fst[dep]);
		dfs(dep+1,neq,nok);
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>k>>px>>py;
	ffor(i,1,k) {
		char ch;
		cin>>X[i]>>Y[i]>>ch,C[i]=trans[ch];
		ffor(x,1,n) {
			string S;cin>>S;
			ffor(y,1,m) spin[i][x][y]=S[y-1]-'0';
		}
		memset(lst_t,-1,sizeof(lst_t));
		lst_t[X[i]][Y[i]][C[i]]=0;
		int tx=X[i],ty=Y[i],tc=C[i];
		if(tx==px&&ty==py) possible[i].push_back(0);
		ffor(t,1,4*n*m*3) {
			tc=(tc+spin[i][tx][ty])%4;
			if(tx+dx[tc]>n||ty+dy[tc]>m||tx+dx[tc]==0||ty+dy[tc]==0) tc=(tc+2)%4;
			tx+=dx[tc],ty+=dy[tc];
			if(lst_t[tx][ty][tc]!=-1) {fst[i]=lst_t[tx][ty][tc],len[i]=t-lst_t[tx][ty][tc];break ;}
			lst_t[tx][ty][tc]=t;
			if(tx==px&&ty==py) possible[i].push_back(t);
		}
	}
	dfs(1,{},{});
	if(ans==LONG_LONG_MAX) cout<<-1;
	else cout<<ans+1;
	return 0;
}
```
