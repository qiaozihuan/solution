这题好难，做了一万年。

首先它的树意思是菊花。

于是考虑菊花中心为 $t$ 并且 $k=1$ 时贡献形式。

对于相邻两个点，如果一样就是 $0$，否则如果一个是 $t$ 就是 $1$，否则 $2$。

对于两头，$t$ 贡献 $1$，否则贡献 $2$。

我们考虑拆贡献，考虑每个 $t$ 都给两边减少 $1$，初始是 $2$。

这样十分完美！最后计算两个相等并且不是 $t$ 的相邻对数再扣掉。

很不幸的是 $k>1$。

考虑如果固定了 $t$，我们不妨考虑简单情况，没有两边存在 $t$ 的序列。

内部贡献可以计算。

然后只关心头尾。

因为两个数，考虑图论建模。

设两边为 $u,v$。

则连一条 $u$ 到 $v$ 的有向边。

两条边如果首尾相连就可以减少 $2$。

也就是将边划分为若干路径，是的划分个数最少。

这我哪会啊。

考虑欧拉路径相关。

我们猜测和出入度和连通块有关。

考虑每个弱连通块。

对于单个连通块，如果至多一对点出入度有差且为 $1$，或者不存在，那就是一条路径。

考虑扩展，根据上述，我们或许只考虑差。

我们考虑每次都是一个地方入度减一，一个地方出度减一。

于是猜测答案是块内每个点出度入读差绝对值之和除以二和 $1$ 取最大值。

证明是你把多出来的部分两两配对，因为弱连通性，肯定能配对，然后剩下仍然满足出入度相等，然后加进路径即可。

有 $t$ 就是在 $t$ 需要分开，那么就是增加入读和出度最小值，或者在欧拉回路连通块就是增加入度减去 $1$。

枚举 $t$ 即可，细节较多。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
vector<int> s[1000009];
int rd[1000009];
int cd[1000009];
int ans[1000009];
int k,n,m;
int c[1000009];
int lx[1000009];
void dfs(int t,int x){
	lx[t]=x;
	for(auto v:s[t]){
		if(!lx[v]){
			dfs(v,x);
		}
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>k>>n;
	for(int i=1;i<=k;i++){
		int d;
		cin>>d;
		for(int j=1;j<=d;j++){
			cin>>c[j];
			m+=2;
			ans[c[j]]-=2;
			if(j>1){
				if(c[j]==c[j-1]){
					ans[c[j]]+=2;
					m-=2;
				}
			}
		}
		s[c[1]].push_back(c[d]);
		rd[c[d]]++,cd[c[1]]++;
	}
	m-=2*k;
	for(int i=1;i<=n;i++){
		ans[i]+=m;
	}
	m=0;
	for(int i=1;i<=n;i++){
		m+=max(rd[i]-cd[i],cd[i]-rd[i]);
		if(rd[i]!=cd[i]&&!lx[i]){
			dfs(i,1);
		}
	}
	for(int i=1;i<=n;i++){
		if(!lx[i]&&(rd[i]||cd[i])){
			dfs(i,2);
			m+=2;
		}
	}
	int sum;
	sum=1000000000;
	for(int i=1;i<=n;i++){
		ans[i]+=m;
		if((rd[i]||cd[i]))
		if(lx[i]==1){
			ans[i]+=min(rd[i],cd[i])*2;
		}else{
			ans[i]+=2*rd[i]-2;
		}
		sum=min(sum,ans[i]);
	}
	cout<<sum+2;
	return 0;
}
```
