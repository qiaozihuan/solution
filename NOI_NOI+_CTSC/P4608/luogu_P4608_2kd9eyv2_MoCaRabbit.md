NOIP 前写题解获取 rp。

子序列自动机其实没那么难啊。

一个贪心策略，就是一个子序列 $s$ 可以以位置 $x$ 结尾，也可以以 $a$ 结尾，如果 $x<a$，那么以 $x$ 扩展一定比 $a$ 去扩展优。

证明很简单，一个位置越靠前能选的项越多且能选的项严格覆盖位置靠后的项。

于是设 $dp_{x,y}$ 为以第一个串为 $x$ 结尾和第二个串为 $y$ 结尾的且不以任何一个满足 $a<x$ 或 $b<y$ 的 $a$ 和 $b$ 结尾的子序列的个数。

这样就可以不重复的计数所有子序列了，因为一个子序列 $s$ 只会被一个状态计数。

而又因为贪心策略，于是这样子做一定可以不重不漏统计到所有的子序列。

预处理出一个位置后面出现每个字符的最靠前的位置，就可以快速转移。

然后就可以 dp 了，我这里写的倒着 dp 的记忆化（状态是与上面倒着定义的）。

记得输出空串，开高精。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
string s,t;
int n,m;
int p[3010][52],q[3010][52];
string w;
int ans;
int ch[130],fch[130];
inline void dfs(int x,int y){
	cout<<w<<"\n",ans++;
	for(int i=0;i<52;i++)
		if(p[x][i] && q[y][i]){
			w+=char(fch[i]);
			dfs(p[x][i],q[y][i]);
			w.pop_back();
		}
}
const int bs=1e9;
struct node{
	int a[23],len;
	inline int& operator [] (int i){return a[i];}
	inline node(int x=0){
		memset(a,0,sizeof a);
		len=0;
		while(x) a[++len]=x%bs,x/=bs;
	}
	inline void wuwuwu(int l){
		len=l;
		for(int i=1;i<=len;i++) a[i+1]+=a[i]/bs,a[i]%=bs;
		while(len>0 && !a[len]) len--;
	}
	inline void print(){
		if(len==0) cout<<"0";
		else for(int i=len;i>=1;i--) if(i==len) cout<<a[i];else printf("%09d",a[i]);
	}
};
unordered_map<int,node>dp[3010];
inline node operator + (node x,node y){
	node c;
	c.len=max(x.len,y.len)+1;
	for(int i=1;i<=c.len;i++) c[i]=x[i]+y[i];
	c.wuwuwu(c.len);
	return c;
}
inline node operator += (node &x,node y){
	node c;
	c.len=max(x.len,y.len)+1;
	for(int i=1;i<=c.len;i++) c[i]=x[i]+y[i];
	c.wuwuwu(c.len);
	return x=c;
}
bool vis[3010][3010];
inline node ask(int x,int y){
	if(vis[x][y]) return dp[x][y];
	dp[x][y]=node(1);
	for(int i=0;i<52;i++)
		if(p[x][i] && q[y][i]) dp[x][y]+=ask(p[x][i],q[y][i]);
	vis[x][y]=1;
	return dp[x][y];
}
signed main() {
	cin>>n>>m>>s>>t,s=" "+s,t=" "+t;
	bool k;
	cin>>k;
	for(int i=0;i<26;i++) ch[i+'A']=i,ch[i+'a']=i+26,fch[i]=i+'A',fch[i+26]=i+'a';
	for(int i=n-1;i>=0;i--){
		for(int j=0;j<52;j++) p[i][j]=p[i+1][j];
		p[i][ch[s[i+1]]]=i+1;
	}
	for(int i=m-1;i>=0;i--){
		for(int j=0;j<52;j++) q[i][j]=q[i+1][j];
		q[i][ch[t[i+1]]]=i+1;
	}
	if(k==1){
		dfs(0,0);
		cout<<ans;
	}
	else ask(0,0).print();
	return 0;
}
```
