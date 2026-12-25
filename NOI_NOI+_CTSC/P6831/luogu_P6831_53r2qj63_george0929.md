考虑 $k=1$ 怎么做，显然一轮游戏的答案是前 $\frac{n}{2}$ 大减去后 $\frac{n}{2}$ 大，因此先选每行最大值，然后按 $\max+\min$ 将 $\frac{n}{2}$ 个数调整为最小值即可。

推广，先选出每行的前 $k$ 大值，然后第 $i$ 大值可以调整为第 $i$ 小值，总共调整 $\frac{nk}{2}$ 次即可。

构造方案的话，每次选未被选择，被调整做负贡献的数最多的 $\frac{n}{2}$ 列进行匹配，正贡献同理。

不会出现一次游戏和为负数的情况，因为这样不优，因此只要找到匹配方案，就一定是合法的方案。

所以为什么我这题一共耗时不到 2h，但是社团招新做了 2h+ 呢？

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
extern "C" void allocate_tickets(std::vector<std::vector<int>> s);
int n,m;
int cnt[1505],lpos[1505],rpos[1505];
struct node{
	int col,pos,val;
	bool operator <(const node &b) const{
		return val>b.val;
	}
};
priority_queue<node> Q;
int vis[1505];
extern "C" ll find_maximum(int k,std::vector<std::vector<int>> x){
	std::vector<std::vector<int>> s=x;
	n=(int)x.size();
	m=(int)x[0].size();
	for(int i=0;i<n;i++) for(int j=0;j<m;j++) s[i][j]=-1;
	ll ans=0;
	for(int i=0;i<n;i++){
		cnt[i]=0;
		lpos[i]=0,rpos[i]=m-1;
		for(int j=0;j<k;j++){
			Q.push({i,m-k+j,x[i][m-k+j]+x[i][j]});
			ans+=x[i][m-k+j];
		}
	}
//	cout<<ans<<"\n"; 
	int tmp=n*k/2;
	while(tmp--){
		auto cur=Q.top();
		Q.pop();
		int col=cur.col,pos=cur.pos,val=cur.val;
		ans-=val;
//		cout<<val<<"\n";
		cnt[col]++;
	}
	for(int i=0;i<n;i++) lpos[i]=cnt[i]-1;
	for(int t=0;t<k;t++){
		priority_queue<pair<int,int>> Ql,Qr;
		for(int i=0;i<n;i++){
			if(lpos[i]>=0){
				Ql.push({lpos[i],i});
			}
			if(m-rpos[i]+cnt[i]<=k){
				Qr.push({m-rpos[i],i});
			}
		}
		for(int i=1;i<=n/2;i++){
			auto tmp=Ql.top();
			Ql.pop();
			int p=tmp.second;
			s[p][lpos[p]]=t;
			vis[p]=1;
			lpos[p]--;
		}
		for(int i=1;i<=n/2;i++){
			auto tmp=Qr.top();
			Qr.pop();
			int p=tmp.second;
			if(vis[p]){
				i--;
				continue;
			}
			s[p][rpos[p]]=t;
			rpos[p]--;
		}
//		cerr<<Ql.size()<<"\n";
		while(!Ql.empty()) Ql.pop();
		while(!Qr.empty()) Qr.pop();
		for(int i=0;i<n;i++) vis[i]=0;
	}
	allocate_tickets(s);
	return ans;
}
```
