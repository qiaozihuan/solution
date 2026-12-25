#### 思路：
- 容易想到只要找出所有符合要求的区间并暴力计算权值即可。现在难点变为找出所有区间及控制计算的数量。
- 先对每个点统计出其起始与终止端点位置。对于每一位置判断是否向两侧连单向边，单向边指向需要拓展左右端点覆盖的颜色。最后进行缩点。
- 不难发现，因为 $f_i$ 单调不减，所以只有没有缩点后有出边的点才可能成为答案的备选。反之你的答案贡献范围变大，显然不优。而又显然，若这些点所代表的的颜色端点有交集，则其必然有连边。所以这些备选答案点最多计算每个位置一次，于是暴力统计即可，复杂度为线性。

#### 代码：
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll n;
ll col[1000001],f[1000001],val[1000001];
ll pre[1000001],nxt[1000001],scc[1000001];
vector<ll> vec[1000001];
vector<ll> vecc[1000001],scct[1000001];
ll stk[1000001],ins[1000001],tp,cnt,dfn[1000001],low[1000001],scc_cnt;
void tarjan(ll u,ll fa){
	dfn[u]=low[u]=++cnt;
	stk[++tp]=u;
	for(auto to:vec[u]){
		if(!dfn[to]){
			tarjan(to,u);
			low[u]=min(low[to],low[u]);
		}else if(!scc[to]){
			low[u]=min(low[u],dfn[to]);
		}
	}
	if(dfn[u]==low[u]){
		scc_cnt++;
		ll p;
		do{
			p=stk[tp];
			tp--;
			scc[p]=scc_cnt;
		}while(p!=u);
	}
}
ll cd[1000001],ans=2e18;
void calc(ll u){
	ll st=n,ed=1;
	for(auto to:scct[u]){
		st=min(st,pre[to]);
		ed=max(ed,nxt[to]);
	}
	ll now=0;
	for(int i=1;i<=ed-st+1;i++){
		now+=val[st+i-1]*f[i];
	}
	ans=min(ans,now);
}
ll gs[1000001];
int main(){ 
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >>n;
	for(int i=1;i<=n;i++){
		cin >>col[i];
		if(!pre[col[i]]) pre[col[i]]=i;
		if(col[i-1]!=col[i])nxt[col[i]]=i;
		gs[col[i]]++;
	}
	for(int i=1;i<=n;i++) cin >>val[i];
	for(int i=1;i<=n;i++) cin >>f[i];
	ll lst=-1;
	for(int i=1;i<=n;i++){
		if(lst!=col[i]){
			if(i-1<nxt[col[i-1]] && lst!=-1) vec[lst].push_back(col[i]);
			if(lst!=-1 && i!=pre[col[i]]) vec[col[i]].push_back(lst); 
		}
		lst=col[i];
	} 
	for(int i=1;i<=n;i++){
		if(!scc[col[i]] && gs[col[i]]) tarjan(col[i],col[i]);
	}
	for(int i=1;i<=n;i++){
		nxt[col[i]]=i;
	}
	for(int i=1;i<=n;i++){
		for(auto to:vec[i]){
			if(scc[i]!=scc[to]) cd[scc[i]]++;
		}
		scct[scc[i]].push_back(i);
	}
	for(int i=1;i<=scc_cnt;i++){
		if(cd[i]==0) calc(i);
	}
	cout <<ans;
    return 0;
}
```
