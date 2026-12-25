### 鲜花

神秘题目，这使我的代码变答辨糕。

update on 11.18：修复代码中的一处错误。

### sol

以下集合均为多重集。

考虑一件事情，就是本质不同的最初集合数不会很多，我们不妨钦定 $N$ 个数单调递增，用一点组合技巧就可以知道，最多只有 $18564$ 种集合，可以利用钦定的单调递增把他们全部搜出来。

之后我们考虑对于每个集合，求出每种结果出现的概率，然后再根据输入的数求出每个最初集合可以出现的概率，最后求出概率最大的一个输出。

一个自然的想法是进行 $X$ 次随机采样，将子集积在哈希表里加上贡献，但由于每次计算是 $O(N)$ 的，所以 $X$ 只能开到 $1024$，样本极少导致 sub 2 只能过三百多个。

考虑加速子集积的计算，可以放弃随机采样，直接枚举所有子集，这个可以用 DFS 或者 [Gray 码那一套](https://www.luogu.com.cn/problem/P17482)轻松实现均摊 $O(1)$ 计算单个子集，这时候样本数足够了，但是 sub2 只能过 989 个点。

究其原因是因为生成不同最初集合的概率是不同的，每个集合生成的概率可以用多重组合数来计算。

具体的，记该多重集为 $S$，$d_x=\sum\limits_{v\in S}[v=x]$。

则 $P(S)=\dfrac{\binom{N}{d_2,d_3,\cdots,d_M}}{(M-1)^N}$

我们之前对每个 $v$ 计算的概率实际是 $P(v|S)$，我们实际要求的概率应为 $P(S|v)=\dfrac{P(v|S)P(S)}{P(v)}$。

$P(v)$ 的计算也是简单的，有 $P(v)=\sum P(S)\times P(v|S)$，根据写法也可以把除以 $P(v)$ 以及一些可能影响精度的东西省掉，毕竟要算的只是概率的比例。

~最幽默的是枚举所有子集会导致 sub1 过不了，还是得写一个随机采样~。其实是这个啥子代码写错了没看出来。

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0;
#define NO() cout<<"NO\n",0;
#define Yes() cout<<"Yes\n",0;
#define No() cout<<"No\n",0;
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
const int N=20005,mod=998244353;
int T;
int R,n,m,k;
double p[N],pr[N],fac[15];
ll a[N];
vector<vector<int> >num;
unordered_map<ll,vector<double>>ma;
void find(int now,int p,vector<int> tmp){
	if(now==n+1)	return num.push_back(tmp),void();
	for(int i=p;i<=m;i++){
		vector<int>nxt=tmp;nxt.push_back(i);
		find(now+1,i,nxt);
	}
}
mt19937 rd('M'*'S'*std::random_device{}());
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
#ifndef ONLINE_JUDGE
	freopen("code.in","r",stdin);
	freopen("code.out","w",stdout);
#endif
    cin>>T;cout<<"Case #1:\n";
    cin>>R>>n>>m>>k;
	find(1,2,{});
	int P=num.size();ma[1].resize(P);
	for(int i=0;i<P;i++){
		ll tmp=1;ma[tmp][i]+=1.0/1024;
		for(int j=1;j<(1<<n);j++){
			int p=__lg((j>>1)^j^((j-1)>>1)^(j-1));
			if(((j>>1)^j)&(1<<p))	tmp*=num[i][p];
			else	tmp/=num[i][p];
			if(!ma.count(tmp))	ma[tmp].resize(P);
			ma[tmp][i]+=1.0/1024;
		}
	}
	fac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i;
	for(int i=0;i<P;i++){
		vector<int>cnt(m+1);
		for(auto x:num[i]) cnt[x]++;
		pr[i]=fac[n];
		for(int d=2;d<=m;d++) pr[i]/=fac[cnt[d]];
	}
	cerr<<P<<"\n";
	cerr<<fixed<<setprecision(6)<<clock()*1.0/CLOCKS_PER_SEC<<"s\n";
    while(R--){
		for(int i=0;i<P;i++) p[i]=pr[i];
		for(int i=1;i<=k;i++){
			cin>>a[i];
			vector<double> tmp=ma[a[i]];
			double prp=0;
			for(int j=0;j<P;j++)	p[j]*=tmp[j];
		}
		double pm=0;int pos=0;
		for(int i=0;i<P;i++){
			if(p[i]>pm)	pos=i,pm=p[i];
		}
		for(auto it:num[pos])	cout<<it;
		cout<<"\n";
    }
	cerr<<fixed<<setprecision(6)<<clock()*1.0/CLOCKS_PER_SEC<<"s\n";
}
```
