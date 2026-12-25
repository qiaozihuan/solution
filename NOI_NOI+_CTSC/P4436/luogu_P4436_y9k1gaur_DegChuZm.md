### sol
钥匙在门后面肯定是开不了门的。

一段联通的区间肯定可以缩成一个点，随手缩一个。

这里有一个比较优秀的性质：如果 $x$ 可以到 $y$ 这个点，那么 $x$ 一定可以用 $y$ 的答案。

你暴力去做的话肯定是对于每个点去看看能不能开这个门来暴力扩展，这时候就会有很多门是被重复更新的。

用上面那个性质，我们肯定希望更新一个新的区间时能用到以前区间的答案。

这个形式有点像拓扑。

考虑按照每个带锁的门来建边，如果 $x$ 门的钥匙在 $x$ 左边，则连接一条 $x+1 \to x$ 的边。

因为这个时候 $x+1$ 肯定到不了 $x$，我们若先更新 $x+1$，那么在更新 $x$ 的时候就可以使用 $x+1$ 的答案，而更新 $x$ 再更新 $x+1$ 就无法共用答案了。

然后跑拓扑，对于当前入度为 $0$ 的点直接暴力更新就可以了。

这是 $O(n)$ 的，你会发现每个带锁的门最多只会被开一次。

### code
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,qx,qy,cnt,tot,ptt,head[1000001],du[1000001],bl[1000001],x[1000001],y[1000001],L[1000001],R[1000001],lc[1000001];
int lf[1000001],rf[1000001];
struct dcz{
	int nex,to;
}a[2000001];
void add(int x,int y){
	a[++cnt].nex=head[x];
	a[cnt].to=y;
	head[x]=cnt;
}
void solve(int x){
	L[x]=lf[x],R[x]=rf[x];
	while(1){
		bool f=0;ptt++;
		assert(ptt<2e8); 
		if(R[x]<n&&lc[R[x]]<=R[x]&&lc[R[x]]>=L[x]){
			f=1;
			R[x]=R[bl[R[x]+1]];
		}
		if(L[x]>1&&lc[L[x]-1]<=R[x]&&lc[L[x]-1]>=L[x]){
			f=1;
			L[x]=L[bl[L[x]-1]];
		}
		if(!f) return;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		cin>>x[i]>>y[i];
		lc[x[i]]=y[i];
	}
	++tot;lf[tot]=1;
	for(int i=1;i<=n;i++){
		bl[i]=tot;
		if(lc[i]&&i!=n){
			rf[tot]=i;
			tot++;
			lf[tot]=i+1;
			if(lc[i]<=i) add(tot,tot-1),du[tot-1]++;
			else add(tot-1,tot),du[tot]++; 
		}
	}
	rf[tot]=n;queue<int> qq;
	for(int i=1;i<=tot;i++){
		if(!du[i]) qq.push(i);
	}
	while(qq.size()){
		int u=qq.front();qq.pop();
		solve(u);
		for(int i=head[u];i;i=a[i].nex){
			int v=a[i].to;
			if(!(--du[v])) qq.push(v);
		}
	}
	for(int i=1;i<=q;i++){
		cin>>qx>>qy;
		if(L[bl[qx]]<=qy&&R[bl[qx]]>=qy) cout<<"YES\n";
		else cout<<"NO\n";
	}
	return 0;
}
/*
钥匙在门后面肯定开不了门。
先随手缩个点。 
这里有一个比较优秀的性质：
x 如果能到 l 这个点的话，那么 l 的答案肯定能到 x 上。
我们若想要这个比线性的话，肯定要从小到大更新区间，因为可以吃到之前更新的。 
考虑按照每个带锁的门来建边，若 x 门的钥匙在左边，则连一条 x+1->x，反之亦然。
对于每个入度为 0 的点我直接暴力更新，再搭上前面那个性质，这下显然每个空只会更新一次。 

这题是真的牛逼。 
*/
```
