NOI 2026 RP++ 喵！

非常简单的 dp：$f_{i,j,0/1}$ 表示在 $(i,j)$，轮到谁走的答案。可以获得 $20$ 分。

多个第三维不方便优化，改成 $f_{i,j}$ 表示在 $(i,j)$，轮到先手行动的答案。可以多获得 $0$ 分！

发现黑白染色后黑白格的转移是独立的，可以单独拿出来做。可以多获得 $0$ 分！

斜着转移也太怪了，考虑转成正的，如图，每个格子从下方三个格子转移过来（以及受给定格影响）。

![](https://cdn.luogu.com.cn/upload/image_hosting/r916q2lh.png)

把坐标转换一下然后转移即可。可以多获得 $0$ 分！

考虑转移有什么性质。和给定格子有关的直接暴力转移即可。观察一下发现只有 $f_{i-1}>f_{i}<f_{i+1}$ 的 $f_{i}$ 在转移后会变成 $\min\{f_{i-1},f_{i+1}\}$。

于是每次修改检查一下相邻的值是否会在下一次更新即可。总修改次数是 $O(K)$ 的。

然后你就获得了满分！复杂度是 $O(K\log K)$ 的。

:::info[代码]
```cpp
//NOI2026 RP++ 
#include<bits/stdc++.h>
#define int long long
#define MT make_tuple
#define GT tuple<int,int,int> 
#define MP make_pair
#define GP pair<int,int>
#define CKE if(CHECK)
#define FRE if(FIL)
using namespace std;
const int CHECK=0,FIL=0;int read();
const int MX=200005,mod=998244353;
int N,M,K,n,m,ps[MX],res;
GT e[MX];vector<GT> p,lp;
map<int,int> a;vector<GP> vp[MX],vlp[MX];
int Get(int w){return (a.count(w))?a[w]:0;}
void upd(int x,int y,int w){
	int cl=(w+mod*2-a[y])%mod;
	int ml=max(0ll,min(y,n-y+1)-x+1);
	a[y]=w;res=(res+cl*ml)%mod;
}
void solve(){
	a.clear();m=0;
	for(auto i:p){ps[++m]=get<0>(i);ps[++m]=get<0>(i)+1;}
	for(auto i:lp){ps[++m]=get<0>(i);ps[++m]=get<0>(i)+1;}
	sort(ps+1,ps+1+m);
	m=unique(ps+1,ps+1+m)-ps-1;
	for(int i=1;i<=m;i++){
		vp[i].clear();vlp[i].clear();}
	for(auto i:p){
		vp[lower_bound(ps+1,ps+1+m,get<0>(i))-ps].emplace_back(MP(get<1>(i),get<2>(i)));}
	for(auto i:lp){
		vlp[lower_bound(ps+1,ps+1+m,get<0>(i))-ps].emplace_back(MP(get<1>(i),get<2>(i)));}
	vector<int> lst;
	for(int t=1;t<=m;t++){
		vector<GP> chn;
		map<int,int> bp,blp;
		for(auto i:vp[t]){
			bp[i.first]=i.second;
			chn.emplace_back(i);
		}
		for(auto i:lst){blp[i]=2e9;}
		for(auto i:vlp[t]){
			blp[i.first]=blp[i.first+1]=2e9;}
		for(auto i:vlp[t]){
			blp[i.first]=i.second;}
		for(auto I:blp){
			int i=I.first;
			if(bp.count(i)) continue;
			int tot=1e9;
			for(int j=i-1;j<=i;j++){
				if(blp.count(j) && blp[j]<2e9)
					tot=min(tot,blp[j]);
				else
					tot=min(tot,max(Get(j),Get(j+1)));
			}chn.emplace_back(MP(i,tot));
		}
		bp.clear();
		for(auto i:chn){
			upd(ps[t],i.first,i.second);
			bp[i.first]=bp[i.first-1]=bp[i.first+1]=1;
		}
		lst.clear();
		for(auto I:bp){
			int i=I.first;int w=Get(i);
			if(w<Get(i-1) && w<Get(i+1))
				lst.emplace_back(i);
		}
	}
}
signed main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0);cout.tie(0);
	FRE freopen(".in","r",stdin);
	FRE freopen(".out","w",stdout);
	N=read();M=read();K=read();
	for(int i=1;i<=K;i++){
		int x=read();int y=read();int w=read();
		e[i]=MT(x,y,w);
	}
	n=N+M-1;
	p.clear();lp.clear();
	for(int i=1;i<=K;i++){
		int x=get<0>(e[i]),y=get<1>(e[i]),w=get<2>(e[i]);
		if((x+y+N+M+1)&1){
			p.emplace_back(MT((N+M-x-y)/2+1,(y-x+N+M)/2,w));
		}else{
			y--;
			lp.emplace_back(MT((N+M-x-y)/2+1,(y-x+N+M)/2,w));
		}
	}
	solve();
	n=N+M-2;
	p.clear();lp.clear();
	for(int i=1;i<=K;i++){
		int x=get<0>(e[i]),y=get<1>(e[i]),w=get<2>(e[i]);
		if((x+y+N+M)&1){
			p.emplace_back(MT((N+M-x-y-1)/2+1,(y-x+N+M-1)/2,w));
		}else{
			y--;
			lp.emplace_back(MT((N+M-x-y-1)/2+1,(y-x+N+M-1)/2,w));
		}
	}
	solve();
	printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}

```

:::
