看到这个题之后，我们考虑随便模拟一组样例。将样例一画在纸上，用线段连接每一段区间，就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/qbarc4kd.png)

这些点把区间分成了 $2n+1$ 个区间。第一个区间和最后一个区间一定是关着门的，不算这两个还剩 $2n-1$ 个区间。我们分别分析每个区间的门能不能是关着的。

case $1$：一个人出门，紧跟着一个人出门（如图中的时刻 $(3,5)$）。

这种情况下，不管门是开着还是关着，后出门的人一定是能出去的。所以门能不能是关着的只取决于先出门的人有没有钥匙。所以如果给先出门的人一把钥匙，则这个区间门可以是关着的。

case $2$：一个人出门，紧跟着一个人回家（如图中的时刻 $(12,15)$）。

如果是同一个人出去又回来（如图中的时刻 $(6,10)$），那么很明显门能不能是关着的只取决于他有没有钥匙。如果不是同一个人，那么出门的人需要钥匙来关门，回家的人需要钥匙来开门，所以两个人都有钥匙的时候，这个区间门可以是关着的。

case $3$：一个人回家，紧跟着一个人出门（如图中的时刻 $(11,12)$）。

出门的人不需要钥匙就能开门，所以这个区间无论如何门都能是开着的。

case $4$：一个人回家，紧跟着一个人回家（如图中的时刻 $(15,18)$）。

因为后回家的人不能被堵在外面，所以门能不能是关着的只取决于后回家的人有没有钥匙。

这样，一个问题就被我们拆分成两种情况：

1. 给一个人钥匙，某个区间可以是开着的。
2. 同时给某两个人钥匙，某个区间可以是开着的。

这个问题可以被转化为：有若干个物品，每个物品费用是 $1$，价值给出。再给出若干条边，若同时选了这条边的两个端点，则额外获得这条边的边权。在这个题中，可以发现给出的图一定是若干条链。所以只要我们保证转移时是按照链的顺序转移的，那么能不能获得额外价值只取决于上一个物品和这一个物品是不是同时选了。所以可以设 $dp_{i,j,0/1}$ 为考虑完了前 $i$ 个物品，已经选了 $j$ 个，且第 $i$ 个 没选/选了 的最大价值，转移显然。

注意转移顺序。可以在图上 DP。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll int
using namespace std;
const ll N=4005;

namespace IO{
	const static int _M=1e6+5,_K=2e6+5;
	char ibuf[_K],obuf[_K],_st[_K],*p1(0),*p2(0);
	static int _cnt=0,_top=0;
	inline void flush(){return fwrite(obuf,1,_cnt,stdout),_cnt=0,void();}
	struct AutoFlush{~AutoFlush(){flush();}}flusher;
	inline char gc(){return (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,_K,stdin),p1==p2)?EOF:*p1++);}
	template<typename T>inline void read(T&x){
		x=0;char c;bool f=0;
		do{c=gc();if(c=='-') f=1;}while(c<48);do{x=(x<<3)+(x<<1)+(c^48);c=gc();}while(c>=48);
		return(f?x=~x+1,void():void()),void();
	}
	template<typename T>inline void readmod(T&x,ll mod){
		x=0;char c;
		do{c=gc();}while(c<48);do{x=((x<<3)+(x<<1)+(c^48))%mod;c=gc();}while(c>=48);
		return;
	}
	inline void pc(char c){obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	inline void ps(string s){for(auto c:s)obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	template<typename T>inline void write(T x,char c='\0'){
		if(x<0) pc('-'),x=-x;
		do{_st[++_top]=(x%10)|48;}while(x/=10);while(_top)pc(_st[_top--]);
		return(c?pc(c):void()),void();
	}
}using namespace IO;

ll n,m,k,s[N],t[N],ans,tot,w[N],v[N],dp[N][N][2],in[N];
pair<ll,ll> a[N];
vector<ll> e[N];
queue<ll> q;

inline ll get(pair<ll,ll> op){
	
	if(op.first==s[op.second]) return 1;
	else return 2;
}

inline void dfs(ll u){
	
	tot++;
	for(int j=0;j<=k;j++){
		
		dp[tot][j][0]=max(dp[tot-1][j][0],dp[tot-1][j][1]);
		if(j) dp[tot][j][1]=max(dp[tot-1][j-1][0]+v[u],dp[tot-1][j-1][1]+v[u]+w[u]);
	}
	
	for(auto v:e[u]) dfs(v);
	
	return;
}

int main(){
	
	read(n),read(m),read(k);
	for(int i=1;i<=n;i++) read(s[i]),read(t[i]),a[i]={s[i],i},a[i+n]={t[i],i};
	
	sort(a+1,a+1+2*n);
	ans=a[1].first+m-a[2*n].first;
	
	for(int i=1;i<2*n;i++){
		
		ll opl=get(a[i]),opr=get(a[i+1]),idl=a[i].second,idr=a[i+1].second,val=a[i+1].first-a[i].first;
		
		if(opl==2&&opr==1) ans+=val;
		else if(opl==opr){
			
			if(opl==1) v[idl]+=val;
			else v[idr]+=val;
		}
		else{
			
			if(idl==idr) v[idl]+=val;
			else e[idl].push_back(idr),in[idr]++,w[idr]+=val;
		}
	}
	
	dp[0][0][0]=ans;
	for(int i=1;i<=n;i++) if(!in[i]) dfs(i);
	
	write(max(dp[n][k][0],dp[n][k][1]),'\n');
	
	return 0;
}
```
:::
