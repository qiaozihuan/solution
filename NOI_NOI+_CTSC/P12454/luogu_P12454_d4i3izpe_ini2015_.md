不知道为啥这个题场上大家都光速通过，我感觉思路还挺巧妙的呜呜呜。

首先考虑一个很不牛的暴力，假设 $n=1$，那我们直接把所有子串拉出来建一棵 trie 树，在树上跑暴力即可，假设我们还需要往下走 $k$ 步，我们能够往节点 $u$ 走的条件是，当前 $u$ 往下还能走恰好 $k$ 步，并且 $u$ 是所有满足条件的点里面，字典序最小的。

那考虑 $n>1$，那我们先建 $s_1$ 的所有子串的 trie 树，再把所有非根节点拉出来，做 $s_2$ 的所有子串的 trie 树，然后一直递归下去。

我们可以得到一个很烂的非多项式复杂度做法。

然后你有一个很简单的想法，我们只渲染当前所在的节点，维护当前可能的进度集合 $S$。

$S$ 中的元素 $(i,j)$ 表示，当前我们可能走到第 $i$ 个串的第 $j$ 个位置。

每次走一步的时候，可以选择 $j\gets j+1$，也可以选择 $i\gets i+1,j\gets [1,|s_{i+1}|]$，这个显然可以暴力维护，然后就做到 $O(Lk)$ 了，这里 $L=\sum |s_i|$。

其实后面的东西不知道和 trie 树有啥关系，可能关系在于，trie 树证明了后面东西的正确性，虽然这个正确性本身也很显然。
::::info[code]
```
#include<bits/stdc++.h>
#define pii pair<int,int>
#define mkp make_pair
#define fi first
#define se second
#define pb push_back
using namespace std;
const int N=4e3+5;
int n,k;
int suf[N];
int cur=0;
string s[N]; int lns[N];
vector<pii> S;
void uni(){
	sort(S.begin(),S.end());
	S.erase(unique(S.begin(),S.end()),S.end());
}
inline int calc(pii t){
	return suf[t.fi+1]+lns[t.fi]-t.se;
}
void check1(){
	vector<pii> S2;
	for(auto z:S)
		if((calc(z)+cur>=k)&&(n-z.fi+cur<=k))S2.pb(z);
	S=S2;
}
char check2(){
	int mn=9999;
	for(auto z:S)
		if(mn>s[z.fi][z.se])mn=s[z.fi][z.se];
	vector<pii> S2;
	for(auto z:S)
		if(mn==s[z.fi][z.se])S2.pb(z);
	S=S2;
	return mn;
}
bool ck[N];
void walk(){
	memset(ck,0,sizeof ck);
	vector<pii>S2;
	for(auto z:S){
		ck[z.fi+1]=1;
		if(z.se!=lns[z.fi])S2.pb(mkp(z.fi,z.se+1));
	}
	for(int i=1;i<=n;i++)if(ck[i])for(int j=1;j<=lns[i];j++)S2.pb(mkp(i,j));
	S=S2,uni();
	++cur,check1();
	printf("%c",check2());
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>s[i];
		lns[i]=s[i].size();
		s[i]='~'+s[i];
	}
	for(int i=n;i;i--)suf[i]=lns[i]+suf[i+1];
	for(int i=1;i<=lns[1];i++)S.emplace_back(1,i);
	++cur,check1();
	printf("%c",check2());
	for(int i=1;i<k;i++)walk();
}
```
::::
