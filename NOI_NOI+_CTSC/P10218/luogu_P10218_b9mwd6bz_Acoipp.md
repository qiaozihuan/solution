## 分析

首先看到最大化 $\min\{\min_{a \in S_1}\{a+x\},\min_{a \in S_2}\{a \operatorname{xor} x\}\}$ 并且 $S_1+S_2=S$，可以想到贪心。

考虑从高到低确定每一位，首先决定这一位可不可以为 $1$，我们需要同时维护两个变量 $ans$ 和 $x$，对于一个 $a_i$ 如果只考虑已经决策过的位 $a_i \operatorname{xor} x<$ 或者 $>ans$，都可以直接确定它到底属于 $S_1$ 还是 $S_2$，那么剩下的就是 $=ans$ 的，容易发现这一部分在 trie 树上是一棵子树，所以我们可以递归求解。

假设当前节点是 $u$，下一位 $ans$ 选择 $1$，$x$ 也选择 $1$，那么 $u$ 的右子节点就需要全部加到 $S_1$ 里面，同时需要判断 $b$ 的和是否超过当前的 $m$，左子节点也需要递归解决，当然递归之前要判断最坏情况下是否有解，即 $x$ 剩下的位都是 $1$，$ans$ 剩下的位都是 $0$ 是否满足 $\min_{a \in S_1}\{a+x\} \ge ans$。

$x$ 选择 $0$ 的情况是对称的。

如果 $ans$ 下一位不可能选择 $1$，那就只有选择 $0$，这个时候当 $x=1$ 的时候，$u$ 的左子树可以直接加入 $S_2$，右子树需要递归求解，$x=0$ 同理。

综上，每个节点最多遍历一次，故时间复杂度和空间复杂度不会超时。


## 代码

代码如下，时间复杂度和空间复杂度都是 $O(\sum nk)$。

```cpp
#include<bits/stdc++.h>
#pragma GCC optimize("Ofast")
#define ll __int128
#define N 100005
#define M 12000005
using namespace std;
inline char nc(){
	static char buf[1000000],*p=buf,*q=buf;
	return p==q&&(q=(p=buf)+fread(buf,1,1000000,stdin),p==q)?EOF:*p++;
}
inline ll read(){
	ll res = 0;
	char c = nc();
	while(c<'0'||c>'9')c=nc();
	while(c<='9'&&c>='0')res=res*10+c-'0',c=nc();
	return res;
}
char obuf[1<<21],*p3=obuf; 
inline void pc(char c){ 
	p3-obuf<=(1<<20)?(*p3++=c):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=c); 
} 
inline void write(ll x){ 
	if(x<0) pc('-'),x=-x; 
	if(x>9) write(x/10); 
	pc(x%10+'0'); 
}
ll T,n,m,k,i,a[N],b[N],asum,ans,tot,minn[M],qmi[205];
int trie[M][2];
long long sum[M];
inline void insert(ll x,ll y){
	ll p = 0;
	for(ll i=k-1;i>=0;i--){
		if(!trie[p][(x>>i)&1]) trie[p][(x>>i)&1]=++tot,minn[tot]=qmi[k];
		p=trie[p][(x>>i)&1],minn[p]=min(minn[p],x),sum[p]+=y;
	}
}
inline void dfs(ll pos,ll val,ll nowa,ll nowx,ll step,ll nowmin){
	if(nowa+qmi[step+1]-1<ans) return ;
	if(step==-1||(!pos&&step!=k-1)){
		if(step==-1) ans=max(ans,nowa);
		else{
			for(ll i=step;i>=0;i--){
				if(nowmin+nowx+qmi[i+1]-1>=nowa+qmi[i]) nowa+=qmi[i],nowx+=qmi[i];
				else nowx+=qmi[i];
			}
			ans=max(ans,nowa);
		}
		return ;
	}
	ll temp = 0;
	if(sum[trie[pos][0]]<=val&&min(nowmin,minn[trie[pos][0]])+nowx+qmi[step]-1>=nowa+qmi[step]){
		temp=1;
		dfs(trie[pos][1],val-sum[trie[pos][0]],nowa+qmi[step],nowx,step-1,min(nowmin,minn[trie[pos][0]]));
	}
	if(sum[trie[pos][1]]<=val&&min(nowmin,minn[trie[pos][1]])+nowx+qmi[step+1]-1>=nowa+qmi[step]){
		temp=1;
		dfs(trie[pos][0],val-sum[trie[pos][1]],nowa+qmi[step],nowx+qmi[step],step-1,min(nowmin,minn[trie[pos][1]]));
	}
	if(temp) return ;
	dfs(trie[pos][0],val,nowa,nowx,step-1,nowmin),dfs(trie[pos][1],val,nowa,nowx+qmi[step],step-1,nowmin);
}
inline void solve(){
	asum=0,ans=-1;
	n=read(),m=read(),k=read();
	qmi[0]=1;
	for(i=1;i<=k;i++) qmi[i]=qmi[i-1]*2;
	for(i=1;i<=n;i++){
		a[i]=read();
		if(ans==-1) ans=a[i];
		else ans=min(ans,a[i]);
	}
	for(i=1;i<=n;i++) b[i]=read(),asum+=b[i];
	if(asum<=m){
		write(ans+qmi[k]-1),pc('\n');
		return ;
	}
	ans=0,minn[0]=qmi[k];
	for(i=1;i<=n;i++) insert(a[i],b[i]);
	dfs(0,m,0,0,k-1,qmi[k]);
	write(ans),pc('\n');
	while(tot) trie[tot][0]=trie[tot][1]=0,sum[tot]=0,minn[tot]=0,tot--;
	trie[tot][0]=trie[tot][1]=0,sum[tot]=0,minn[tot]=0;
	return ;
}
int main(){
	T=read(),T=read();
	while(T--) solve();
	fwrite(obuf,p3-obuf,1,stdout);
	return 0;
}
```
